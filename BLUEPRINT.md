# BLUEPRINT — Replication Architecture Proposal: Trello

**Project:** Boardly — clean-room Trello-style kanban board
**Hackathon:** Clone Hackathon, Round 1 (haX.baby, Unstop 1838869)
**Entrant:** Sam Rock (samrock9589@gmail.com), solo
**Status:** Round 1 build complete — `index.html` (single file, zero dependencies). This document is the architecture proposal behind it and the plan for the finale build.

---

## 1. Interface decomposition

Trello's surface decomposes into five layers, each mapped to a Boardly feature:

| Trello layer | What the user sees | Boardly equivalent (Round 1) |
|---|---|---|
| **Workspace / home** | Board picker, recent boards, templates | Top-bar board `<select>` + New / Rename / Delete |
| **Board** | Horizontal strip of lists on a coloured background, board title, menu | Full-width board area, coloured background, board picker |
| **List** | Vertical column: title, card stack, "Add a card" composer, list menu | `.list` column with header, scrollable card stack, composer, `•••` menu |
| **Card** | Title, label chips, due-date badge, checklist progress, description icon | `.card` with label chips, due badge (overdue / due-soon states), `☑ n/m` |
| **Card detail** | Modal: title, list name, labels, due date, description, checklist, move, delete | Modal overlay with all of the above |
| **Global chrome** | Search box, header actions | Live search with match count; Export / Import in the header |

Deliberately **not** replicated in Round 1: members/avatars, comments, activity feed, attachments, power-ups, templates, workspace sharing — all are collaboration features that need a backend and are out of scope for a clean-room single-user build.

### Interaction inventory (observed behaviour, rebuilt from scratch)

- Click a card → detail modal opens; `Esc` or backdrop click closes it.
- Drag a card → the card follows the pointer; dropping between two cards inserts there; dropping on an empty list appends.
- Drag a list by its header → the whole column reorders.
- Double-click a list title → inline rename.
- Type in search → non-matching cards hide immediately, with a live "n of m cards" count.
- `n` opens a card composer in the first list; `Enter` saves and re-opens it for rapid entry.

---

## 2. Component tree

```
App (index.html)
├── Header
│   ├── Logo ("Boardly")
│   ├── BoardPicker (select + New/Rename/Delete buttons)
│   ├── SearchBox (input + live match count)
│   └── DataActions (Export JSON / Import JSON)
├── BoardArea (horizontal scroll)
│   ├── List[]                     (draggable column)
│   │   ├── ListHeader (grip, title, count, ••• menu)
│   │   ├── CardStack (drop zone)
│   │   │   └── Card[]             (draggable; label chips, title, meta badges)
│   │   └── AddCardComposer (textarea + Add / ✕)
│   └── AddList (button → inline composer)
├── CardModal (overlay)
│   ├── TitleEditor, ListLabel
│   ├── LabelPicker (6 colours, toggle)
│   ├── DueDate (date input + Clear)
│   ├── DescriptionEditor
│   ├── Checklist (progress bar, toggle, add, delete)
│   └── Actions (Move-to select, Delete, Done)
├── ListMenu (popover: rename, move left/right, delete)
├── Toast (transient feedback)
└── Footer (clean-room disclaimer + shortcut hints)
```

State lives in one plain object; rendering is a full re-render of the board area on every mutation (`render()`), with targeted re-renders inside the modal. This keeps the data flow one-directional and trivially debuggable at Round 1 scale.

---

## 3. Data model

```ts
// Entities and fields (TypeScript shape used by the finale plan;
// the Round 1 build uses the same shape as plain JS objects.)

interface ChecklistItem { id: string; text: string; done: boolean }

interface Card {
  id: string;                 // uid(): base36 time + random suffix
  title: string;
  desc: string;               // markdown-free plain text in Round 1
  labels: LabelId[];          // subset of the 6-colour palette
  due: string;                // ISO date "YYYY-MM-DD" or ""
  checklist: ChecklistItem[];
}

interface List {
  id: string;
  title: string;
  cards: Card[];              // ORDER IS THE ARRAY ORDER (see §5)
}

interface Board {
  id: string;
  name: string;
  lists: List[];              // order is the array order
}

interface AppState {
  activeBoardId: string;
  boards: Board[];
}
```

### Relations

- `Board 1—* List 1—* Card 1—* ChecklistItem` — strict containment, no cross-references.
- A card's position is **implicit**: its index inside its parent list's `cards` array. A list's position is its index inside `lists`. There is no separate `position` field in Round 1 — this is the simplest correct model for a single-user app and the source of the ordering problem discussed in §5.
- Labels are a fixed enum (`green | yellow | orange | red | purple | blue`), stored as ids on the card; the palette definition lives in one `LABELS` constant.

---

## 4. State model + persistence

- **Single source of truth:** one `state` object in memory.
- **Mutation protocol:** every mutation goes `mutate → saveState() → render()`. `saveState()` serialises the whole state to `localStorage` under `boardly.v1`. No partial writes, no cache invalidation — the stored JSON *is* the state.
- **Load protocol:** on boot, `loadState()` parses the stored JSON; any parse failure, missing `boards` array, empty board list, or dangling `activeBoardId` falls back to `seedData()` (the "Website Redesign" demo board). Corrupt storage can therefore never brick the app — worst case is a fresh demo board.
- **Derived state (never persisted):** `searchQuery`, the open modal card reference, drag state, menu state. Persisting only domain data keeps the stored JSON small and portable — it is exactly what Export downloads and Import reads.
- **Import safety:** imported boards get fresh ids for boards, lists and cards so they can never collide with existing ones; invalid files are rejected with a toast and the current state is untouched.

---

## 5. Hardest workflow: drag-and-drop ordering with persistence

**Why it is hard.** Ordering looks trivial until three things collide: (1) the drop target is *between* items, not *on* one; (2) the source and target list may be the same, so removing the card shifts the indices you just computed; (3) the persisted order must match exactly what the user saw, or the next reload silently scrambles the board.

**How Boardly solves it (Round 1, single-user):**

1. **Insertion-point computation.** On `dragover`, `afterElement(container, pointer, horizontal)` scans the non-dragging siblings and returns the first element whose midpoint is past the pointer. The dragged element is moved in the live DOM immediately (visual feedback), so what the user sees *is* the pending order.
2. **Commit on drop.** `drop` reads the dragged element's final DOM index among `.card` elements and calls `moveCardTo(fromList, cardId, toList, domIndex)`.
3. **Same-list correction.** `moveCardTo` splices the card out first, then — if source and target are the same list and the removal index was before the insertion index — decrements the target index by one, because the removal shifted everything after it left by one. Without this, dragging a card *down* within its own list lands one slot too low — the classic off-by-one.
4. **Atomic persist.** The array splice is the single mutation; `saveState()` writes the whole state immediately. There is no intermediate "pending order" — the DOM, the in-memory array and localStorage agree after every drop.
5. **List drags** use the same pattern horizontally, with the list element itself as the draggable and the same midpoint rule.

**What changes for multi-user / finale (conflict-free ordering):** array-index ordering breaks the moment two clients reorder concurrently — both write "index 2" and one move is lost. The finale design therefore replaces implicit indices with **fractional (lexicographic) rank keys** (e.g. base-36 strings between neighbours, à la Figma/Jira): a move writes a single rank between its new neighbours, so two concurrent moves produce two distinct ranks and merge without conflict; rebalancing runs only when the key space between two neighbours is exhausted. Combined with per-entity `updatedAt` + last-writer-wins on fields, that gives a CRDT-lite ordering model with no server coordination.

**Edge cases and how to test them:**

| Edge case | Expected behaviour | Test |
|---|---|---|
| Drop card on an empty list | Appends as the only card | Drag the last card out of a list, then drag one in |
| Drop card at the very top / bottom of a list | Lands first / last | Drag to the top edge and bottom edge of a long list |
| Drag a card down within its own list | Lands exactly where the pointer was (off-by-one check) | Move card from position 1 to position 4 in a 5-card list |
| Drag a list to the far left / right | Becomes first / last list | Drag the last list to the left edge |
| Drop outside any list | No change, no crash | Drop a card on the header/footer |
| Reload mid-drag | Board matches the last completed drop | Drop, then reload immediately |
| Corrupt localStorage | Demo board reseeds, app loads | Set `boardly.v1` to garbage, reload |
| Import malformed JSON / wrong shape | Toast error, state untouched | Import a `.txt` file and a JSON array of strings |
| Import valid boards | Added alongside existing, fresh ids, no overwrite | Export, import the same file, check board count +2 |
| Checklist 0/0 vs 3/3 | Progress bar hidden at 0 items, full at all done | Toggle the last item on the demo "Done" card |
| Due date yesterday vs in 6 days | Red overdue badge vs plain badge | Set due dates on the demo "Rewrite hero headline" card |
| 390px viewport | Lists scroll horizontally, header wraps, no overlap | Resize to 390×844, check every control reachable |
| `Esc` with modal open vs menu open vs search focused | Closes topmost layer only | Open modal, press Esc twice |

---

## 6. Preferred tech stack (finale build)

**React + Vite + TypeScript.** Rationale, weighed against the alternatives:

- **React** — the component tree in §2 maps 1:1 onto React components; Trello itself is a React app, so the decomposition stays faithful. State updates (`setState` on the single state object) replace the manual `render()` calls, and the modal/list/card split becomes genuinely reusable.
- **Vite** — instant dev server and a static `dist/` output that deploys to GitHub Pages exactly like the Round 1 file; no server, no framework lock-in.
- **TypeScript** — the data model in §3 becomes compile-time checked; the `moveCardTo` index arithmetic and the import validator are exactly the places a type error saves a runtime bug.
- **Not chosen:** Next.js (needs a server for its value; overkill for a static board), Vue/Svelte (both fine, but React matches the target app's own architecture and the team's familiarity), a backend/DB (Round 1 and the finale are single-user by design; persistence stays localStorage + JSON export until collaboration is actually required).
- **DnD library (finale):** `@dnd-kit` — accessible, pointer-based, and it handles the insertion-point math natively, replacing the hand-rolled `afterElement` logic; the hand-rolled HTML5 DnD in Round 1 is kept deliberately dependency-free for the hackathon's zero-cost, zero-build constraint.

---

## 7. Solo squad roles

One person, five hats — sequenced, not simultaneous:

1. **Product / researcher** — decompose Trello's UI from live use; write the interaction inventory (§1); decide the Round 1 cut line (no collaboration features).
2. **Designer** — colour system (Trello-blue board, grey lists, white cards), spacing scale, responsive breakpoints (1440 → 768 → 520 → 390px).
3. **Engineer** — data model, DnD engine, persistence, modal, search, import/export.
4. **QA** — feature checklist + edge-case table (§5); `node --check` on the extracted script; manual pass at 1440px and 390px; results in `build-qa.md`.
5. **DevRel / submitter** — README, this blueprint, repo push, GitHub Pages deploy, Unstop submission and verification.

---

## 8. Responsiveness approach (1440px → 390px)

- **Layout primitive:** the board is a horizontal flex strip (`#lists`) with `overflow-x: auto`; lists are fixed-width columns (272px). This is Trello's own approach and it scales down naturally — on a phone you scroll sideways through lists instead of squeezing them.
- **1440px desktop:** full header on one line (logo, board picker, 200px search, Export/Import), footer with shortcut hints.
- **≤760px:** search shrinks to 130px, logo subtitle hides, board picker truncates, match count hides.
- **≤520px / 390px phones:** header wraps to two rows with a full-width search; list width drops to 260px; footer shortcut hints hide (shortcuts are keyboard-only anyway); modal goes full-width with 12px gutters.
- **Touch note:** HTML5 drag-and-drop does not fire on touch devices; the modal's "Move to" dropdown is the touch fallback for moving cards, and list reordering on touch uses the menu's Move left/right buttons. A pointer-based DnD library (`@dnd-kit`) closes this gap in the finale.

---

## 9. AI-tool disclosure

Built with **Muse, an AI assistant, plus human review**. Concretely: the author directed the architecture (component tree, data model, DnD ordering design), reviewed every line of the HTML, CSS and JavaScript, and owns the result — no code was accepted without being read and understood. The design, copy, seed data and all decisions are the author's. This disclosure is stated the same way in the README and in the app footer (clean-room + non-affiliation notice).

---

## 10. Reproduction notes (for the finale team)

- Open `index.html` — if the demo board appears, persistence and seeding work.
- Create a board, a list and a card; drag the card to another list; reload — the card must be where you dropped it.
- Run `node --check` on the extracted `<script>` to confirm the JS parses cleanly.
- Full checklist: `../build-qa.md`.

---

## 11. Builder profile & shipped work

**Entrant:** Swarnnim Agnihotri (Sam Rock), solo — team "Sam10" (1 of 3), registered on Unstop 8 Dec 2026.
**GitHub profile:** https://github.com/swarnnim
**This entry's repo:** https://github.com/swarnnim/clone-hackathon-trello-replica
**This entry's live build:** https://swarnnim.github.io/clone-hackathon-trello-replica/

**1–3 live shipped projects (all verified loading 27 Dec 2026):**

1. **Freelancing Samples** — https://swarnnim.github.io/freelancing-samples/ — AI Lead Agent demo, Lead Leak Checker (scores any link /100), Tender Hunter, plus cafe / real-estate / clinic booking demos.
2. **LIFEBridge AI** — https://swarnnim.github.io/lifebridge-ai-nexora/ — interactive disaster-response triage in EN/HI/GU; 94.57/100, rank #24/204 (PromptWars x NEXORA).
3. **UdhaarSaathi** — https://swarnnim.github.io/udhaarsaathi-rackitup/ — working kirana ledger with natural-language entry parsing; Rack It Up Finalist (Top 5).

**How I approach software:** decompose the real product's interface and workflows first (see §1), model the data before writing UI (§3), make state changes atomic and persisted (§4), and test the hardest interaction's edge cases in a table before calling it done (§5).
