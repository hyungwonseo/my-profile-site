# Plan: Simple Todo Webpage

## Context
User has an existing single-file portfolio site (`index.html`) built with vanilla HTML/CSS/JS using a dark theme with indigo/purple/cyan gradient accents. They want a simple todo webpage created in the same style.

## Approach
Create a new `todo.html` file that:
- Matches the existing design system (dark theme, Inter font, same CSS variables)
- Is fully self-contained (no build tools, no external frameworks)
- Stores todos in `localStorage` for persistence across reloads

## Features
- Add new todo items (input + button or Enter key)
- Mark todos as complete (checkbox/click)
- Delete individual todos
- Filter by All / Active / Completed
- Show remaining count
- LocalStorage persistence

## Design System (matching `index.html`)
- Background: `#0f172a` (primary), `#1e293b` (secondary)
- Accent gradient: indigo `#6366f1`, purple `#8b5cf6`, cyan `#06b6d4`
- Font: Inter via Google Fonts
- Cards: dark bg, 1px border, hover lift + glow
- Responsive layout (mobile-friendly)

## File to Create
- `C:\Users\SEO\workspaces\my-profile-site\todo.html`

## Verification
- Open `todo.html` in a browser
- Add todos, mark complete, delete, filter — all should work
- Refresh page — todos should persist via localStorage
