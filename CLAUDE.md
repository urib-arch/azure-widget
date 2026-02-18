# CLAUDE.md — Azure Widget Codebase Guide

## Repository Overview

This repository contains a single-file popup widget (`azure-popup.html`) that integrates **Azure DevOps** with **Zoho Desk**. It is a standalone HTML page with no build system, no package manager, and no external dependencies.

The widget is intended to be opened as a popup from within a Zoho Desk ticket. It lets a support agent browse open Azure DevOps work items, select one or more, and save them to the associated Zoho Desk ticket.

---

## Codebase Structure

```
azure-widget/
├── azure-popup.html   # The entire widget — HTML + CSS + JS in one file
└── README.md          # One-line project description
```

There is no `src/` directory, no `package.json`, no build output folder, and no test suite. All logic, styles, and markup live inside `azure-popup.html`.

---

## Technology Stack

- **Vanilla HTML5/CSS3/JavaScript** — no frameworks, no transpilation, no bundling
- **RTL layout** — the page is written in Hebrew (`lang="he"`, `dir="rtl"`)
- **Fetch API** — used for all HTTP communication (no XMLHttpRequest)
- **Cloudflare Worker** — backend proxy (`https://azure-proxy.uri-b.workers.dev`)
- No linters, formatters, or test runners are configured

---

## Architecture

The widget does **not** talk directly to Azure DevOps or Zoho Desk. All API calls are proxied through a Cloudflare Worker:

```
[Popup Widget (this repo)]
        |
        | GET  → fetch work items from Azure DevOps
        | POST → save selected items to Zoho Desk ticket
        ▼
[Cloudflare Worker: https://azure-proxy.uri-b.workers.dev]
        |           |
        ▼           ▼
  Azure DevOps   Zoho Desk API
```

### Flow

1. The widget is opened as a popup with a `ticketId` URL query parameter:
   - Accepted as `?ticketid=...` or `?ticketId=...` (case-insensitive)
2. The user clicks "טען משימות" (Load Tasks) → `loadWorkItems()` fires a `GET` to the Cloudflare Worker.
3. The worker returns `{ success: true, items: [...] }`. Each item contains `fields['System.Id']`, `fields['System.Title']`, `fields['System.WorkItemType']`, and `fields['System.State']`.
4. The user clicks items to toggle selection. Selected items are stored in the `selectedItems` array.
5. The user clicks "שמור משימות" (Save Tasks) → `saveToZoho()` fires a `POST` with:
   ```json
   {
     "ticketId": "<zoho-ticket-id>",
     "selectedItems": [{ "id": ..., "type": ..., "title": ... }]
   }
   ```
6. On success the popup closes itself after 2 seconds (`window.close()`).

---

## Key JavaScript Functions

| Function | Location | Description |
|---|---|---|
| `loadWorkItems()` | `azure-popup.html:205` | Fetches open work items from the proxy via GET |
| `displayItems(items)` | `azure-popup.html:253` | Renders the work item list as HTML |
| `toggleItem(id)` | `azure-popup.html:278` | Adds/removes an item from `selectedItems` |
| `updateCount()` | `azure-popup.html:300` | Updates the selected-count badge and save button state |
| `saveToZoho()` | `azure-popup.html:308` | POSTs selected items to the proxy; closes the window on success |
| `showMessage(type, text)` | `azure-popup.html:356` | Shows an info/success/error banner to the user |
| `escapeHtml(text)` | `azure-popup.html:363` | XSS-safe HTML escaping using a temporary DOM element |

---

## State Management

Two module-level variables hold all runtime state:

```js
let selectedItems = [];  // Objects: { id, type, title }
let allItems = [];       // Raw API response items from Azure DevOps
```

`ticketId` is read once at page load from `window.location.search` and is immutable for the session.

---

## CSS Conventions

- CSS is embedded in a `<style>` block in the `<head>`.
- All layout uses flexbox; no grid.
- The design system uses a purple gradient (`#667eea` → `#764ba2`) as the primary brand colour.
- RTL-specific properties: `dir="rtl"` on `<html>`, `border-right` used for left-side accents (visually right in RTL).
- Message types map to classes: `.message.error`, `.message.success`, `.message.info`.
- Work item type `Bug` gets the `.type-bug` class (red); all others default to blue.

---

## Localization / Language

The UI is entirely in **Hebrew**. When modifying user-facing strings:

- Use right-to-left phrasing.
- Keep `dir="rtl"` and `lang="he"` on the root `<html>` element.
- Do **not** add English strings directly to the UI without a Hebrew equivalent.

---

## Development Workflow

Because this is a single static HTML file, the development cycle is minimal:

1. Edit `azure-popup.html` directly.
2. Open the file in a browser (or serve it with a simple HTTP server) to test locally.
3. To test the full integration flow, the `ticketId` URL parameter must be present:
   ```
   file:///path/to/azure-popup.html?ticketId=TEST-123
   ```
4. The Cloudflare Worker URL is hardcoded at the top of the `<script>` block:
   ```js
   const CLOUDFLARE_WORKER_URL = 'https://azure-proxy.uri-b.workers.dev';
   ```
   Update this constant if the worker URL changes.
5. There is no build step, no `npm install`, and no test suite to run before committing.

---

## Security Notes

- User-supplied data from the API (work item titles, types, states) is always passed through `escapeHtml()` before being inserted into the DOM. Do **not** bypass this with `innerHTML` on raw API values.
- The `ticketId` taken from the URL query string is sent in the POST body but is never rendered directly as HTML.
- The Cloudflare Worker holds all API credentials (Azure DevOps PAT, Zoho OAuth tokens). This widget itself contains no secrets.

---

## Editing Conventions

- Keep all code (HTML, CSS, JS) in the single `azure-popup.html` file. Do not split into separate files unless explicitly requested.
- Prefer `function` declarations over arrow functions for top-level named functions (matches the existing code style).
- Use `Array.prototype.find` / `findIndex` / `forEach` rather than `for...of` loops (matches existing style).
- Do not add external script or stylesheet dependencies.
- Do not introduce a build tool (webpack, Vite, etc.) without explicit discussion.

---

## Git Workflow

- The main production branch is `master`.
- Feature work is done on branches prefixed with `claude/`.
- Commit messages are short and imperative (e.g., `Update azure-popup.html`, `Add error handling for empty response`).
- There are no CI/CD pipelines configured in this repository.
