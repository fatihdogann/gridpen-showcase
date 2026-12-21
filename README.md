# Gridpen

**English** · [Türkçe](README.tr.md)

**Think, calculate and visualize in one workspace.**

Gridpen combines tables, formulas, charts, notes and slides on an infinite canvas.
Pages, diagrams and data can connect; editing a table updates its linked chart
in the same workspace.

| Link | Access |
| --- | --- |
| [Live app](https://gridpen.mehmetfatihdogan.com.tr/app) | Account-based workspace access |
| [Interactive demo](https://gridpen.mehmetfatihdogan.com.tr/demo?node=finance) | Explore a sample finance board in your browser |
| [Product website](https://gridpen.mehmetfatihdogan.com.tr/) | Features and product overview |
| [Usage guides](https://gridpen.mehmetfatihdogan.com.tr/#guides) | Step-by-step guides with screenshots, including working with an AI agent |
| [Performance case study](docs/table-edit-case.md) | A single edit in a 100,000-cell table, with browser measurements and a recording |

![Gridpen: finance board with tables, calculation cards, linked charts and a flow diagram, on desktop and iPhone](assets/card-en.webp)

## Engineering highlights

- **Own formula engine:** Excel-syntax formulas, including `FILTER`, `SORT` and `UNIQUE`; linked charts recalculate when a cell changes.
- **Local-first on CRDTs:** boards are stored on the device as Yjs documents and keep working offline; cloud sync is optional per workspace.
- **Measured at scale:** a single edit in a 100,000-cell table is measured in the browser and documented in a [case study](docs/table-edit-case.md).
- **Scoped AI access:** agents connect over MCP with their own credentials and board-level permissions, separate from account sessions.
- **Role-based sharing:** invites default to view-only, and joining requires a verified account.

## Features

- **Infinite canvas:** shapes, drawing, connectors, notes, frames and alignment tools.
- **Tables and formulas:** cell editing, Excel-syntax formulas including `FILTER`, `SORT` and `UNIQUE`, sorting/filtering and data import/export.
- **Linked charts:** visualize table data on the same board.
- **Rich-text pages:** ready-made page layouts, tables and callouts, task lists, code and Markdown, math and files.
- **Presentations:** slides built from the board, speaker notes and a presenter mode; start from a PDF or PowerPoint file.
- **Tasks:** kanban and checklists with due dates, owners and a calendar view.
- **Import and export:** PowerPoint, Excalidraw drawings and PDF in; board, page and slide exports out.
- **Collaboration:** invite several people at once, live cursors and reactions.
- **Workspaces:** organize boards and pages, search board content, trash and backups.
- **Offline work and sync:** local persistence, optional cloud sync, Turkish/English and light/dark themes.
- **AI agent access:** an MCP-capable agent builds tables and edits boards within scoped permissions; an agent window and usage guides are built into the app.

![Gridpen presentations: slide list, a slide with a table and chart, and speaker notes](assets/deck-en.webp)
![Gridpen tasks: checklist and kanban with due dates and owners](assets/tasks-en.webp)
![Gridpen AI agent window: connection status and permitted boards](assets/agent-en.webp)

## Technology

| Layer | Technology and purpose |
| --- | --- |
| Interface | React, TypeScript, Vite; canvas and editing tools |
| Document model | Yjs; CRDT-based document state |
| Local persistence | IndexedDB, y-indexeddb; on-device document storage |
| Accounts and API | Node.js, Hono, SQLite; sessions, access and synchronization |
| Calculation and visualization | Custom Excel-syntax formula engine, Formula.js, ECharts |
| Text / code / PDF | Tiptap, CodeMirror, PDF.js, KaTeX |
| Checks | Vitest, Playwright and TypeScript |

## Architecture

```mermaid
flowchart LR
    UI[React - canvas, tables and pages] --> Doc[Yjs document model]
    Doc <--> Local[(IndexedDB)]
    Doc <-->|Optional sync| API[Node.js / Hono API]
    API --> DB[(SQLite - accounts and documents)]
    API --> Assets[File / asset storage]
    Agent[Authorized AI agent - MCP] --> API
```

The Yjs document model provides a shared data format for local editing and server
sync. Calculation, visualization and text editing operate on that model.
Agent access uses separate credentials and permission scopes from account sessions.

## Developer

**Mehmet Fatih Doğan** — product design, canvas and document model,
calculation/chart integrations, API, synchronization, tests and deployment.

[Portfolio & contact](https://mehmetfatihdogan.com.tr/en/) · [GitHub](https://github.com/fatihdogann)

This repository contains the product showcase and architecture overview.
Screenshots show sample boards; privacy policies and terms are available on the live site.
