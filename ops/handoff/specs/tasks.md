# Tasks page (the task's home): spec for the APK

Source: prototype `deck.html` (the dashboard render: `.dh-fin`, the `finishjob` action, `jobClose`, `finishTask`) and the Doc space board **Work flows → 1 · Start a task**. Audited 22 Dec 2026.

Status: ✅ built and checked on the emulator · 🔜 later

| # | Rule | Status |
|---|---|---|
| T1 | Dock: Tasks · (Spares, when the workflow has the Sparecard) · Actions / Essentials · Info. The third tab reads **Actions** for the Mechanic (the dock with Spares) and **Essentials** otherwise; Info is there for every profile. One slash per level deep: inside a module the first tab reads "Tasks/" (a module sub-page "Tasks//"), and tapping the selected tab steps back one level | ✅ |
| T2 | Header: ⌄ (minimise = Pause task) · bike number + source tag · ⋮ (Pause task, End task). Under it, on the Tasks tab, a **progress card**: pool name, elapsed-time clock, a progress bar and "N% done" | ✅ |
| T3 | Progress: each task tile is one share; a finished module counts 1, one in progress counts its share done (at most 95%) | ✅ (Checklist, Penalty, Electrical faults, Mark faults, Resolve faults) |
| T4 | Open tasks: tiles with a badge for open items, or a tick when the module is done. Badge counts: Checklist = items still to mark; Penalty = rows still to do; Mark faults = faults in the list; Resolve faults = open faults; Electrical (resolve mode) = live faults. A plain **red dot** (no number) when there is nothing to count yet: Penalty before the checklist marks a fault, Mark faults while its list is empty, Resolve faults with no open fault, Electrical in view mode until the check has run | ✅ |
| T5 | **Finish task** (blue) appears only once every task tile is done, on the Tasks tab, above the dock. The tiles move up to make room | ✅ |
| T5b | Every finish button (Finish task, Finish checklist / Next, Finish penalties) is the same component: greyed at the end of the content while work is pending; once usable it sticks above the dock in a white bar with a hairline (`FinishButton` / `StickyFinish`) | ✅ |
| T6 | Finish closes the task: the bike leaves that pool's waiting list (its count and chips drop) and you return to the listing | ✅ |
| T7 | If parts are still in the Sparecard, Finish task holds on a full-screen sheet "N items pending in your sparecard · Hand them over to Inventory" listing them. The task closes by itself once the Sparecard is empty (returns accepted by the IA). **Unblock app** (press and hold 5 s) only dismisses the sheet. See resolve-faults-and-sparecard.md X3–X4 | ✅ |
| T8 | One task per pool: leaving pauses it, and it stays in its own pool (Resume bar there only) | ✅ |
| T9 | The Home "My Tasks" count for the pool goes down when a bike is finished | 🔜 |
| T10 | The control deck drives the app: Home's pools, each pool's task tiles (and the Spares / Info tabs), and the Checklist and Penalty switches come from the published workflow (`config.json`: the YC's own flow, else the builder's default), downloaded at launch; the copy packed in the APK is the offline fallback (`Workflow.kt`) | ✅ (checked: Remove battery removed in the builder → gone from Captain · Assessment) |
| T11 | The bike start sheet's "Work to be done" lists the same tiles in the same order (one list, `workFor`, also used by the End task summary). Before the task starts: Checklist "N items pending" (e.g. 17), every other module its packed status, else "Not done yet" | ✅ ⚠ product owner wording for the other modules is "To do"; the APK shows "Not done yet" |
