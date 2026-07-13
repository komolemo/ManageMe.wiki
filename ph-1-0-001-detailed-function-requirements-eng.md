ph-0-1-000-detailed-function-requirements-eng

# ■ Overview
This document expands `Requirments.md` into detailed functional requirements for ManageMe. Each function is described with its purpose, inputs, behavior, validation rules, outputs, and synchronization points.

# ■ Purpose
The purpose of this document is to clarify the expected behavior of each function before implementation, reduce ambiguity during issue creation, and provide a shared reference for development and testing.

# ■ Common Requirements
* The application is provided as a desktop application using `Tauri`.
* All documents and persisted text data are encoded in `UTF-8`.
* Each project acts as a workspace that contains tasks, Document pages, task attributes, and exportable project data.
* A task and its Document page have a one-to-one relationship.
* Task-related operations performed from the project management screen and from Document page child-task areas must stay synchronized.
* Dates are handled as calendar dates. Time-of-day handling is out of scope unless specified later.
* Deleting data that may affect related records must require user confirmation.

# ■ Functional Requirements
## ◆ F-01 Project Creation and Workspace Management
### Overview
Users can create projects that serve as independent workspaces.

### Inputs
1. Project Name: required
2. Project Color: optional
3. Project Icon: optional

### Behavior
* When a project is created, the application creates a workspace for tasks, Document pages, buckets, milestones, categories, tags, and references.
* The project appears in Sidebar 1 immediately after creation.
* The project name is used as the primary display label throughout the application.
* Project color and icon are used as visual identifiers in project lists and project-related screens.

### Validation
* Project Name must not be empty.
* Project Name should be trimmed before validation and saving.
* Duplicate project names should be prevented within the same local application profile, or clearly disambiguated in the UI.

### Output
* A new project workspace is created.
* The project is selectable from Sidebar 1.

## ◆ F-02 Task Creation, Update, and Deletion
### Overview
Users can create, edit, and delete tasks within a project.

### Inputs
1. Title
2. Body
3. Start Date
4. Due Date
5. Priority
6. Progress Status
7. Bucket
8. Parent Issue
9. Child Issues
10. Milestone
11. Category
12. Tags
13. Document Page
14. References

### Behavior
* A task belongs to exactly one project.
* A task can be displayed in both Kanban view and grid view.
* Updating a task from any supported screen updates the same underlying task data.
* Deleting a task removes it from Kanban view, grid view, related child-task lists, and search results.
* If a task has an associated Document page, the deletion flow must clearly indicate the effect on the Document page.

### Validation
* Title must not be empty.
* Due Date must not be earlier than Start Date when both are set.
* Status, Priority, Bucket, Milestone, and Category must use valid values for the selected project.
* Multiple tags and references are allowed.

### Output
* Created and updated tasks are reflected in all task views.
* Deleted tasks are no longer available through task views or Document task references.

## ◆ F-03 Task Dependency Management
### Overview
Users can define parent-child relationships between tasks.

### Behavior
* Each task can have at most one parent issue.
* The supported hierarchy depth is parent, child, and grandchild.
* A task with child issues displays child issue information in the related project and Document contexts.
* A parent issue displays a progress gauge when it has child issues.

### Validation
* Circular parent-child relationships are prohibited.
* A task cannot be set as its own parent.
* A hierarchy deeper than grandchild level is not allowed.
* Parent issue candidates must belong to the same project.

### Output
* Parent-child relationships are reflected in task lists, Document page hierarchy, Sidebar 2, and progress display.

## ◆ F-04 Bucket Management
### Overview
Users can create and manage buckets to categorize tasks.

### Inputs
1. Bucket Name
2. Display Position

### Behavior
* Buckets are managed per project.
* Buckets are used as grouping columns or sections in task views.
* Display Position controls the ordering of buckets in Kanban and related task views.
* Tasks can be assigned to a bucket during task creation or editing.

### Validation
* Bucket Name must not be empty.
* Display Position must be unique or resolved deterministically within the project.
* Deleting a bucket that contains tasks must require confirmation and a reassignment or fallback behavior.

### Output
* Bucket changes are reflected in task creation, task editing, Kanban view, and grid filters or columns.

## ◆ F-05 Attribute Management
### Overview
Users can manage milestones, categories, and tags used by tasks.

### Behavior
* Milestones and categories are created and managed in Project Settings.
* Milestones and categories are selected from dropdown menus during task creation and editing.
* Tags can be searched by text input during task creation and editing.
* Existing tags can be selected from search results.
* If no applicable tag exists, users can add a new tag.

### Validation
* Attribute values are scoped to the selected project.
* Empty milestone, category, and tag names are not allowed.
* Duplicate tags should be prevented or merged within the same project.

### Output
* Attribute changes are available to task forms, filtering, search, and display components.

## ◆ F-06 CSV Export
### Overview
Users can export project information in CSV format.

### Behavior
* CSV export is triggered from the Export button.
* Export includes task information and related project attributes required for project review.
* Exported values must preserve readable labels for status, priority, bucket, milestone, category, tags, and references.
* Multiple values such as tags and references must be represented in a consistent delimiter format.

### Validation
* Export requires a selected project.
* If there are no tasks, the export should still include headers.

### Output
* A CSV file is generated for the selected project.
* The file is encoded in `UTF-8`.

## ◆ F-07 Document Page Creation and Document Editing
### Overview
Users can create and edit Document pages linked to tasks.

### Behavior
* A Document page is created by selecting a corresponding task from “Add Page”.
* Each task can have at most one Document page.
* Document pages are created and edited in Markdown format.
* Pages are managed in a directory-like structure such as `root/main_task/sub_task/sub_sub_task`.
* Moving or changing task hierarchy should update the displayed Document page hierarchy.

### Validation
* A Document page cannot be created without selecting a task.
* A second Document page cannot be created for a task that already has one.
* Markdown content is saved as text encoded in `UTF-8`.

### Output
* A Document page linked to the selected task is created.
* The page appears in Sidebar 2 and Document search results.

## ◆ F-08 Document Display and Preview
### Overview
Users can view Document pages as editable text and as rendered Markdown.

### Behavior
* Users can switch between text editor view and Markdown preview view.
* Markdown preview renders standard Markdown syntax.
* Code blocks with `mermaid` syntax can be previewed as diagrams.
* The top of the page displays registration information for the associated task.
* If child tasks exist, the bottom of the page displays a child task list.
* The child task list supports grid view and Kanban view.
* Task operations performed from the child task list are synchronized with project management screens.

### Validation
* Invalid `mermaid` syntax should not break the entire Document page display.
* If the linked task is deleted or unavailable, the page must show a clear missing-task state.

### Output
* Users can review task context, documentation, and child task status from a single Document page.

## ◆ F-09 Document Search
### Overview
Users can search Document pages and text within Document content.

### Behavior
* Search targets page titles, associated task titles, and Document body text.
* Search results should identify the matching page and enough context for users to choose the correct result.
* Selecting a search result opens the corresponding Document page.

### Validation
* Empty search input should not execute a broad expensive search.
* Search is scoped to the selected project unless a global search mode is added later.

### Output
* Matching Document pages are displayed as search results.

## ◆ F-10 Basic Screen Elements
### Overview
The application provides two sidebars for project and Document navigation.

### Sidebar 1
* Displayed on the left side of the screen.
* Displays the project list.
* Displays the Document list, where workplace means project list.
* Selecting a project changes the active workspace.

### Sidebar 2
* Displayed to the right of Sidebar 1 only when a Document is open.
* Displays all pages within the currently selected project.
* Displays pages in the hierarchy `main_task/sub_task/sub_sub_task`.
* Selecting a page opens the corresponding Document page.

### Output
* Users can navigate projects and Document pages without losing the current task context.

# ■ Acceptance Criteria Summary
* A user can create a project and see it in Sidebar 1.
* A user can create, update, delete, and view tasks in both Kanban and grid views.
* A user can define valid task dependencies up to grandchild level.
* A user cannot create circular dependencies.
* A user can manage buckets, milestones, categories, and tags per project.
* A user can export selected project data as a `UTF-8` CSV file.
* A user can create one Document page per task and edit it in Markdown.
* A user can preview Markdown and `mermaid` code blocks.
* A user can search Document pages and open a selected result.
* Sidebar navigation reflects project and Document hierarchy.
