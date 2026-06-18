# Task-Sync Compose Foundation Plan

## Goal
Build the foundational UI for the Task-Sync Android app using Kotlin, Jetpack Compose (Material 3), and MVVM. The first version should be fully previewable with dummy data and StateFlow-backed ViewModels, while keeping the code modular and ready for future database integration.

## Checklist
- [ ] Migrate the app entry point from XML-based UI to a Compose `MainActivity`.
- [ ] Add Compose, Material 3, and Navigation dependencies in Gradle.
- [ ] Create core data models for tasks, task status, priority tag, and workspace ownership.
- [ ] Implement `TaskViewModel` with `StateFlow` and dummy data.
- [ ] Add navigation flow: Login/Join Workspace -> Main Dashboard -> Kanban Board.
- [ ] Build Dashboard with top 3 priority tasks.
- [ ] Build Kanban board with 3 columns and drag-and-drop-ready interactions.
- [ ] Add task detail modal bottom sheet with collaboration controls.
- [ ] Add previews and lightweight UI test hooks where practical.

## Implementation Plan

### 1) App setup and dependency migration
- Keep the single-module structure (`:app`) and modernize the app shell for Compose.
- Update `app/build.gradle.kts` to include the Compose toolchain and libraries needed for:
  - `androidx.activity:activity-compose`
  - `androidx.navigation:navigation-compose`
  - `androidx.lifecycle:lifecycle-viewmodel-compose`
  - Material 3 Compose
- Ensure `MainActivity` uses `setContent {}` instead of inflating `activity_main.xml`.
- Keep `Theme.TaskSync` as the app theme source and map it into Compose theme wrappers.

### 2) Core app architecture
- Use a simple MVVM structure:
  - `data` / `model` layer for UI state objects
  - `ui` layer for composables and navigation
  - `viewmodel` layer for state and events
- Model the app around a single source of truth in `TaskViewModel`.
- Use `StateFlow` for UI state so screens can render from one observable state tree.

### 3) Domain models and dummy state
- Create dummy models for:
  - `Task(id, title, description, status, tagColor, dueDate, assignee)`
  - `Workspace(workspaceId, isCurrentUserOwner)`
  - `TaskStatus` enum or sealed type with `ToDo`, `InProgress`, `Done`
  - priority/tag enum values such as `Urgent`, `Frontend`, `Backend`
- Seed the ViewModel with sample tasks and workspace ownership state.
- Include placeholder functions:
  - `moveTaskStatus(taskId, newStatus)`
  - `addComment(taskId, text)`
  - `updateTaskTag(taskId, color)`

### 4) Navigation flow
- Use Compose Navigation with a simple app graph:
  - Login / Join Workspace screen
  - Main Dashboard screen
  - Kanban Board screen
- Keep navigation state explicit so the flow can be previewed and extended later.
- Prefer a small top-level `NavHost` with route constants to avoid hardcoded strings.

### 5) Screen: Dashboard
- Build a clean landing screen with a welcoming header like `Welcome back`.
- Add a section titled `Your Top Priority Tasks`.
- Show a maximum of 3 task cards, derived from the dummy task list.
- Each task card should include:
  - Task title
  - Due date
  - Priority color tag / chip
- Make the layout responsive and visually light, aligned with Lean UX.

### 6) Screen: Kanban board
- Create three clear columns: `To-Do`, `In Progress`, and `Done`.
- Use a responsive layout:
  - side-by-side columns on wide/tablet/landscape layouts
  - horizontal swipe/pager-friendly arrangement when space is limited
- Prepare for drag-and-drop by designing each task card to be movable between lanes.
- If full DnD is deferred, implement long-press interaction placeholders and clear move affordances.
- Add a small owner badge/crown icon in the top-right of the board when `isCurrentUserOwner` is true.

### 7) Screen: Task detail bottom sheet
- Open a `ModalBottomSheet` when a task card is tapped.
- Include in the sheet:
  - Task title
  - Task description
  - Priority visual tags using chips
  - Comment/chat section for context-specific collaboration
  - Delete Task button shown only when `isOwner` is true
- Keep the sheet driven by ViewModel state so the same UI works from both Dashboard and Kanban.

### 8) UI composition and code organization
- Split the UI into small composables such as:
  - `TaskApp`
  - `AppNavGraph`
  - `LoginScreen`
  - `DashboardScreen`
  - `KanbanBoardScreen`
  - `TaskCard`
  - `TaskDetailBottomSheet`
  - `KanbanColumn`
- Keep composables stateless where possible and pass state/events from the ViewModel.
- Use Material 3 components consistently: cards, chips, modal bottom sheet, top app bar, and icons.

### 9) Previewability and refinement
- Add preview-friendly state objects or fake ViewModel instances where useful.
- Ensure screens can be previewed without backend/database dependencies.
- Keep all placeholder functions no-op or log-only until persistence is added.

## Notes for refinement
- Preserve the existing project constraints until the Compose migration is applied.
- Keep the implementation modular so database, auth, and collaboration features can be added later without rewriting the UI shell.
- Favor clear UX over overbuilt interactions in the first pass.

