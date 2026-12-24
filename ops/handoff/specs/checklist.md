# Checklist module: spec for the APK

Source of truth: the mobile prototype (`ops-app/deck.html`: `ckScreen`, `pmCard`, `ckEnd`, `ckBar`, the `ck*` actions and the swipe handler) and the Doc space board **Work flows → 2 · Checklist** (UI flow `u2*`, blocks `n55`–`n71`). Audited 22 Dec 2026. Build from this list and tick each line after checking it on the emulator.

Status: ✅ built and checked on the emulator (22 Dec) · 🔜 later (needs another module or a decision)

## Who gets which lists (builder's default flow; published `config.json`, packed fallback `assets/checklist.json → tasks`)

| Task (pool) | Lists, in order | Pass button | Skip | Mark remaining as good | Fault details |
|---|---|---|---|---|---|
| Captain · Assessment | Assessment (17) | Good | off | off | on |
| Mechanic · Repair | Periodic (28), Monsoon (2) | Done | off | off | on |
| Service advisor · Assessment & fault marking | Assessment (17) | Good | off | off | on |
| Service advisor · QC | Quality check (5) | Good | off | off | on |

The switches (skip, mark remaining as good, fault details) are per task in the Workflow builder. They live in the data, not in code; a YC's own flow can differ from the default (e.g. several YC flows turn Skip on). ✅

## Entry

| # | Rule | Status |
|---|---|---|
| E1 | The Checklist tile on Tasks opens the module | ✅ |
| E2 | The tile badge counts the items still to mark (across all lists); once every list is done it shows a tick | ✅ |
| E3 | Header: back · the module's icon · "Checklist" · ⋮ menu. The dock stays, with "Tasks/" as the way back | ✅ |
| E4 | A thin progress bar under the header covers every list of the task (checked ÷ total) | ✅ |
| E5 | Two or more lists show as tabs (Periodic · Monsoon). A single list shows its name as a heading | ✅ |
| E6 | Changing tab starts that list at the top | ✅ |

## The current part card

| # | Rule | Status |
|---|---|---|
| C1 | One card for the current part: name, action tags (Check, Clean, Adjust, Tighten, Lubricate, Replace, Solve, Update in their colours), then the photo with the description on a dark fade | ✅ |
| C2 | The description shows 2 lines, then View more / View less | ✅ |
| C3 | Per-action notes are listed under the photo | ✅ |
| C4 | Cut-out photos sit whole on light grey; photos fill the frame; no photo shows the part's initial | ✅ |
| C5 | Buttons: **Mark fault** (light red) and the pass label (green: Good, or Done on Periodic/Monsoon) | ✅ |
| C6 | **Skip** in the card's title row, only when the task's skip switch is on. A skipped part counts as answered and its row says "Skipped" | ✅ (off in the default flow; on in some YC flows) |
| C7 | Swipe right = pass, swipe left = fault. A dashed, tinted panel behind the card fades in with "<part> marked good" or "<part> marked faulty". Past 30% of the width, or a flick, the card flies off; otherwise it springs back | ✅ |
| C8 | Swipe right (or pass) also counts every action of the part as done | ✅ (no per-action ticks in V3) |
| C9 | After an answer the next unanswered part becomes current (wrapping to the top), and the list scrolls it into view | ✅ |
| C10 | A part that is already answered shows its status pill (✓ Good / Done, ! Faulty, ! Missing) when opened again | ✅ |

## Mark fault sheet

| # | Rule | Status |
|---|---|---|
| F1 | Opens from Mark fault or a left swipe, when the task's fault-details switch is on. With it off, the part is marked faulty straight away | ✅ |
| F2 | Header: part photo, name, "On bike" (or "Missing") | ✅ |
| F3 | Reasons: Damage, Worn out, Cuts, Loose, Not working, Missing. Several can be picked; Missing clears the rest, and picking another reason clears Missing | ✅ |
| F4 | Cancel · **Mark faulty**, which stays off until a reason is picked | ✅ |
| F5 | Re-opening a faulty part starts the sheet with its saved reasons | ✅ |
| F6 | Badges on the photo: red "!" when faulty, grey "?" when missing, plus a dashed outline and a faded photo when missing. Shown live in the sheet too | ✅ |

## List below the card

| # | Rule | Status |
|---|---|---|
| L1 | Parts still to check sit below the card: thumbnail, name, mini action icons. Tapping one makes it current | ✅ |
| L2 | Answered parts leave the list and fold into **Checked**: count chip, "N faulty" chip, chevron | ✅ |
| L3 | Inside Checked, faulty parts come first. Rows show a pill (Good/Done/Faulty/Missing) and "Faulty · <reasons>". Tapping one re-opens it to change the answer | ✅ |
| L4 | Re-opening an answered part opens Checked; folding Checked moves on to the next open part | ✅ |
| L5 | When every part of the list is answered: "All N items checked" | ✅ |

## End of a list

| # | Rule | Status |
|---|---|---|
| X1 | The end button is always there, at the bottom of the list. When it's usable it's pinned above the dock | ✅ |
| X2 | Not the last list: **Next: <list name>**, greyed out while parts are pending | ✅ |
| X3 | Last list: **Finish checklist**, greyed out while any list has parts pending | ✅ |
| X4 | With "mark remaining as good" on: "Mark N remaining as good and continue" (or "… and finish"). It is enabled and fills the pending parts with Good | ✅ (built; the switch is off in every published flow) |
| X5 | Finish closes the checklist, goes back to Tasks, and the tile shows done | ✅ |

## Task-level effects

| # | Rule | Status |
|---|---|---|
| T1 | Task progress (Tasks header "% done", the ring, the Resume bar): each tile is one share; the checklist adds checked ÷ total, at most 95% until finished | ✅ |
| T2 | A part marked Missing reaches Mark faults and Resolve faults as a **Missing** fault (grey "?" badge; in Resolve faults it can't be marked Fixed and needs a spare) | ✅ |
| T3 | Faults from the checklist feed Penalty (one row each), Mark faults (" • From checklist") and Resolve faults | ✅ |
| T4 | ⋮ → Text language (English / हिंदी) for checklist descriptions | 🔜 (Hindi text isn't in the data yet) |

## Data the screen reads

- `assets/checklist.json`: tasks → lists and switches; lists → label, tab, pass label, items (name, description, actions + notes); action styles; fault reasons.
- `assets/parts.json` + `assets/parts/`: the photo for each part, by part name (shared with every module).
- Generated from the prototype by `ops-android/tools/gen_ck.js` and `gen_parts.js`. Next step: read them from the server, with these files as the offline copy.
