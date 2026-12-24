# Resolve faults + Sparecard: requirements for the APK

**Status: built in the APK.** Status per element in the last column: ✅ built · 🔜 not yet. Written 22 Dec 2026 from the mobile prototype (`ops-app/deck.html`: the `faultres` and `partex` modules, `scScreen`, `finScSheet`, the `sc*` / `fr*` actions) and the Doc space board **Work flows → 4 · Resolve faults** (groups 4, 4.1–4.5 and their UI flows `u40`–`u45`). The two modules are one piece of work: they share the same parts, the same rows and the same finish.

---

## 1. What they are and how they connect

| | Resolve faults | Sparecard |
|---|---|---|
| What it is | A task tile: every fault marked on the bike, to be fixed in place or replaced with a spare | What the mechanic is holding: parts taken off the bike and spares received from inventory |
| Where it shows | A tile on Tasks (opens the module, header "Resolve faults") | The **Spares** tab in the dock (header "Sparecard"). It is not a tile |
| Who has it today | Mechanic · Repair (`faultres` card) | Mechanic · Repair (`partex` card) |
| How it ends | **Finish** once every row is resolved (blue or amber) | Completes on its own when every task above is done and the sparecard is empty: every old part returned, every good part fitted or returned. No finish button |

The connection, in one line: **removing a part in Resolve faults puts it in the Sparecard; a spare arrives in the Sparecard; fitting it from either place resolves the fault; anything left goes back to inventory from the Sparecard.**

```mermaid
flowchart LR
  F[Fault on a part<br/>checklist · electrical · Mark faults] --> R{Resolve faults:<br/>what does it need?}
  R -- fixable in place --> FX[4.1 Fixed / False issue<br/>row turns blue]
  R -- needs a new part --> RM[4.2 Remove the part<br/>scan tag or serial]
  RM --> SC[(Sparecard)]
  RM --> SL[Empty slot row “?”]
  SL -- no spare yet --> RQ[4.3 Request a spare]
  RQ --> IA[[Inventory associate<br/>issues the part]]
  IA --> SC
  SC -- spare received --> FT[4.4 Fit the spare<br/>row turns amber “Good part”]
  SC -- old part / unused spare --> RT[4.5 Return to inventory]
  RT --> IA
  FX --> DONE{Every row blue or amber?}
  FT --> DONE
  DONE -- yes --> FIN[Finish Resolve faults]
```

## 2. Inputs (built before this module)

| From | What it hands over |
|---|---|
| Checklist (built) | Every part marked faulty, with its reasons; **Missing** parts flagged missing (checklist spec T2) |
| Electrical faults (built) | Faults marked on parts (battery, MCU, IoT unit, motor…), names mapped to the catalogue. Electrical never requests spares |
| Mark faults (built) | Faults marked part by part, plus the bike's existing faults; the merged list (`mfRows`) is this module's input |
| Part library (built) | Each part's photo by part name (`assets/parts.json`) |
| Workflow (built) | The `faultres` and `partex` cards and their switches (section 7) |

## 3. Resolve faults: the list

| # | Rule | Status |
|---|---|---|
| R1 | Opens from its tile on Tasks. Header: back · the module's icon · "Resolve faults" · ⋮; the dock stays with "Tasks/". Tile badge = open faults (a red dot when none is open yet); status line "N open faults" / "No open faults" | ✅ |
| R2 | One row per fault on a part: part photo, name, the fault reasons. With **Show marked by** on, the list splits into "Marked by others" then "Marked by you" (a fault the person adds joins the second group) | ✅ |
| R3 | **Row colour = state:** red = open fault · blue = fixed or false issue ("Fixed: …" / "False issues: …" with a blue tick) · "?" = empty slot (part removed; the slot shows the spare: requested, received or out of stock) · amber = good part fitted ("Good part") | ✅ |
| R4 | Tap a row: **Resolve sheet**. Swipe a red row right: straight to **Remove the part** (the row slides off to the right) | ✅ |
| R5 | ⋮ menu: Learn · **Auto request removed parts** (checkbox; default from the setting) · Pause · End task | ✅ Auto request · Pause · End task; Learn 🔜 |
| R6 | **+ Add faults** FAB (bottom right, shared FAB style), **always shown**, even after Finish; it opens the Mark faults add screen (parts rail + catalogue, mark sheet, quantity sheet for multi-quantity parts). A fault added after Finish reopens the module (R9) | ✅ |
| R7 | **Finish** is always visible in the sticky bar. With **Require all faults resolved** on (published flows: on) it is greyed and reads "Finish · N open" while any row is red, and enabled once every row is blue or amber. Faults that can't be resolved (e.g. spare out of stock) don't unlock it: the mechanic uses **End task** (9a.1) | ✅ |
| R8 | No "Replaced" and no "Unresolved" action: a part counts as replaced when a received spare is fitted; a fault that can't be resolved in this task goes through End task (9a.1) | ✅ |
| R9 | **Reopen:** any new open fault after Finish (checklist, Electrical, Add faults) reopens Resolve faults; the tile shows the open count again | ✅ |

## 4. The sub-flows

### 4.1 Fix it on the bike
| # | Rule | Status |
|---|---|---|
| A1 | Resolve sheet: three tiles **Remove part** (primary, → 4.2) · **Fixed** · **False issue** (only when *Allow marking a false issue* is on); **Edit fault** as a row below; ⓘ part info in the header. Choosing Fixed or False issue greys the other two; the selected tile shows a small ✕ top-right to clear it (tapping the tile again also clears). No Undo snackbar | ✅ (ⓘ shows placeholder age/km) |
| A2 | Fixed / False issue → the row turns blue ("Fixed: …" / "False issues: …") and counts as resolved | ✅ |
| A3 | **Fixed is off for a Missing fault**: a missing part has to be fitted (4.3, 4.4) | ✅ |
| A4 | **Edit fault**, for every fault: change the reasons or mark it Missing (Cancel · Update fault). **Delete fault** (marked by mistake) only for faults marked by you (this task's checklist, Electrical or Add faults); faults marked by others: edit only | ✅ |

### 4.2 Remove the part
| # | Rule | Status |
|---|---|---|
| B1 | Two ways in: Resolve sheet → Remove part, or swipe the red row right | ✅ |
| B2 | The scan depends on the part. **Most parts:** add a new tag and scan it (mandatory). **Serialised parts** (hub motor, controller (MCU), IoT unit): 1. scan or type the serial code, 2. scan the tag. **Tag optional** (brake levers, multi-quantity parts): "Scan tag (optional)" or **Continue untagged**. **Tags off** (Sparecard setting): removed at once, no scan | ✅ |
| B3 | Every scan sheet has the **Request spare** tick (4.3) and **Cancel**, which steps back: tag → serial → Resolve sheet | ✅ |
| B4 | Once removed: the part moves to the Sparecard and its **return starts at once**; the spare is requested if the tick was on; the row becomes an **empty slot "?"** showing the spare state: requested / received / out of stock | ✅ |

### 4.3 Request a spare
Every request lands with the **inventory associate (IA)**, who issues the part to the Sparecard.

| # | Ways in | | Status |
|---|---|---|---|
| C1 | While removing (4.2) | "Request spare" tick on the scan sheet: on when in stock; default from ⋮ *Auto request removed parts* | ✅ |
| C2 | Empty slot row, swipe left | pulls in a **Request spare** button | ✅ |
| C3 | Empty slot row, tap | **Gap sheet** → Request spare | ✅ |
| C4 | Not from Electrical faults | Electrical only marks faults; its mark-fault sheet has no Request spare, for any role. Spares are requested only through C1–C3 and C5 | ✅ |
| C5 | Spares tab → **Request spare** page | Left rail (`PartRail`, as in Add faults): Marked · N, Recommended, Consumables, then Front · Middle · Rear · Electronics · Saddle; parts on the right; search on top. Tap **Request**: sent at once if the part already has a fault marked; otherwise **Mark and request** (pick the faults on the part, with a stepper for multi-quantity; Cancel · Mark and request) | ✅ |

| # | Rule | Status |
|---|---|---|
| C6 | **Out of stock:** no Request button, the tick is off, sheets say "Out of stock" | ✅ |
| C7 | After sending: the row reads "Spare requested"; the gap sheet's "Collect spare from IA" stays off until the IA issues it | ✅ |
| C8 | The IA issues **new** or **refurbished** (refurbished arrives tagged). Issued = received: no collect scan. The good part lands in the Sparecard and the slot reads "Spare received" | ✅ simulated |
| C9 | Without an IA in the flow (no Resolve faults or Sparecard in the workflow), requests auto-issue after 4 s | ✅ |

### 4.4 Fit the spare
| # | Rule | Status |
|---|---|---|
| D1 | A received spare goes on the bike from the **Resolve faults list** (slot row "Spare received": tap → gap sheet → **Add spare**, or swipe left to fit at once) or from the **Sparecard** (row "Good part": tap → part sheet → **Add spare**, or swipe left) | ✅ |
| D2 | The slot must be empty. Fitted: the slot turns **amber "Good part"**, the fault is resolved, and the Sparecard row is gone | ✅ |
| D3 | Part sheet also offers **Return** (→ 4.5) and **Received a different part?** | ✅ |
| D4 | A faulty part can't be installed: sheet "A faulty part can't be installed on bike. Give it to inventory." · OK | ✅ |

### 4.5 Return parts (through the Sparecard)
| # | Rule | Status |
|---|---|---|
| E1 | **Old part, tagged at removal:** "Return initiated" at once, with the tag badge. It stays in the Sparecard until the IA accepts it | ✅ |
| E2 | **Untagged at removal:** the row reads "Scan tag to return" ("Return part" when tags are off) → scan as in 4.2 | ✅ |
| E3 | **Unused good part:** tap → **Return** → **Mark fault** (pick reasons first) or **No fault**, plus a **Request spare** tick (ask for another) → **Continue**: the return starts | ✅ |
| E4 | **Received a different part?** on the part sheet: Yes → blocking sheet "Take this mismatched part to the IA" (9a.2); No → back | ✅ |
| E5 | The IA accepts: **Scan** (tagged) or **Accept** (untagged). The row reads "Returned at hh:mm" and leaves the Sparecard | ✅ simulated |
| E6 | A row can be **re-tagged** while its return is pending | ✅ |

## 5. The Sparecard (Spares tab)

| # | Rule | Status |
|---|---|---|
| S1 | Lists what the mechanic holds, using the same row style as the bike list: removed old parts (with return state) and good parts received (with "Good part") | ✅ |
| S2 | Empty state: "Your sparecard is empty" with the **+ Request spare** button (already built as a placeholder in the APK) | ✅ |
| S3 | Swipe a part right to return it; swipe a good part left to fit it (4.4) | ✅ |
| S4 | **Inventory** at the top keeps the returns and their status | ✅ |
| S5 | **Request parts** opens the parts that still need one | ✅ "Marked" tab |
| S6 | It sits below the job card tasks: parts collect here while the tasks above are worked | 🔜 (V3 layout: the APK keeps it as the Spares tab) |
| S7 | **Completes on its own** once every task above is done and the sparecard is empty (every old part returned, every good part fitted or returned) | ✅ |

## 6. Finishing: Resolve faults, the Sparecard and the whole task

| # | Rule | Status |
|---|---|---|
| X1 | Resolve faults' **Finish** (shared sticky bar) is enabled once every row is blue or amber (R7) | ✅ |
| X2 | The task's **Finish task** (Tasks page) needs every tile done. Resolve faults counts toward progress like every tile | ✅ |
| X3 | **Finish task with parts still in the Sparecard** (Tasks-page spec T7) holds on a full-screen sheet: "N items pending in your sparecard · Hand them over to Inventory", listing the items. Its only button is **Unblock app** (press and hold 5 seconds), which only dismisses the sheet; it does not close the task | ✅ |
| X4 | The task closes by itself once the sparecard is empty (returns accepted by the IA) | ✅ |

## 7. Settings (Workflow builder; the APK reads them through `Workflow.kt`)

**Resolve faults (`faultres`)**, with the default in brackets:

| Switch | What it does |
|---|---|
| Allow marking a false issue (`falsei`, on) | Adds False issue to the Resolve sheet |
| Allow leaving a fault unresolved (`unres`) | No effect: there is no Unresolved action (9a.1). Still present in the published config; to be removed from the builder |
| Require all faults resolved to finish (`reqres`, on) | Finish stays greyed until every fault is resolved |
| Let user add faults (`addf`, off) | Read by the app but not used: + Add faults is always shown (R6) |
| Let user edit marked faults (`delex`, off) | Read by the app but not used: every fault can be edited, Delete only for faults marked by you (A4) |
| Show marked by (`byg`, off) | Splits the list: marked by others, then by you (on in the default flow's Repair stage) |
| Auto request removed parts (`autoreq`, on) | Default for the ⋮ checkbox: removing a part also requests its spare |
| (`replace`, on) | Present in the defaults; V3 has no separate Replaced action |

**Sparecard (`partex`)**

| Switch | What it does |
|---|---|
| Scan the yellow tag or part serial no. before returning (`tag`, on) | Off = "Tags off": parts are removed and returned without a scan |
| Let the person mark a part missing (`missing`, off) | Allows Missing on parts. Off in every published flow; not read by the app (Missing is always offered) |

## 8. Data the APK will need

- **Part catalogue:** for each part: name, area (Front · Middle · Rear · Electronics · Saddle · Consumables), quantity on the bike, serialised or not, tag rule (mandatory / optional / off), in stock or not, recommended for this bike. The part library has photos; the rest comes from the prototype's `PX_*` / `PART_QTY` / `PX_SERIAL` data, generated the same way as the checklist data.
- **Faults on the bike:** the Mark faults merge (`mfRows`: checklist + Electrical + existing + added).
- **Part state per task**, shared by both modules: removed? tag/serial, return state (initiated / scan to return / accepted at hh:mm), spare state (requested / out of stock / received / fitted), good parts held.
- **Inventory side:** in the prototype an IA panel in the deck issues and accepts parts. The APK needs either that panel or the 4-second auto-issue for testing, until a real inventory backend exists.

## 9a. Decisions (product owner)
1. **Unresolved:** no Unresolved action and no switch. A mechanic who can't resolve a fault uses **End task**; the End task summary shows the open (unresolved) faults, and the bike goes back for another mechanic. Drop *Allow leaving a fault unresolved* from the builder.
2. **Received a different part? → Yes:** a blocking sheet: "Take this mismatched part to the IA" (get it exchanged). The mechanic is held on that sheet until the IA unblocks them; as an escape, **press and hold Cancel for ~2–3 s** to dismiss it.
3. **IA on the phone:** simulate for now, with **long, visible waits** so the in-between states can be seen: request → "Waiting for IA" ~20 s → "Issued by IA"; return → "Waiting for IA" ~15 s → "Accepted"; mismatch block clears after ~30 s (or hold Cancel). Waits live in one place so they're easy to tune. **Deferred:** a better way to drive IA states on demand (e.g. a demo control or a real IA role), because some states can't be reproduced by timers alone.
4. **Scanning:** **serial codes** (serialised parts: Hub motor, Controller (MCU), IoT unit) use the **real camera**, with **typing allowed** as a fallback. **Return tags** (attached to a part when it is removed) are **scan only**: no typed entry. Keep a "tap to simulate a scan" shortcut for demos, as on the start sheet.
5. **Inputs:** Resolve faults reads the Mark faults merge (checklist + Electrical + existing + added); all three sources are built.

## 9b. Build notes (22 Dec)
Files: `listing/PartState.kt` (part state, catalogue, simulated IA), `listing/ResolveFaults.kt` (list, sheets, scan sheet, RnmHome hooks), `listing/Sparecard.kt` (Spares tab, Request spare, Inventory), `listing/RfUi.kt` (swipe row, thumbs, scan box, hold button), `assets/spares.json` (out of stock, tag-optional, refurbished, recommended, consumables).
- **IA waits** live in `IaWaits` (PartState.kt): issue 20 s, accept 15 s, mismatch 30 s, hold Cancel 2.5 s, Unblock app 5 s, no-IA auto-issue 4 s. One app-wide ticker (`IaSim`) runs them, so they progress on any tab. 🔜 a way to drive IA states on demand.
- **Scanning:** the camera preview is real (CameraX, as on the start sheet) but nothing decodes barcodes yet (no ML Kit in the app): tapping the frame simulates a scan. Serial codes also take typing; tags don't (9a.4).
- **Rows:** the list is `mfRows` (checklist + electrical + Mark faults) with Resolve faults' state on top, keyed by part name. A fault row also shows its spare state ("Waiting for IA · 0:12" / "Spare received") when a spare was requested before removal (C5).
- **Show marked by:** "Marked by others" = earlier bike faults (`existing`); checklist/electrical/added in this task = "Marked by you". An empty group is hidden.
- **Finish:** see R7.
- **Edit fault / Delete fault** (A4) change the fault here only (and Mark faults' own entry when the fault was added there); a checklist fault's checklist mark isn't changed.
- **Amber row** (good part fitted, prototype `frNewBikeSheet`; 22 Dec product owner): Remove part (tile, or swipe right on the row) → **"Is this part good?"** F2: **Mark fault** → F3 fault chips → F4 tag scan (scan only, one per unit) → the return to the IA starts at once (Inventory: Waiting for IA → Accepted) and the slot is empty again; **No issue** → the part goes back to the sparecard as a good part, slot empty. Ticked units of a multi-quantity part: the same for each. ✅
- **D1 swipe-left fit (22 Dec product owner):** the empty-slot row stays in place; the incoming spare's row (photo, name, good badge) slides in from the right edge over it; past 30% it snaps in and the row becomes the fitted (amber) one, short of that it slides back out (`SwipeAct.incoming`). Same on bundle unit rows. ✅
- **Mismatch (E4):** Yes → blocking sheet held ~30 s or press-and-hold Cancel; the good part stays in the sparecard (the IA swaps it).
- **Finish task hold (X3/X4):** Finish task with items in the sparecard opens the hold; it closes the task by itself once the sparecard is empty; Unblock app (hold 5 s) only dismisses it.
- **Missing part row** ("?" without removal) opens the resolve sheet: primary Request spare → Collect spare from IA → Add spare once issued; False issue beside it; no Fixed (A3). A removed part's slot opens the gap sheet.
- **Swipes** (modelled on the Checklist cards: tinted panel behind, 30% or a flick): Resolve faults red row → right = Remove part (row slides off and stays out under the scan sheet); empty slot → left = reveal Request spare (tap it), or fit at once when a spare is in hand. Sparecard → right = Return (old: tag scan; good: Mark fault / No fault), left = Add spare (good part, slot empty) or the "faulty part can't be installed" dialog (old part). A disabled swipe gives a little and springs back grey.
- **Electrical:** `Electrical.kt` still calls `rfRequestFromElectrical`, but the mark sheet always passes "no request" (C4), so the hook is never reached.
- Not built (🔜): Learn in ⋮, the Sparecard dock-tab count badge (the Sparecard header shows a count chip). Multi-unit state: see "Multi-quantity parts" below.

## Deferred
- **Real barcode/serial decoding (ML Kit):** not included for now (product owner decision). The camera preview is live but scans are simulated by tapping the frame; serial codes can be typed. Size note: bundled model ≈ +2.4 MB per CPU architecture; unbundled (via Play services) ≈ +200 KB with a first-use model download.


## Multi-quantity parts (prototype `mqBundle`, `mqT`, `mqSelO`, `mqRmSheet`, `mqU`, `pxTagOpt`, `mq*` actions)
Each unit of a multi-quantity part is its own fault record (mark-faults.md A8): its own state, request, spare, removal and return. Rows, requests, goods and returns are keyed per unit.

**Resolve faults**
| # | Element | Status |
|---|---|---|
| M1 | **Bundle:** a multi-quantity part always shows as a bundle, even with one unit left. Head (no photo): count chip + name, "n/N marked • k selected"; each unit row (and each unit in the quantity sheet) carries its own photo | ✅ |
| M2 | Unit rows: checkbox, `#u` chip (same number as the Add-faults accordion), state badge, the unit's faults / spare line, chevron. A removed unit's row is grey (empty slot) | ✅ |
| M3 | Tap a unit → the resolve sheet for it; with other units of the part ticked, the head adds "N units selected • #1, #2" and the actions apply to the ticked units: **Remove N parts** (M5), **Fixed / False issue** (flips only the ticked units in the same state as the tapped one; Fixed skips missing units), **Request spare** (each ticked unit). Edit fault = the tapped unit only | ✅ |
| M4 | Tap the bundle head → ticks every unit still on the bike and unresolved, opens the sheet of the first (as M3) | ✅ |
| M5 | **Remove N parts sheet** (`MqRmSheet`): head photo, name, "N units selected"; Request spare • N tick (In-Stock / Out of stock; default = Auto request); per unit: `#u` chip (+ S/N if serialised) and an optional **Scan tag** accordion (tags on only; tagged → tag + Re-tag). Bar: Cancel · **Remove N parts**. Each unit moves to the sparecard; a tagged unit starts its return at once | ✅ |
| M6 | **Swipes:** a unit row swipes like a single row. Right = Remove part for that unit plus any ticked units of the part (2+ → M5). Left (empty slot) = Add spare / Request spare for that unit only. The bundle head doesn't swipe | ✅ |
| M7 | Multi-quantity parts are tag-optional (`pxTagOpt`): the single removal sheet offers "Continue untagged" | ✅ (already in `RfCat.tagRule`) |

**Sparecard**
| # | Element | Status |
|---|---|---|
| M8 | Bundles per part and kind: **Faulty parts removed** and **Good parts received** sit apart. Same head (no photo: count chip + name, label • k selected) and unit rows (photo, checkbox, `#u`, status) | ✅ |
| M9 | Tap a unit with others ticked (or tap the head = tick all still to act on) → **multi sheet**. Faulty units: per unit `#u` + tag state ("Tagged …" or "Removed without a tag"; a unit removed untagged has its return scan disabled); bar Cancel · **Return N parts** (returns start untagged / with their removal tag). Good units: bar **Return N** · **Add N spares** (Add enabled only when every unit's slot is empty); returned as "No fault" | ✅ |
| M10 | One unit ticked or none → the single-part sheets as before. A faulty unit removed untagged returns without a scan | ✅ |
| M11 | Swipes on unit rows: right = Return (that unit plus ticked units of the same bundle → M9 when 2+); left = Add spare (good) / "can't be installed" (faulty), that unit only | ✅ |
| M12 | Request spare page: a multi-quantity part with no unit marked opens the quantity sheet (Mark and request); every new unit is marked and requested | ✅ built, not tapped |

Decision (APK): units removed untagged don't start their return at removal (the APK's single-part rule); they wait in the sparecard for "Return N parts". The prototype starts every unit's return at removal (`mqrmgo`). Change if the product owner prefers the prototype.

## Sheets (23 Dec, product owner)
One bottom sheet per flow. Tapping a button inside a sheet never opens a second sheet on top; the same sheet changes.
- **Constant header:** drag handle, the subject's photo + state badge, name, subline (faults / S/N / spare line) and (i). It stays put between steps; it may update its text or badge, never swap out.
- **Step area:** below the header, only this part changes. Short fade + slight horizontal slide (forward in from the right, back in from the left), ~260 ms, and the sheet's height animates to the new step. A step carries a small title (e.g. "Edit fault", "Remove part"); no back arrow.
- **Stepping back:** the step's own button steps back inside the sheet: "Cancel" on short two-step flows (Edit fault, Mark faults edit, Return to inventory), "Back" on later steps of longer flows (Remove part → serial → tag, Remove N parts, "Is this part good?" → Mark fault → Scan). On the first step it reads "Cancel" and closes the sheet. System Back, swipe-down and a scrim tap also step back one step first and close only from the first step.
- **Finishing** a flow slides the sheet down once, then the result applies (toast, row change).
- **Swipes** open the flow straight at the right step (swipe right → Remove part scan / "Is this part good?" / Sparecard return); that step is then the first step (Cancel closes).
- **Flows:** Resolve faults: part sheet → Edit fault / Remove part (scan) / Remove N parts · empty slot (Request / Add spare) · fitted part: view → Is this part good? → Mark fault → Scan tag. Sparecard: old part → return scan / re-tag · good part → Return to inventory · Remove N / Return N · Mark and request. Mark faults: view → Edit fault; quantity sheet. Electrical and Checklist mark-fault sheets use the same header + body pattern.
- **Left as they were:** the blocking holds (mismatch "Take this part to the IA", Finish task hold) are full-screen dialogs; the task ⋮ menu, End task, Switch profile and the bike start sheet are one-step sheets outside these flows; the faulty-part "can't install" note stays a dialog.
- Code: `listing/FlowSheet.kt` (`FlowSheet`, `rememberFlowSheet`, `StepBar`).
