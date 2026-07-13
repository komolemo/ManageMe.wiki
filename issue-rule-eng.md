issue-rule

All documents are encoded in `UTF-8`

# ■ Rules for Creating Issues

## ◆ Issue Hierarchy
1. Milestone Release Management
2. Within a Milestone - Parent Issue
3. Child Issue
4. Grandchild Issue

## ◆ Ticket Name
1. Milestone Release Management
    - `${Milestone Name} Release Management`
2. Within a Milestone - Parent Issue
    - `[${Milestone Name}] ${Issue Name}`
3. Child Issue
    - `[${Milestone Name} - ${Parent Issue Name}] Issue Name`
4. Great-grandchild Issues
    - `[${Milestone Name} - ${Parent Issue Name} > ${Child Issue Name}] Issue Name`

# ■ Body Text Rules
## ◆ Parent-Child Relationships
- List child issues within the parent issue's description using a checklist ` - []`

## ◆ Branch Name
- `feature/${branch_name}`

## ◆ Main Content
1. ■ Overview
2. ■ Purpose

# ■ Documentation Creation Rules
## ◆ File Name
`ph-x-x-${issuenumber}-${filename}`
## ◆ Pattern
* Create two versions: Japanese and English (ja/eng)
* Store under `./document`
    * Include the development phase `ph-x-x` in `_Sidebar.md`
    * For English documents, group them under `Eng`
    ```md
    [[Home]]
        [[EngPages]]
            [[ph-x-x-${issuenumber}-${filename}]]
    ```
* Include the filename at the top of the file

# ■ Reference Rules
* For the current development status, refer to the English documentation in `./document` (files ending in `...-eng.md`)

# ■ Workflow Rules
1. Create a branch
2. Proceed with the work
3. Do not commit