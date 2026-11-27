# StepWise

A lightweight, browser-based hierarchical task management application. StepWise helps you break down projects into nested tasks, track progress, and organize your work visually.

This application was developed with [Claude Code](https://claude.ai/claude-code).

## Features

- **Hierarchical Task Structure**: Create nested tasks with unlimited depth to break down complex projects
- **Status Tracking**: Track tasks as New, In Progress, or Done with automatic parent status updates
- **Progress Visualization**: See completion percentages at every level of your task hierarchy
- **Drag and Drop**: Reorganize tasks by dragging and dropping between parent nodes
- **Keyboard Navigation**: Navigate and manage tasks efficiently with keyboard shortcuts
- **Search**: Quickly find tasks by name or description
- **Undo/Redo**: Full history support for all changes
- **Import/Export**: Save and load your task lists as JSON files
- **No Backend Required**: Runs entirely in the browser with no server dependencies

## Usage

Open [StepWise.html](StepWise.html) in any modern web browser.

### Keyboard Shortcuts

`Mod` is ⌘ on macOS and Ctrl elsewhere. Press `?` in the app for the full list.

| Key | Action |
|-----|--------|
| ↑ / ↓ (or k / j) | Previous / next visible task |
| ← (or h) | Collapse, or go to parent |
| → (or l) | Expand, or go to first subtask |
| Space | Expand/collapse |
| Enter | New task below (inline) |
| Shift+Enter | New subtask |
| Tab / Shift+Tab | Indent / outdent |
| e or F2 | Rename inline |
| d | Edit description |
| Delete / Backspace | Delete task (undo from the toast or with Mod+Z) |
| 1 / 2 / 3, x | Set status New / In Progress / Done, toggle done |
| Alt+↑ / Alt+↓ | Move task up / down |
| Mod+Z, Mod+Shift+Z | Undo, redo |
| / or Mod+F | Search |
| Mod+K | Command palette |
| v | Switch outline / timeline |
| Mod+\ | Toggle sidebar |

While typing a task name: Enter saves and starts the next task, Tab / Shift+Tab indent / outdent, Esc cancels.
