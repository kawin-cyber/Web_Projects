# Task Manager

A full-featured task management app built with pure HTML, CSS, and JavaScript. Add, complete, delete, filter, and reorder tasks — all saved to your browser's local storage.

## Features

- **Add Tasks** — Type a task and press Enter or click "Add"
- **Toggle Completion** — Check off tasks with a smooth strike‑through animation
- **Delete Tasks** — Remove tasks with a fade‑out animation
- **Filter Tasks** — Switch between **All**, **Active**, and **Completed** views
- **Drag & Drop Reorder** — Rearrange tasks by dragging the handle on the left
- **Persistent Storage** — Tasks are saved to `localStorage` and survive page reloads
- **Live Stats** — Shows total task count and completed task count
- **Accessible** — ARIA roles, keyboard navigation, and `prefers-reduced-motion` / `prefers-contrast: high` support
- **Responsive** — Works on desktop and mobile (breakpoint at 560px)

## How to Use

1. Open `taskmanager.html` in any modern browser.
2. Type a task in the input field and press **Enter** or click **Add**.
3. Click the checkbox to mark a task as completed.
4. Click **Delete** to remove a task.
5. Use the filter tabs (**All / Active / Completed**) to change the view.
6. Drag the hamburger handle (≡) on any task to reorder the list.

## Screenshots

![Task Manager Screenshot](screenshots/taskmanager.png)


## File Structure

```
taskmanager.html   — Single-file application (HTML, CSS, and JS inline)
```

## Browser Support

Works in all modern browsers (Chrome, Firefox, Safari, Edge).
