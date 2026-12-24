# Verbatim excerpts

A few exchanges kept word for word (typos included) because they carry the designer's reasoning better than a summary. USER = the designer, ASSISTANT = Claude. "…" marks cuts made in the source notes. Every excerpt here agrees with the current rules in PROJECT-CONTEXT.md.

---

### 1. Sep–Nov (exact date not recorded) — The bike number is the single source of truth
USER: Faults marked on the bikes, state/stage on which the bike is right now, open checklists/finished checklists, person currently doing the task on the bike, all will be updated against a bike no. as the real time only source of truth. When things ar eupdated on the truth, what changed by whom, at what time will be sent as a log, which can be analysed later… I'll also need a reset button, so I don't end up just collecting log here onwards.

### 2. 10 Oct — Why UI comes from one shared library
USER: "Why this is necessary so that botht the section do not drift away. What operations see while defining the flows, is same to that waht a field staff see in their phone. In future we'll be updating things in UI templates/components/standardised pages. And all relevant places will get updated."
USER: "These settings are the options available on this task block, and we'll be fixing the setting/options we want to use, where we'll be using the instance of it. This section is a library this tell what all do we have and then we pick it, maybe change a few setting available on top and then assign it as a task that changes the state of an asset and then that task is also made visible to a user role."

### 3. 19 Oct — "Faulty" is not a lifecycle state
USER: "I feel faulty as a state can also be present when the bike is new, when bike is in repair, while getting dismanteled. How does that qualify as a mutually exclusive state? Can you give that another thought."
ASSISTANT: "You're right. Faulty can be true on a new bike, an in-repair bike, a deployed bike and a bike being dismantled, so it can't be one of several mutually exclusive states. It is a separate layer that sits alongside the lifecycle… A bike is faulty when it has one or more open faults. Nobody sets Faulty."

### 4. 13 Nov — Which part goes back to inventory
USER: "Part A, marked faulty, I have requested a new part and received it. Now I have two same parts with me, one of them need to be returned... Scenario 2, resolution replaced → return the old faulty part. Scenario 3, resolution fixed → I'll need to return the new part I received. Where I have 2 parts I want to show it visually."

### 5. 27 Nov — Teach the swipe gesture through the buttons
USER: "Where a user is clicking a CTA in the bottom sheet and that also can be done by swiping on the list item, I would like user to see that sliding transition of the list item, so that user starts learning the sliding transition. This is valid for all return to invetory, install on bike, remove part, request part use cases."

### 6. 9 Dec — Serials, tags and the three part types
USER: "Here's an input motor, MCU, IoT are serialised parts, so they will have a serial ID always on the part themselves. … all parts that have faults associated to them have tags (these yellow, zip lock tags) on them. … All new parts coming from the inventory will not have tags on them, this is valid for all part types. There are parts which are repaired in-house and they come from in-house refurb, those parts will have tags on them, and as we want to track their part lifecycle, so they come with tags from IA, issues against a bike and when the tag is removed and the part is installed on the bike their lifecycle is mapped with their linking to the bike."
USER: "Serialised parts, on removal both sr. and tag scans are required. Non serialised: tag scan is required. Non serialised, non taggable: these are cheaper parts on which we won't mind people putting a tag a scanning, but this is optional, and tagging these parts is not mandatory."

### 7. 15 Dec — Supporting sections are not tasks
USER: View info and commands are not tasks, they are supporting info or command section, so no complete state needed for them, where as sparecard is also not a task, but a supporting sections but it needs to be settled before user can close their task.

### 8. 22–23 Dec — Modules reopen each other; no "Unresolved" action; one sheet per flow
USER (22 Dec): "Some other modules can make other modules incomplete. Let's say if I have resolved all the marked faults and I mark something as faulty in checklist or from electrical faults, it will again go back to as an open task. Same will happen for penalty as well."
USER (22 Dec): "If a user is unable to resolve a fault, he can end the task. And there he will say, okay, there are some pending unresolved faults. And then some other mechanic can work on it. So there is no separate action needed to mark something as unresolved."
USER (23 Dec): "There's a persistent, constant top section of these bottom sheets. When a user takes action in the action area inside the bottom sheet, just that action area needs to change… the header remains the same… I can call all of it a single bottom sheet rather than it looking like something opening on top of the previous one."
