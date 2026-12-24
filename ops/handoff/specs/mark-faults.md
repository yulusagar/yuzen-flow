# Mark faults module: spec for the APK

Source: prototype `deck.html` (`module==='faults'`: `fmS`, `fmSync`, `ckFaults`, `fmShown`, `fmStart`, `fmScreen`, `fmSheet`, `fmPartSheet`, `fmAdd`, `fmAddList`, `fmAddSheet`, `mq2Sheet`, `fmWho`, `pxMetrics`, the `fm*` / `af*` / `mq2*` actions, data `FM_EXIST`, `FM_REASONS`, `PX_CAT`, `PART_QTY`, `PX_SERIAL`), `MOD.faults` knobs, `elAfSet`/`elAfGet`. Audited 22 Dec 2026 by running the prototype as Service advisor (Assessment & fault marking), Snapshot 2.
Next modules (Resolve faults, Sparecard) are in `resolve-faults-and-sparecard.md`; this spec only feeds them.

Status: ✅ built · 🔜 later · ⚠ product owner's rule differs from the prototype (the APK follows the rule)

## 1. What it is
A task tile where the person **reviews every fault on the bike and adds any that are missing**. Faults belong to the bike number, so the list is shared with every role and becomes the input of Resolve faults. **Nothing is resolved or requested here.**

## 2. Entry and done rule
| # | Rule | Status |
|---|---|---|
| E1 | Opens from the **Mark faults** tile on Tasks (`tl_mark_faults`). Dock stays, "Tasks/" goes back | ✅ |
| E2 | The person must open it at least once: the only way to complete it is **Finish** inside it | ✅ |
| E3 | Finish is **always enabled** (an empty list is a valid outcome). Finish → back to Tasks, tile done, task progress counts it | ✅ |
| E4 | Tile badge: the number of faults in the list; a plain **red dot** while the list is empty; the green tick once finished | ✅ |
| E5 | Task progress share: 0 until Finish, then 1 (no partial share: the screen has no progress bar) | ✅ |
| E6 | `workFor` status line: "N faults marked" (prototype `jobSummary`), "Done" once finished | ✅ |
| E7 | Adding or changing a fault after Finish does **not** reopen the tile (prototype: no reopen; Electrical → Resolve faults does reopen, see 4) | ✅ |

## 3. Data sources (all per task, live; the list is a merge, one row per part)
| Source | APK hook | Row shows | Prototype |
|---|---|---|---|
| Checklist of this task | `CkStore.of(task, CkData.get(ctx).listsFor(pool))` → for each list `byList[id].marks[i]=='f'`, name `list.items[i].name`, reasons `why[i]` (or `["Missing"]`). Same read as `penRows` in `Penalty.kt` | reasons + " • From checklist" | `ckFaults()` + `fmSync()`: added with `ck:1`; reasons from the checklist are unioned in; a part un-marked in the checklist leaves the list |
| Electrical faults of this task | `ElStore.of(ctx, task).marks` (part → reasons; non-empty only), filled by the debug flow and Electrical → Add faults; names mapped to the catalogue (§8.2) | reasons + " • From electrical" | ⚠ prototype: `elAfSet` writes only to the *Resolve faults* card. PO rule (built in the APK): show them here |
| Existing bike faults (knob `existing`) | `faults.json` `existing`: sample data has one open fault, **Controller (MCU) · Not working**, so the mechanic flow always has a serialised part to remove (two scans: serial, then tag). Otherwise a new bike starts with no faults | reasons | `fmS()` seeds `FM_EXIST` (`ex:1`) |
| Added in this task | new `MfStore.of(task)`: part → reasons (+ qty/unit for multi-quantity parts), `added=true` | reasons | `{n, r, added:1}` |

- Merge key = part name. A part in more than one source shows once; reasons are the union; source tag = first of checklist › electrical › added › existing.
- ⚠ The prototype flags checklist faults as `ex`, so turning `existing` off hides them too. **Build:** `existing` hides only the bike's earlier faults; checklist and electrical faults always show.
- Electrical part names map to the catalogue through `faults.json` `elecNames` (Battery → Battery pack, MCU → Controller (MCU), Motor → Hub motor, Display unit → Display); names without an entry (e.g. `Harness`, `30A fuse`) show as-is.
- Who marked: added / checklist / electrical = "You · Marked in this task / checklist · Just now"; existing = placeholder person, role, "N days ago, h:mm" (`fmWho`, `WHO`).
- Output for Resolve faults: the merged list, each with source, reasons, qty/unit, marked by.

## 4. Screens

### List (`fmScreen`)
| # | Element | Status |
|---|---|---|
| L1 | Header: back · the Mark faults icon · "Mark faults" · ⋮ (Pause task · End task only) | ✅ |
| L2 | One row per fault: 72dp part photo (part library; initial letter when none) with the red **"!"** badge at its bottom-right (the grey "?" badge for **Missing**), part name (+ " x2" for multi-quantity with its qty), subline = reasons joined " • " or "Missing", plus the source tag (L3). Hairline between rows. No chevron, no swipe | ✅ |
| L3 | Source tag in the subline: " • From checklist" and " • From electrical" | ✅ |
| L4 | Order: existing, then checklist, then electrical, then added (prototype order: seed, sync, push) | ✅ |
| L5 | Tap a row → **Fault sheet** (S1 if editable, S4 if not); a multi-quantity part opens the quantity sheet (A8) | ✅ |
| L6 | **+ Add faults** FAB, bottom-right, shared FAB style (white, light border, shadow; same as Electrical / Resolve faults). Only when `addf` is on | ✅ |
| L7 | **Finish**: the shared `StickyFinish("Finish")`, always enabled (E3) | ✅ |
| L8 | Empty list: grey "No faults marked yet." with the FAB and Finish | ✅ |

### Fault sheet from the list (one sheet everywhere, §8.4: the same sheet as A5/A6)
| # | Element | Status |
|---|---|---|
| S1 | **Editable** (fault added in this task, or an earlier-task fault with `delex` on): bottom sheet (shared one-sheet pattern), grab handle. Head: badged photo, name, the reasons joined " • " as the subline (+ source tag). Rows **Edit fault** (pencil) and **Delete fault** (red bin) | ✅ |
| S2 | Part info **(i)** in the head: "N mo on the bike" · "N km ridden since fitted" and Marked by · Role · When | 🔜 (not in the APK sheet yet) |
| S3 | **Edit fault** → chips become toggles: Damage · Worn out · Cuts · Loose · Not working · **Missing** (Missing clears the others and vice versa). Cancel (outlined) → back to the view step; **Update fault** is enabled only once the set differs from saved and at least one chip is on. Removing a fault is done with **Delete fault** (A7), not by clearing every chip | ✅ |
| S4 | **Not editable**: the same sheet, view only: badged photo, name, reasons subline, and one line saying where to change it: "Change it in the checklist." / "Change it in Electrical faults." / "Marked earlier on this bike." No actions | ✅ |
| S5 | Close: tap outside or swipe down (system Back steps back from Edit first). No Done button | ✅ |

### Add faults (`fmAdd`): full screen, dock reads "Tasks//"
| # | Element | Status |
|---|---|---|
| A1 | Header: back ‹ · "Add faults" · 🔍 (only when the catalogue has more than 10 parts, `SRCH_ON`). 🔍 opens a "Search parts" field under the header; typing searches every area and un-highlights the rail; closing clears it | ✅ |
| A2 | Left rail (`PartRail`, shared with Request spare): **Front · Middle · Rear · Electronics · Saddle**, each a clay bike picture with that area in colour (`res/drawable-nodpi/rq_*.jpg`, from the prototype's `RQ_IC`), label under it; selected = blue outline, bold label. Starts on Front | ✅ |
| A3 | Right list: every catalogue part in the area (sample `PX_CAT`, ~180), plus any faulted part not in the catalogue. Row = photo/initial, name (" x2" for multi-quantity). A marked part: red "!" badge, reasons subline (multi-quantity: union of reasons " · n of N"), light-red gradient on the row. Serialised parts add "S/N …" | ✅ |
| A4 | No results: "No parts match / Try a different name."; empty area: "Nothing here" | ✅ |
| A5 | Tap an **unmarked** part → **Mark sheet**: head photo + name; "Pick faults"; chips Damage · Worn out · Cuts · Loose · Not working · Missing (Missing exclusive); bar: Cancel (dashed outline) · **Mark fault** (disabled until a chip). Mark fault saves, closes, row shows the badge | ✅ |
| A6 | Tap a **marked** part → view sheet: badged photo, name, reasons subline; rows **Edit fault** (pencil) and **Delete fault** (red bin). Edit fault → chips + Cancel · **Update fault** (disabled until changed); Cancel returns to view | ✅ |
| A7 | Delete fault → removes it everywhere, toast "Fault deleted" with **Undo** (about 6 s). Same gate as S1 (added in this task, or `delex` for earlier faults). ⚠ the prototype shows Delete for every marked part | ✅ |
| A8 | **Multi-quantity parts** (`PART_QTY` / `faults.json` `qty`): tapping one opens the **quantity sheet** (`MqSheet`, section "Multi-quantity parts" below) instead of the single-part sheet; the checklist never has a stepper | ✅ |
| A9 | Back ‹ (or the dock) returns to the list, which shows the new rows. No Done button | ✅ |

## 5. Knobs (Workflow builder → `Workflow.pool(pool)?.card("faults")?.knobs`)
| Knob (builder default) | Effect | Published config |
|---|---|---|
| `addf` Let user add faults (on) | Shows the + Add faults FAB (L6). Off = review only | on everywhere |
| `existing` Show existing faults (on) | Lists faults already on the bike from earlier tasks. Off hides only those (see 3) | on everywhere |
| `delex` Let user edit existing faults (off) | On = faults from earlier tasks also open the editable sheet (S1) and can be deleted; off = only faults added in this task are editable; the rest open view-only (S4). Faults from this task's checklist / electrical are always edited at their source (§8.1, §8.3) | on in the default flow's Assessment & fault marking; off elsewhere |

## 6. Excluded from this module (present in the prototype's shared fault code; must not appear)
| Affordance | Where it lives in the prototype | Build |
|---|---|---|
| Resolve actions **Repaired · Replaced · False issue · Unresolved**, Old/Good part scan, **Resolve** button | `fmSheet` `t:'res'` branch when `isRes(c)` (`fmact`, `fmscan`, `fmresolve`) | excluded |
| Resolve sheet: **Fixed · False issue · Remove part · Remove & initiate return · Scan tag to return** | `frResSheet`, `rsfix`/`rsfalse`/`rsrm`/`rsscan` | excluded |
| **Request spare** tick / **Request spare** / **Collect spare from IA** / **Out of stock** / **Add spare** / **Refit fixed part** | `frReqBtn`, `frGapSheet`, `rsspare`, `gapreq`, `gapadd` | excluded |
| New-part sheet: **Remove part · Return · No fault** | `frNewBikeSheet` (`nb*`) | excluded |
| Row swipes (right = remove part, left = request / fit spare) | `.fr[data-sw]` swipe handler (Resolve rows only) | excluded |
| ⋮ **Learn** and **Auto request removed parts** | `ovSheet` when `isRes` | excluded |
| Electrical mark sheet's **Request spare** tick (`reqspare`) | `elApSheet` | excluded (Electrical doesn't offer it either) |
| "Resolved n/N" tile count, resolved progress bar, `reqres` Finish gate, "Repaired • …" prefix on rows | `fmStart`, `fmScreen` when `res` | excluded |
| Sparecard header button / Spares tab | `scHdBtn` when the task has a `partex` card | not part of this module |

## 7. Code map
- Asset `assets/faults.json`: areas → part names (`PX_CAT`), `qty` (multi-quantity), serialised list, reasons (`FM_REASONS` + Missing), the sample existing fault, `elecNames`. Photos from `parts.json`.
- `MarkFaults.kt`: `MfStore.of(task)`, `mfRows(ctx, task)` (the merge in 3), `mfFraction`, `MarkFaultsBody`, `MfSheet`, `MfAdd`, `PartRail`. Wired in `RnmHome.kt`: `moduleBuilt("Mark faults")` = the pool has a `faults` card, `moduleFraction`, the tile badge (E4) and the `workFor` status (E6).
- Reuses the shared FAB look, `StickyFinish`, `FlowSheet` and the part photo lookup.

## 8. Decisions (APK)
1. Checklist / Electrical faults are **read-only** here; the sheet says where to change them.
2. Electrical names map to the catalogue: Battery → Battery pack, MCU → Controller (MCU), Motor → Hub motor, Display unit → Display (`faults.json` `elecNames`). Others keep their name.
3. `delex` covers only faults from earlier tasks.
4. One sheet everywhere (the Add faults one: Edit fault / Delete fault, or read-only).
5. Adding after Finish does not reopen the tile (E7). Still to be confirmed by the product owner; Penalty and Resolve faults do reopen.

## Multi-quantity parts (A8; prototype `mq2Sheet`, `mqNew`, `mqKey`, `mq2*` actions)
Parts fitted more than once (`faults.json` `qty`: Footrest cover 2, Crash guard 2, Footboard screw caps 4, Rear shocker 2, Motor caps 2, Handlebar end cap 2, Footrest metal bracket 2). **Each unit is its own fault record** (key = part name + `u` zero-width marks, `unitKey`/`pbase`/`unitNo` in PartState.kt; the prototype's `pbase` + `u`), so Resolve faults, requests, spares and returns work per unit.

| # | Element | Status |
|---|---|---|
| Q1 | Head: part photo (fault badge once any unit is marked), name, "Max N on bike" + " • n marked" | ✅ |
| Q2 | "Quantity with faults" cart stepper – n +, starts at 0 (or at the units already marked here); + capped at N minus units marked elsewhere (checklist / electrical) | ✅ |
| Q3 | One accordion per unit: checkbox, number badge (1..n, the same `#u` shown in Resolve faults / Sparecard), its faults as the title ("No fault marked" when empty), chevron. Only one open; opening one ticks it; a unit added with + starts ticked and opens if none is open | ✅ |
| Q4 | **Chip rule:** chips Damage · Worn out · Cuts · Loose · Not working · Missing (exclusive). A chip tapped in the open unit flips it on every ticked unit whose state for that chip matched the open unit's starting state; units in a different state are left alone | ✅ |
| Q5 | Bar: Cancel (dashed) · **Mark fault** (1 unit) / **Mark fault on N** / **Update fault** (reopened). Enabled when every unit has a fault; Update only after a change (stepping to 0 + Update clears the part) | ✅ |
| Q6 | Save: each unit saved as its own record; reopening loads the units back in unit order. A changed unit drops its Resolve-faults state (Fixed / False / edited reasons); unchanged units keep theirs | ✅ |
| Q7 | Lists: the Mark faults list and the Add faults list show one row per part ("Rear shocker x2", union of the units' faults · "n of N") | ✅ Add faults (emulator) · Mark faults list built, not tapped (no Mark faults module in the test pool) |

Serialised parts (Hub motor, Controller (MCU), IoT unit) show "S/N XXX-NNNNN" under the part name in Add faults and Request spare (and in sheet heads), one shared serial per part (`partSn`).
