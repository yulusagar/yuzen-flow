# Penalty module: spec for the APK

Source: prototype `deck.html` (`penScreen`, `penRows`, `penReq`, `penDone`, `penPhotos`, the `pen*` actions, `cpViewer`) and the Doc space board **Work flows → 5 · Penalty** (`g223`: n224–n230). Audited by running the prototype as Captain and as Service advisor, 22 Dec 2026.

Status: ✅ built and checked on the emulator (22 Dec) · 🔜 later

## Who has it

| Task (pool) | Profile | Rows from | Show cost | Photo needed for |
|---|---|---|---|---|
| Assessment | Captain | that task's checklist faults | off | Minor and Major |
| Assessment & fault marking | Service advisor | that task's checklist faults | off | Minor and Major |

(Builder's default flow.) The switches come from the Workflow builder: cost (on/off); photo (all, minor and major, minor only, major only, none, optional). They live in the data; a YC's own flow can differ. ✅ The builder also carries an `add` switch; Snapshot 2 has no Add penalty, so the app ignores it (P13).

## Screen

| # | Rule | Status |
|---|---|---|
| P1 | Opens from the Penalty tile on Tasks. Header: back · the module's icon · "Mark penalties" · ⋮. The dock stays, with "Tasks/" going back. Tile badge: a red dot until the checklist marks a fault, then the number of rows still to do | ✅ |
| P2 | Customer photos first: a carousel of rounded photo cards (8 sample shots), each with a chip ("Cust. pick #1–4", "Cust. drop #1–4"). Dots below show the position; tapping a dot jumps to that photo | ✅ |
| P3 | Tapping a customer photo opens it full screen on black: pinch to zoom, swipe sideways for the next one, swipe down or ✕ to close | ✅ |
| P4 | One card per fault marked in the task's checklist (same task), in list order: part thumbnail (from the part library), part name, the reasons joined with " · " (or "Missing"). No stand-in rows: with no checklist faults the screen shows "No faults marked in the checklist" and Finish penalties is available | ✅ |
| P5 | Each card has level chips **No · Minor · Major**; the picked one is highlighted. With cost on, each chip shows its amount (₹0, ₹150, ₹450) and the card shows the picked amount | ✅ (amounts built, not seen yet: cost is off) |
| P6 | When the photo rule needs a photo for the picked level, a **Take photo (required)** button appears. "optional" shows **Take photo (optional)** for every level | ✅ |
| P7 | After a photo: "Photo added" with its thumbnail, **Retake** and **Remove**. Tapping the thumbnail views it | ✅ |
| P8 | A card is done when it has a level and, if needed, a photo. Its status circle turns into a green tick (dashed circle while open) | ✅ |
| P9 | With cost on, "Total penalty ₹X" sits above the finish button | ✅ built, not seen yet (cost is off for both tasks) |
| P10 | **Finish penalties**: greyed out at the end of the list until every card is done, then the shared sticky bar above the dock (same as Checklist and Finish task). Finishing returns to Tasks, the Penalty tile shows done, and task progress counts it | ✅ |
| P11 | Task progress while in progress: the Penalty share counts its done cards ÷ cards (at most 95% until finished) | ✅ |
| P12 | Photos are taken with the phone camera. The prototype used stand-in pictures | ✅ (real camera; checked with the emulator camera) |
| P13 | No Add penalty in Snapshot 2: only checklist faults get a penalty row | ✅ |
| P14 | **Reopen:** a finished Penalty reopens when the checklist marks another fault later; the new row has no level yet. The tile shows the open count again and Finish penalties returns once every row is done (same rule as Resolve faults) | ✅ |

## Data the screen reads

- `assets/penalty.json`: levels and costs, photo rules, per-task switches, customer-photo labels (its `samples` list is not used).
- Fault rows come live from the checklist state of the same task (`CkStore`): every item marked faulty, in list order.
- Part thumbnails come from the shared part library (`assets/parts.json`). Customer photos are in `assets/cust/`.
