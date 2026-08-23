# Coding Rules

Save all documentation and source code as UTF-8.

Japanese version: [Coding-Rule.md](./Coding-Rule.md)

## 1. Purpose

This document defines the shared standards for implementing, modifying, and reviewing ManageMe. It is a reference for both human developers and Codex when generating, changing, or reviewing code, and is intended to ensure consistency, readability, maintainability, and performance.

Apply these rules to existing code where practical. If a rule conflicts with the established design or a third-party library constraint, assess the impact and document the reason for an exception when necessary.

## 2. General Principles

- Preserve TypeScript and React type safety. Do not use `any`, type assertions, or non-null assertions without a clear reason.
- Give each component, function, and hook a single responsibility and a name that describes that responsibility.
- Extract repeated behavior into a function, hook, or component at a boundary with a clear responsibility.
- Comments on complex code should explain why it is needed rather than restating what it does.
- Do not leave unused code, imports, or debug output.
- Keep changes as small as practical and verify compatibility with existing consumers.

## 3. Naming

- React components, types, interfaces, and enums: `PascalCase`
- Functions, variables, and hooks: `camelCase`
- Constants: use `camelCase` by default. `UPPER_SNAKE_CASE` may be used for application-wide immutable constants.
- Custom hooks: begin the name with `use`.
- Booleans: use a prefix such as `is`, `has`, `can`, or `should` that communicates the condition.
- Component files: use the same `PascalCase` name as the exported component.

Prefer meaningful names over abbreviations, and use the same term for the same concept throughout the codebase.

## 4. TypeScript and Functions

Define explicit types for public functions, component Props, and shared data. Do not add redundant annotations to local variables when their types are clear from inference.

### 4.1 Argument Definitions

When a function has multiple arguments, place each argument definition—its name and type—on a separate line. Do not place multiple argument definitions on one line. Public functions must also declare their return type.

```ts
// Good
function updateTask(
  taskId: string,
  title: string,
  completed: boolean,
): Promise<void> {
  // ...
}

// Bad
function updateTask(taskId: string, title: string, completed: boolean) {
  // ...
}
```

In Props and option objects, place each property name and type on its own line as well.

```ts
type TaskEditorProps = {
  taskId: string;
  initialTitle: string;
  onSave: (title: string) => Promise<void>;
};
```

A single short and clear argument may remain on one line. Prefer a named object argument when the argument list is likely to grow or contains several values of the same primitive type.

## 5. React / JSX

- Component rendering must be free of side effects. Put communication, subscriptions, and DOM integration in an appropriate event handler or `useEffect`.
- Place state in the narrowest component that needs it.
- Do not store a value in state when it can be derived from existing state.
- Use a stable, unique `key` for array elements that remains valid after insertions and reordering. Do not normally use an array index.
- Move long conditions and transformations out of JSX into a meaningful variable, function, or child component.
- Do not use `useMemo`, `useCallback`, or `React.memo` by default. Use them after considering render scope and computation cost.

### 5.1 `jsx.element` Organization

Organize the JSX elements that make up a screen using the following hierarchy:

```text
page
└─ parts-layout
   └─ parts
```

- `page`: A routed screen. It coordinates data loading, page-level state, and parts-layout components.
- `parts-layout`: A collection of `parts` grouped by layout, such as a dropdown menu, table, form, or toolbar.
- `parts`: Each individual interactive or minimal display element, such as a button, input, menu item, or table cell.

Do not concentrate the implementation details of individual interactions in a `page`. Do not split components solely for hypothetical reuse; use responsibility, state boundaries, and render scope as the boundaries.

Recommended layout:

```text
src/pages/ProjectPage/
├─ ProjectPage.tsx                 # page
├─ ProjectTable/                   # parts-layout
│  ├─ ProjectTable.tsx
│  ├─ ProjectTableRow.tsx          # parts
│  └─ ProjectNameInput.tsx         # parts
└─ ProjectActionsMenu/             # parts-layout
   ├─ ProjectActionsMenu.tsx
   └─ DeleteProjectMenuItem.tsx    # parts
```

## 6. Rendering During Text Input

Do not place a live text-input value in page-level state or a broad Context / Store when doing so would re-render the whole screen for every keystroke.

Use the following method:

1. Extract the input into a `parts` component.
2. Keep the draft value in local state (`useState`) inside that input component. If the value does not need to be reflected immediately in React-rendered UI, an uncontrolled input with `useRef` is also acceptable.
3. Send only the committed value to the parent, Context, Zustand, or backend on blur, submit, or an explicit confirmation action. If incremental notification is required, such as for live search, debounce it to avoid high-frequency updates before commit.
4. Extract unrelated expensive regions into child components. Use `React.memo` only when needed, and keep object, array, and callback Props referentially stable.

```tsx
type TitleInputProps = {
  initialValue: string;
  onCommit: (value: string) => void;
};

const TitleInput = React.memo(function TitleInput({
  initialValue,
  onCommit,
}: TitleInputProps) {
  const [draft, setDraft] = useState(initialValue);

  return (
    <input
      value={draft}
      onChange={(event) => setDraft(event.target.value)}
      onBlur={() => onCommit(draft)}
    />
  );
});
```

In this example, keystrokes re-render only `TitleInput`; the page updates only when the value is committed by `onBlur`. `React.memo` alone cannot prevent a full-screen render if the draft state remains in the page, so narrowing state ownership is the first step.

## 7. State and Data Updates

- Keep temporary state used only by a UI element inside that component.
- Put state in Context or Zustand only when it must be shared by separate areas.
- Subscribe to only the required Store values with a selector; do not subscribe to the entire Store.
- Do not swallow persistence or communication failures. Provide an error state from which the user can recover.
- In asynchronous flows, account for duplicate submissions, stale responses overwriting current data, and updates after unmounting.

## 8. Styling and Accessibility

- Prefer existing UI components and Tailwind conventions. Do not duplicate an existing visual implementation.
- Use semantic HTML elements for interactions; do not substitute a clickable `div` for a button.
- Associate every form control with an identifiable label.
- Preserve keyboard operation, visible focus, and sufficient color contrast.
- Give icon-only buttons an accessible name.

## 9. Quality Checks

After making a change, perform the checks appropriate to its scope:

- Confirm that TypeScript checks and the project build pass.
- Verify primary interactions, error cases, empty states, and boundary values on the affected screen.
- Use the React DevTools Profiler or component-level instrumentation to confirm that typing does not re-render the `page` or unrelated parts-layout components.
- When the project has a test environment, add tests for new logic covering the normal path and important failure paths.
- Update the related Wiki pages when specifications or structure change.
