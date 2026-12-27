# Boardly — a clean-room Trello-style kanban board

A zero-dependency, single-file kanban board app built as the **Round 1 entry for the Clone Hackathon** (haX.baby, Unstop 1838869, Sam Rock, solo).

## What it is

Boardly replicates the core experience of Trello — boards, lists, cards, drag-and-drop, labels, due dates and checklists — rebuilt from scratch as a **clean-room educational replica**. No Trello code, assets, branding, CSS or JavaScript was copied. The layout, styling and every line of code were written from first principles after studying how the product behaves as a user. See `BLUEPRINT.md` for the full replication breakdown.

> **Clean-room statement:** Boardly is an educational replica built for the Clone Hackathon. It is not affiliated with, endorsed by, or connected to Trello or Atlassian. The name "Boardly" and all visuals are original.

## How to run

No build step, no dependencies, no server required.

```bash
# Option 1 — open the file directly
open index.html            # macOS
xdg-open index.html        # Linux
start index.html           # Windows

# Option 2 — any static host (GitHub Pages-ready)
python3 -m http.server 8000
# then visit http://localhost:8000
```

All data is stored in your browser's `localStorage` under the key `boardly.v1`. Nothing leaves your machine.

## Features

- **Multiple boards** — create, rename, delete, switch (top-left picker)
- **Lists** — add, rename (double-click the title), delete, reorder by drag or menu
- **Cards** — title, description, labels (6 colours), due date (overdue / due-soon highlighting), checklist with progress bar
- **Drag-and-drop** — cards between/within lists and whole lists, HTML5 DnD, order persists
- **Move cards** — drag, or use the "Move to" dropdown in the card detail view
- **Search / filter** — live filtering across titles, descriptions and labels, with a match count
- **Keyboard shortcuts** — `n` new card, `/` focus search, `Esc` close dialogs
- **Seeded demo board** — "Website Redesign" with 4 lists and 7 cards on first run
- **Export / import** — download all boards as JSON; import a JSON file (new ids assigned, existing boards kept)
- **Responsive** — usable from 1440px desktop down to 390px phones (lists scroll horizontally, header wraps)

## Keyboard shortcuts

| Key | Action |
|-----|--------|
| `n` | New card in the first list |
| `/` | Focus the search box |
| `Esc` | Close card dialog / list menu, or clear search |
| `Enter` | Confirm a composer / rename |
| `Shift+Enter` | New line inside the card composer |

## Project structure

```
repo/
├── index.html    # The whole app: HTML + CSS + JS, zero dependencies
├── README.md     # This file
└── BLUEPRINT.md  # Round 1 replication architecture proposal
```

## AI disclosure

Built with **Muse, an AI assistant, plus human review**. Every line was written for this project, reviewed by the author, and is understood and owned by the author — no generated code was pasted in blind. See `BLUEPRINT.md` for the full disclosure.

## Known limits

- Single-user, single-browser: no accounts, no collaboration, no sync
- Drag-and-drop reorders within one board only (no cross-board moves)
- No attachments, comments, members, or activity log (out of scope for Round 1)
- `localStorage` has a ~5 MB browser cap; very large boards should be exported regularly
