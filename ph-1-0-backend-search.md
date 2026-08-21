# Backend Search Implementation Policy

## 1. Purpose

This document defines the implementation policy for:

- Suggestions shown while entering a query in the header search form or search page.
- Full search results across all active Tasks and Documents.
- Multi-word and Boolean full-text queries.

SQLite FTS5 is the selected full-text search engine. Tantivy or a separate search service will not be introduced initially.

## 2. Search scopes

| Feature | Search scope | Maximum results |
| --- | --- | ---: |
| Previous search-term suggestions | `LOG_SEARCH_WORD` | 4 |
| Task suggestions | Recently accessed Tasks in `LOG_SEARCH_TASK` | 3 |
| Document suggestions | Recently accessed Documents in `LOG_SEARCH_DOCUMENT` | 3 |
| Search results page | All active Tasks and Documents | Defined by pagination |

Suggestion order is fixed:

1. Previous search terms
2. Tasks
3. Documents

The history tables restrict only suggestions. They must not restrict the search results page.

## 3. Indexed fields

Create separate FTS5 indexes for Tasks and Documents.

| Entity | Searchable fields | Metadata used for filtering/navigation |
| --- | --- | --- |
| Task | `title`, `description` | `task_id`, `workspace_id` |
| Document | `title`, `content` | `document_id`, `workspace_id` |

IDs and workspace IDs are metadata and must not affect full-text matches.

Logically deleted records (`deleted_at IS NOT NULL`) must not appear in suggestions or search results.

## 4. Tokenizer policy

Use the FTS5 `unicode61` tokenizer initially.

Reasons:

- It treats Unicode space and punctuation characters as separators.
- It supports case-insensitive token matching.
- It supports FTS5 phrases, prefixes, and Boolean expressions.
- It is suitable for the explicitly space-delimited query behavior required here.

In this policy, “contains a word” means that the indexed fields contain the corresponding FTS token. It does not mean an arbitrary substring inside another token.

For example, `api` matches the token `api`, but is not guaranteed to match `rapid`. If arbitrary substring matching remains a requirement, it must be designed separately. FTS5's built-in `trigram` tokenizer supports substring matching, but a full-text query shorter than three Unicode characters does not match. It therefore conflicts with the existing two-character search threshold.

## 5. Query preprocessing

Before constructing an FTS5 query:

1. Trim leading and trailing whitespace.
2. Split the input with Rust `str::split_whitespace()`.
3. Treat all consecutive whitespace as one delimiter.
4. Normalize delimiters to a single half-width ASCII space.
5. Remove empty operands.
6. Escape double quotes in literal values according to FTS5 string rules.
7. Bind the completed FTS expression as a SQL parameter. Do not concatenate it into the SQL statement.

`split_whitespace()` uses Unicode whitespace rules. Therefore, both of these inputs produce `api` and `method`:

```text
api method
api　method
```

Tabs, newlines, and consecutive spaces are treated in the same way.

General half-width/full-width character normalization is outside the scope of delimiter normalization. For example, `ａｐｉ` and `api` are not automatically equivalent. If that equivalence is required later, apply a documented NFKC normalization policy consistently when indexing and querying.

## 6. Query language

### 6.1 Default AND search

Words separated only by whitespace use AND semantics.

```text
api method
```

Canonical FTS5 expression:

```text
"api" AND "method"
```

A Task matches when both terms occur anywhere across its `title` and `description`. The terms may occur in different fields.

A Document matches when both terms occur anywhere across its `title` and `content`. The terms may occur in different fields.

### 6.2 Explicit AND

```text
api AND method
```

Matches records containing both operands.

### 6.3 OR

```text
api OR method
```

Matches records containing at least one operand.

### 6.4 NOT

```text
api NOT deprecated
```

Matches records containing `api` but not `deprecated`.

FTS5 `NOT` is a binary operator. A query containing only a negative operand, such as `NOT deprecated`, is invalid and must return a validation error instead of executing a full scan.

### 6.5 Exact phrase

Double quotes represent an exact phrase:

```text
"api method"
```

This matches the adjacent token sequence `api method` in the specified order.

“Exact phrase” does not mean equality with the entire field. If whole-field equality is required, implement it as an explicit structured filter, not as an FTS phrase.

### 6.6 Grouping and precedence

Parentheses may be accepted for grouping:

```text
(api OR endpoint) AND method NOT deprecated
```

The application must parse and validate the supported grammar before producing the FTS5 expression. It must not pass unchecked user syntax directly to FTS5.

Supported grammar:

```text
expression := operand
            | expression AND expression
            | expression OR expression
            | expression NOT expression
            | ( expression )

operand    := word | "exact phrase"
```

Operators are accepted case-insensitively by the application and emitted in uppercase for FTS5.

## 7. Minimum input length

Task and Document suggestions are not requested until the normalized query contains at least two searchable characters, excluding whitespace and operators.

Previous search-term suggestions may still be requested from the first character and use prefix matching against `LOG_SEARCH_WORD`.

The full search results page applies the same two-searchable-character validation unless the product requirements explicitly define a different minimum.

## 8. Suggestion queries

Task and Document suggestions use the FTS5 index for matching, then intersect the matches with the corresponding history table:

```text
FTS5 matches
    AND entity exists in its recent-access log
    AND entity is not logically deleted
    AND optional workspace filter matches
```

Within each suggestion category, order by the most recent access timestamp.

The final result is assembled as:

```text
up to 4 search terms
+ up to 3 Tasks
+ up to 3 Documents
```

Search-term suggestions retain their existing beginning-of-term match:

```text
a -> api
```

## 9. Full search-result queries

The search results page queries the complete FTS indexes and must not join to the history tables as a filtering condition.

Requirements:

- Search all active Tasks and Documents.
- Apply an optional workspace filter.
- Return the entity type and ID needed for navigation.
- Use deterministic pagination.
- Rank results with FTS5 `bm25()`.
- Define field weights so a title match ranks above a description/content match.
- Use a deterministic ID as the final tie-breaker.

Recommended initial ordering:

1. FTS5 relevance score
2. Most recently updated entity
3. Entity ID

## 10. Index synchronization

SQLite remains the source of truth. FTS5 is a derived index.

Index changes must occur in the same SQLite transaction as the entity change:

| Entity operation | FTS operation |
| --- | --- |
| Create | Insert indexed text |
| Update title/body | Replace the indexed text |
| Logical delete | Remove from the active FTS index |
| Restore | Reinsert into the active FTS index |
| Physical delete | Remove from the FTS index |

Provide an idempotent rebuild operation that:

1. Clears the FTS indexes.
2. Reindexes all non-deleted Tasks and Documents.
3. Runs an FTS integrity check.

The application should rebuild when an index version differs from the expected schema version or an integrity check fails.

## 11. Safety and validation

- Bind the FTS query as a parameter.
- Escape literal quotes.
- Reject malformed operators, unmatched quotes, and unmatched parentheses.
- Limit query length and operand count.
- Do not allow raw FTS5 column filters or unsupported FTS5 syntax from user input.
- Apply workspace and deletion filters as SQL predicates, not user-supplied FTS syntax.
- Return a validation error that the UI can display without exposing raw SQLite errors.

## 12. Testing policy

At minimum, test:

- Half-width spaces.
- Full-width spaces.
- Repeated and mixed whitespace.
- Default multi-word AND.
- Explicit AND, OR, and NOT.
- Exact phrases.
- Parenthesized expressions.
- Terms distributed across title and body fields.
- Escaped quotes and FTS reserved words.
- One-character and two-character boundaries.
- Workspace filtering.
- Logical deletion and restoration.
- Index updates after entity edits.
- Deterministic ranking and pagination.
- Japanese and English input.
- Index rebuild and integrity recovery.

## 13. Deferred decisions

The following are not included in the initial FTS5 implementation:

- Arbitrary two-character substring indexing.
- Typo tolerance or fuzzy search.
- Japanese morphological analysis.
- Synonyms and stemming.
- A separate Tantivy index or external search service.

These features should be evaluated only after measuring FTS5 with representative production data.
