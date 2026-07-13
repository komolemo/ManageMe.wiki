Requirements Specification

# ■ Overview of Functional Requirements
* This desktop application treats an individual’s overall work as a project and enables centralized management of daily tasks and related information.
* Tasks within a project are linked one-to-one with corresponding Document pages.
* The task management screen supports both Kanban and grid views.
* Project information can be exported in CSV format.
* Documents can be created and edited in Markdown format
* Users can search for pages and text within the Document

# ■ Detailed Requirements
## ◆ Project Management
### 1. Create Project
* Users can create projects, which serve as work units

#### Input Fields
1. Project Name (Required)
2. Project Color
3. Project Icon

### 2. Task Creation, Update, and Deletion
* Tasks can be created
* Task details can be updated
* Tasks can be deleted

#### Configuration Fields
1. Title
2. Body
3. Start Date
4. Due Date
5. Priority
6. Status
7. Bucket
8. Parent Issue
9. Child Issues
10. Milestones
11. Categories
12. Tags (multiple selections allowed)
13. Document Pages
14. References (multiple selections allowed)

### 3. Task Dependencies
* You can set one parent issue for each task
* Hierarchies support parent, child, and grandchild levels
* Circular dependencies between parent and child issues are prohibited
* If a parent-child relationship exists, a progress gauge is displayed on the parent issue

### 4. Buckets
* You can create and manage buckets to categorize tasks

#### Configuration Options
1. Bucket Name
2. Display Position

### 5. Attribute Management
* You can assign milestones, categories, and tags to tasks

#### Milestones / Categories
* Create and manage these in Project Settings
* Select from a dropdown menu when creating or editing tasks

#### Tags
* You can assign multiple tags to a single task
* When creating or editing tasks, you can search for tags by entering text
* If existing tags are available, you can select them from the search results
* If no applicable tags exist, you can add a new tag

### 6. CSV Export
* You can export project information in CSV format using the Export button

## ◆ Document
### 1. Creating Pages
* You can create a Document page by selecting the corresponding task from “Add Page”
* Pages are managed using a directory structure such as `root/main_task/sub_task/sub_sub_task`

### 2. Creating Documents
* Document pages can be created and edited in Markdown format

### 3. Display
* You can switch between the text editor view and the Markdown preview view
* You can preview `mermaid` syntax within code blocks

#### Top
* The top of the page displays registration information for the associated task

#### Bottom
* If there are child tasks, a list of child tasks is displayed at the bottom of the page
* You can switch between grid view and Kanban view for the child task list
* You can perform task operations from the child task list, and these actions sync with the project management screen

## ◆ Basic Screen Elements
### 1. Sidebar 1
* Displayed on the left side of the screen
* Displays the project list
* Displays the document list (Workplace = Project List)

### 2. Sidebar 2
* Displayed to the right of Sidebar 1 only when a Document is open
* Displays all pages within the currently selected project
* Displays in a hierarchical structure: `main_task/sub_task/sub_sub_task`

```txt
main_task
    sub_task1
        sub_sub_task1-1
        sub_sub_task1-2
    sub_task2
        sub_sub_task2-1
    sub_task3
    sub_task4
```

# ■ Technical Requirements Overview
* To be provided as a desktop application
* Use the `Tauri` framework