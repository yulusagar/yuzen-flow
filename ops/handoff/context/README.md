# Context pack: Yulu Ops (Project Zero)

The essence of ~5 months of design-and-build conversations (Jul → 24 Dec 2026) between the designer and Claude,
distilled from ~1.2 GB of raw session transcripts. Privacy-scrubbed for internal sharing: no personal names,
contact details, accounts or personal content. The designer is referred to as "the designer".

Conflict-free: every rule is stated once, as the final decision as of 24 Dec 2026. Superseded decisions are not
included; anything still undecided is listed under Open questions, not stated as a rule.

## Read in this order
1. **PROJECT-CONTEXT.md**: the "why" behind the product: domain model, current rules, UX conventions,
   architecture, process rules, a short build timeline, open questions. Start here.
2. **EXCERPTS.md**: 8 verbatim exchanges where the designer's reasoning is clearer in their own words.

## How this relates to the rest of the handoff
- The code, prototypes and specs are the source of truth for *what* exists; `ops-android/docs/*.md` are the
  current module specs. This pack explains *why*.
- When this pack and a spec disagree, trust the newer one (specs carry dated updates).

## For Claude
Put this folder in the project (e.g. `context/`) and point the project's CLAUDE.md at PROJECT-CONTEXT.md.
Read it before changing product logic. Before re-deciding a rule, check PROJECT-CONTEXT.md (look for
"Decided: … do not revisit") and the dated updates in the module specs; if it is listed under §7 Open
questions, ask the designer rather than choosing.
