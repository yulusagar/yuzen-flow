# Info tab: spec for the APK

Source: prototype `deck.html` — `biScreen`, `biBike`, `biVoc`, `biPlayer`, `biWave`, `biRes`, `biSum`, `biPage`, `rnmTimeline`, `rnmDetail`, `rnmWork`, the `bi*` / `rnm*` actions, data `BI`, `BI_AUD`, `RNM_HIST`; the `info` module in `MOD` (knobs provide · readings · stats · last · history · voc · res · sum). Audited 22 Dec 2026 by rendering Snapshot 2 as Captain (`bc`), Service advisor (`si`) and Mechanic (`mc`).

**Union rule (asked 22 Dec):** the APK shows the **union** of what the prototype's Info tab shows across all profiles, and every profile gets the same, full Info. In the prototype the Captain sees Bike · VoC · Last reservation details, every other role sees Bike · RnM history (VoC and Last reservation only on a faults job with those knobs on). The APK shows all four, for everyone, and the Info tab is in the dock for every profile (it does not depend on the workflow's View info card).

Status: ✅ built · 🔜 later · ⚠ stand-in

Data: `assets/info.json` (icons as SVG paths, waveform bars, VoC word timings, reservation values, avatar palette, RnM history incl. work done per repair) and `assets/info/voc_en.m4a`, `voc_hg.m4a` (the prototype's recordings). Regenerate from deck.html with `ops-android/tools/info/build.js`.

## L2 · Info tab
| # | Rule | Status |
|---|---|---|
| I1 | Bike identity: 60dp grey tile with the bike image, bike no. (16 bold), full model ("Dex NV" reads "Dex NV 3.2"); hairline under it | ✅ |
| I2 | **VoC** accordion (voice icon), closed by default; chevron turns when open | ✅ |
| I3 | VoC player: white pill — play/pause (grey circle), time (full length when idle, position while playing), waveform (played bars dark, dot grows while playing/dragging; tap or drag to seek), speed button 1 X → 1.5 X → 2 X | ✅ |
| I4 | Transcript under the player: key words dark, the rest grey; while playing, words light up as said, the current word on a yellow highlight | ✅ |
| I5 | Language toggle **Hing / Eng** (right-aligned under the card); switching stops playback and swaps recording + transcript | ✅ |
| I6 | Closing VoC (or leaving the tab) stops the audio | ✅ |
| I7 | **Last reservation details** accordion (clock icon), closed by default: two tiles *14hrs · Plan end since*, *5d 12h · Rent period*; masked customer name "Customer name (*on-call)"; **Call customer** link → toast "Calling the customer…" | ✅ (⚠ no real call) |
| I8 | **RnM history** row (bordered card): title, grey chip "Last 696kms • 12d" (latest repair), chevron → L3 RnM history | ✅ |
| I9 | Bike readings (battery / voltage / Bluetooth), Distance stats (odometer / pack ended / after repair), Last seen (map) — exist only in the prototype's old `infoContent`, which no profile reaches in Snapshot 2 | 🔜 not shown in the prototype; build if asked |
| I10 | Snapshot 1 "Assessment summary" rows *Current faults* and *MRE fault history* — open blank pages in the prototype, dropped in Snapshot 2 | 🔜 no content to port |

## L3 · RnM history
| # | Rule | Status |
|---|---|---|
| H1 | Own header (back · "RnM history"); the RnM header hides; dock reads **Info/** and tapping it goes back a level; system back too | ✅ |
| H2 | Timeline, newest first: a grey gap line above each repair — "12 days • 696 kms since last repair" (first), then "N days • N kms" — and a rail through 32dp dots reading −1, −2… | ✅ |
| H3 | Each repair: bordered card, date, chips "N part(s) installed" (green) / "N part(s) removed" (red), a zero shows no chip; tap → repair page | ✅ |
| H4 | Shows 3; **Load more** adds 2 until all 18 are shown | ✅ |

## L3 · One repair (from RnM history)
| # | Rule | Status |
|---|---|---|
| R1 | Header: back · date over "RnM history" (prototype breadcrumb "/ RnM history / <date>") | ✅ |
| R2 | Who: avatar (initials on the person's palette colour), name, YC; **i** button (filled when on) | ✅ (⚠ avatar shape pattern simplified to a circle) |
| R3 | **i** opens two blocks: *Before* — days + kms "travelled since last repair" ("—" / "first on record" for the oldest); *Done by* — role | ✅ |
| R4 | Work rows with task art on its tint: *Checklist done* (lists as subline), *Mechanical faults resolved*, *Electrical faults resolved*, count chip green when complete, amber when partial | ✅ |
| R5 | A work row opens in place: item list (tiny part thumb, name, Resolved/Unresolved or Done/Not done) | ✅ |
| R6 | **Removed parts** (count chip) — photo with the fault badge, part, reason; **Installed parts** — photo with the good-part badge, "Good part"; "No parts removed/installed" when empty | ✅ (count chip sits before the title, per the "counts are chips" rule) |

## Navigation
- Info keeps its depth per task while switching tabs (`InfoNav`); a new task starts at L2.
- Dock: one slash per level — RnM history reads **Info/**, a repair **Info//**; tapping the selected Info tab or system back steps back one level.
- RnmHome changes (marked `// Info:`): call site → `InfoBody(task)`; `tabsFor` always adds Info; header hides while `InfoNav.deep`; dock labels; the "back to Tasks" BackHandler yields while Info is deep.
