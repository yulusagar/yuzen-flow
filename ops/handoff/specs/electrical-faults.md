# Electrical faults module: spec for the APK

Source: prototype `deck.html` (`el2Screen`, `el2Debug`, `elRow`, `elHistory`, `elCheckParts`, `elAuto`, the `el*` actions, data `ELEC`, `EL_DS`, `EL_DESC`, `EL_HIST`, `EL_AP`) and the Doc space board **Work flows → 3 · Electrical faults + debug flow** (`g98`). Audited 22 Dec 2026 by running the prototype as Mechanic.

**Scope:** one module, two modes picked per stage by the `resolve` switch (see **Modes** below and **Settings**). Electrical only marks faults on parts; removing / replacing parts and requesting spares happen in Resolve faults.

Status: ✅ built and checked on the emulator · 🔜 later · ⚠ temporary stand-in

## Modes (the `resolve` switch: "User must resolve every fault")
| # | Rule | Status |
|---|---|---|
| V1 | **View mode** (`resolve` off: fault marking stages, e.g. Assessment & fault marking, Fault marking, Fault reporting, Super). Before the check the screen shows only the Run electrical check button and the **History** row (no empty-state text). Running the check lists the live faults one by one and clears nothing | ✅ (one-by-one fill checked in the prototype) |
| V2 | View mode: **running the check completes the module** (tile tick, 100% share; 0% before). There is no Finish button. Rows still open the debug flow and Add faults works, so faults can be marked on parts; those marks flow into Mark faults | ✅ |
| V3 | View mode tile: a plain **red dot** (no count) until the check has run; status line "Run the electrical check" until then, "N active faults" after | ✅ |
| V4 | **Resolve mode** (`resolve` on: mechanic Repair stages): the list shows the live faults; the check clears faults once their parts are replaced (C3); **Finish** appears only when no live fault remains (C5). Tile badge = live fault count | ✅ |

## Screens

### Live list
| # | Rule | Status |
|---|---|---|
| L1 | Opens from the Electrical faults tile. Header: back · the module's icon · "Electrical faults" · **(i)** · ⋮; the dock stays, with "Tasks/" going back. Tile badge: see V3 / V4 | ✅ |
| L2 | One full-width **Run electrical check** button on top (bike-check art; fills and reads "Checking… N0%" while running; shown in view mode, and in resolve mode when `recheck` is on). **History** is a grey row under the fault list ("Last 7 days", chevron), always shown, opening the History page. **Add faults** is a floating button at the bottom right, in the shared FAB style (white, light border, shadow; as Sparecard and Resolve faults), while faults are live (view mode: once the check has run) | ✅ |
| L3 | One row per fault the bike raised, ordered by category (TEL · MCS · Motor · BMS): fault name, category as the subline, chevron. No codes shown | ✅ |
| L4 | When parts linked to a fault are marked faulty, the row shows a red Fault chip with that count. Marks are per part, so one mark lights every fault that lists the part | ✅ |
| L5 | A cleared fault stays in the list, struck through, reading "Resolved", not tappable | ✅ |
| L6 | **How to resolve electrical faults?** sits behind the **(i)** button in the module header (beside ⋮): tapping (i) shows the 4 steps in a panel right under the header (button highlighted): 1 Identify faulty parts · 2 Mark faults · 3 Replace part / fix issue · 4 Run electrical check. Tapping again hides it. Not an accordion in the list | ✅ |
| L7 | **Reset list** (prototype: in the ⋮ menu; APK: a link under the list, shown once a fault is resolved): struck-off faults leave, the check runs again, toast "Check run again • N open faults" | ✅ |
| L8 | **Enter debug flow**: an outlined button right below the fault list (above History), whenever faults are listed. It opens the **Debug flow page** (P1) | ✅ |

### Debug flow page (Enter debug flow)
| # | Rule | Status |
|---|---|---|
| P1 | Header: back · "Debug flow" with "Electrical faults" under it. Body: only the heading "Debug flow" and the note "The existing debug flow will be stitched in here." Back (header or system) returns to the list. Prototype: Snapshot 2 (`.el-dbgb`, `etab=dbg`); APK: `ElDebugFlowPage` | ✅ placeholder · 🔜 stitch in the existing debug flow |

### Fault debug steps (tap a live fault)
| # | Rule | Status |
|---|---|---|
| D1 | Header: back · bug icon · "Debug flow" · **i** button. Title = fault name | ✅ (bug icon not drawn yet) |
| D2 | **i** opens a grey panel above: the fault's description ("Issue with drive-line parts. Check and replace the faulty part, in the order below.") and "N times in the last 7 days" | ✅ |
| D3 | Steps in order: part photo, "Step n" (blue), part name, what to check. Nothing resolves here | ✅ |
| D4 | Tapping a step opens the **mark fault sheet** for that part. A marked step gets the red "!" badge on its photo, a light red tint and the faults as a red line ("Burnt") | ✅ |

### Mark fault sheet (from a step or from Add faults)
| # | Rule | Status |
|---|---|---|
| M1 | Part photo and name; "Mark fault"; reasons **Not working · Burnt · Loose connection · Water damage · Damage** (several can be picked). Same one-sheet pattern (constant header + body) as the other mark-fault sheets | ✅ |
| M2 | **No Request spare** on this sheet, for any role: Electrical only marks faults. Spares are requested in Resolve faults (remove / replace) | ✅ |
| M3 | Cancel · **Add fault** (off until a reason is picked). Re-opening shows the part's saved reasons | ✅ |
| M4 | Add fault saves the reasons on the part (no toast): the debug step and the list's Fault chip update, and the fault flows into Mark faults (" • From electrical") and Resolve faults | ✅ |

### Add faults (Debug spares)
| # | Rule | Status |
|---|---|---|
| A1 | Header: back · "Add faults" over "Debug spares" | ✅ |
| A2 | The parts linked to faults still live (plus any already marked), each with photo, name and an outlined blue **Mark fault** button ("Edit fault" once marked, with its reasons) | ✅ |

### History
| # | Rule | Status |
|---|---|---|
| H1 | Header: back · "History" over "Electrical faults". "Last 7 days" band | ✅ |
| H2 | One row per fault with its category and a blue "N times" chip, most frequent first; faults cleared in this task count too | ✅ |
| H3 | Each row expands to its occurrences, newest first: "Yesterday" / "Sun, Dec 20" on the left, the time on the right | ✅ |

### Electrical check and finish
| # | Rule | Status |
|---|---|---|
| C1 | **Run electrical check**: the tile fills left to right and reads "Checking… N0%" for ~2.5 s; it can't be pressed again meanwhile | ✅ |
| C2 | Faults the check clears stay in place, struck through, reading "Resolved" | ✅ |
| C3 | Clearing rule (resolve mode only): parts marked faulty **and then replaced** clear faults. 3 or more replaced parts clear every live fault; fewer clear the same share (rounded), the faults those parts can cause first | ✅ rule · ⚠ stand-in: a part marked faulty here counts as "replaced" (not yet linked to a spare fitted in Resolve faults) |
| C4 | Sample data: after the first fault clears, **Motor open phase fault** comes up | ✅ |
| C5 | Resolve mode: **Finish** (the shared sticky finish bar) shows only when no live fault remains. Finishing returns to Tasks, the tile shows done, and task progress counts it. View mode has no Finish (V2) | ✅ |
| C6 | Task progress while open, resolve mode: the cleared share of the faults raised (at most 95%). View mode: 0% before the check, 100% after (V2) | ✅ |

## Settings (Workflow builder → read through `Workflow.kt`)

| Switch (default) | Effect | Status |
|---|---|---|
| User must resolve every fault (`resolve`, on) | On = resolve mode, off = view mode (see **Modes**). Published flows: off for the fault marking stages, on for mechanic Repair | ✅ |
| Show debug flow (`debug`, on) | Off = tapping a fault opens a sheet whose "Recheck fault" and "Mark as unresolved" are both disabled (a dead end in the prototype) | ✅ (rows stay closed when off) |
| Allow running the check again (`recheck`, on) | Shows the Run electrical check tile | ✅ |
| Run the check in the background (`bg`, on) · System resolves verified faults (`auto`, on) · `verify` · `note` | Fixed in V3 (KON_FIXED) | n/a |

There is no request-spare switch in Electrical. The published config still carries a leftover `reqspare` key on some Repair stages; the app ignores it (the mark sheet never shows Request spare).

## Data
- `assets/electrical.json`: all 18 faults (name, part, code, category, description, debug steps, critical), the faults raised at the start and the one that appears later, 7-day history (hours ago + note), the Add-faults parts with the faults each can cause, the reasons.
- Part photos from the shared part library (`assets/parts.json`). Motor connector has none yet (shows its initial).
