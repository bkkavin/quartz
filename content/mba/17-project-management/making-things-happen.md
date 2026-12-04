---
title: "Making Things Happen"
author: "Scott Berkun"
category: "Project Management"
book_index: 69
edition: "O'Reilly Edition"
description: "Vague specifications, undisciplined feature creep, and conflict avoidance causing perpetual project delays."
tags:
  - mba
  - mba/project-management
---

*by **Scott Berkun** · O'Reilly Edition · Category: [Project Management](./index.md)*

> [!abstract] Core Bottleneck Solved
> Vague specifications, undisciplined feature creep, and conflict avoidance causing perpetual project delays.

> [!tip] Read When
> Your software, product, or organizational projects consistently miss deadlines and suffer from scope creep.

> [!warning] Skip When
> You are writing private daily journal entries with zero deadlines.

> [!info] 15-Minute Triage Test
> Ask your team: 'What are the top 3 explicit things we are intentionally NOT doing for this release?'

---

## 1. The Philosophy of Project Management
*Foundations*

> [!quote] Core Thesis
> Project management is not clerical status tracking or spreadsheet theater; it is the active leadership discipline of guiding teams through uncertainty by forcing explicit trade-offs among scope, schedule, and resources.

### 🎯 When to Read (Real-World Symptom)
Your team works late nights chasing impossible launch dates while leadership keeps adding 'small' features, and project managers passively record slipped milestones instead of forcing hard priority decisions.

### 🧠 Core Mental Models & Tactical Mechanisms
- **The Iron Triangle Trade-Off Law:** Every project is governed by three coupled constraints—features (scope), schedule (time), and resources/quality. Expanding scope without extending the deadline or adjusting capacity forces hidden degradation somewhere else, almost always surfacing later as brittle quality, technical debt, or team burnout.
- **Active Leadership Over Passive Administration:** In Making Things Happen, Scott Berkun argues that effective project managers are not secretarial note-takers compiling status decks; they act as operational conductors who clarify goals, surface hidden risks, remove organizational blockers, and absorb political noise so makers can execute.
- **Plans as Decision Tools, Not Prophecies:** A project plan cannot eliminate uncertainty, but it makes implicit assumptions visible. Dividing initiatives into clear phases with defined roles and decision owners prevents vague consensus from disguising unresolved conflicts until the week before launch.

### 🏢 Real-World Example / Case Study
By the early 2000s, the open-source Mozilla Application Suite had bogged down under competing feature mandates, bundling a web browser, email client, HTML composer, and chat client into a sprawling codebase that struggled to ship timely improvements. Seeing that trying to build everything for everyone crippled quality and focus, engineers Dave Hyatt and Blake Ross branched a lean, browser-only experiment initially named Phoenix—later renamed Firebird and ultimately Firefox. Instead of matching the legacy suite feature-for-feature, their project philosophy rested on ruthless scope trade-offs: stripping out integrated mail and authoring modules, turning down peripheral feature requests that added complexity, and dedicating engineering cycles strictly to browsing speed, pop-up blocking, and standards reliability. Trading away breadth to preserve core quality and shipping discipline enabled a focused team to release a clean browser that rapidly captured widespread user adoption.

### ⚙️ Actionable Rules of Thumb
- Establish and publish the fixed priority order among scope, schedule, and quality at project kickoff so every stakeholder knows in advance which variable bends when surprises hit.
- Write an explicit 'Out of Scope' list alongside your project goals and require formal trade-off approval—cutting or delaying an existing commitment—before adding any new request.
- Audit weekly project meetings and replace passive status readouts with problem-solving sessions focused exclusively on blockers, unresolved decisions, and cross-team dependencies.

> [!question] Diagnostic Self-Test
> *If a senior executive demanded an urgent new feature tomorrow morning, does your team have an agreed-upon mechanism to cut equal scope or move the ship date—or would everyone silently absorb the extra risk into quality?*

## 2. Schedules Are Serious Business: How to Estimate Realistic Dates
*Schedules*

> [!quote] Core Thesis
> Reliable schedules are built bottom-up from small, verifiable work increments, explicit risk buffers, and honest historical velocity—never from wishful top-down dates imposed before technical realities are understood.

### 🎯 When to Read (Real-World Symptom)
Every sprint or project plan looks cleanly on track for months, only to implode into emergency delays during final integration because estimates ignored review cycles, dependency waits, sick days, and unforeseen technical hurdles.

### 🧠 Core Mental Models & Tactical Mechanisms
- **Granular Work Decomposition:** Human estimation accuracy collapses on large, vague deliverables. Decomposing work into concrete tasks small enough to complete in days rather than weeks forces hidden subtasks—environment setup, edge-case testing, reviews, and handoffs—into the open before any date is promised.
- **Three-Point Ranges and Real Capacity Math:** Asking contributors for a single date reliably yields a best-case fantasy assuming uninterrupted work. Separating raw build hours from real-world capacity—meetings, support duties, holidays, and context switching—while capturing optimistic, probable, and pessimistic bounds produces defensible commitments.
- **Explicit Buffers and Early Reality Checkpoints:** Unforeseen friction always emerges mid-flight, so schedules require dedicated contingency buffers anchored before high-risk integration milestones instead of secret personal padding. Frequent short-horizon checkpoints expose estimation bias early enough to adjust scope rather than panic at launch.

### 🏢 Real-World Example / Case Study
Committed to opening Denver International Airport with a groundbreaking airport-wide automated baggage network in the early 1990s, municipal planners and contractor BAE Automated Systems locked into an aggressive public launch date long before full-scale integration had been proven. Instead of staging the rollout incrementally or insulating interdependent milestones with realistic engineering buffers, decision-makers treated optimistic projections for complex conveyor routing, optical scanning, and control software as firm dates. As construction advanced, software timing bugs and mechanical jams cascaded across interconnected concourses with no operational fallback. Repeated, highly publicized launch postponements followed as teams scrambled to debug a sprawling live system under intense political scrutiny. When the airport finally opened well past its original schedule, United Airlines and other carriers still depended heavily on a hastily added conventional tug-and-cart baggage system—an enduring warning against unbuffered mega-estimates.

### ⚙️ Actionable Rules of Thumb
- Reject any task estimate larger than three working days; require the owner to break oversized items down into smaller, testable deliverables before locking the schedule.
- Calculate real weekly availability honestly by subtracting recurring meetings, maintenance work, and expected time off before mapping work hours onto calendar dates.
- Insert an explicit, shared schedule buffer—typically reserved for integration, bug triage, and external dependencies—and track buffer burn rate at every milestone review.

> [!question] Diagnostic Self-Test
> *Which items on your current project schedule are multi-week black boxes whose estimates were guessed once by optimism rather than broken into verified, buffered milestones?*

## 3. Writing Great Specifications and Vision Documents
*Specs*

> [!quote] Core Thesis
> Great vision documents and specifications align builders around concrete user scenarios and explicit boundaries—eliminating costly engineering ambiguity without burying teams in unreadable bureaucratic binders.

### 🎯 When to Read (Real-World Symptom)
Engineers ship features that clash with product intent, designers re-litigate basic workflows mid-sprint, and nobody opens your twenty-page requirements document because it is bloated, outdated, and impossible to scan.

### 🧠 Core Mental Models & Tactical Mechanisms
- **Vision Separate From Feature Specs:** A vision document anchors why the initiative matters, who the target user is, and what success looks like, while the specification defines concrete behavior and edge cases. Conflating the two leaves contributors debating strategy inside tactical implementation tickets.
- **Concrete User Scenarios Over Abstract Prose:** Vague requirement statements invite every reader to imagine a different product. Walking sequentially through specific user scenarios—backed by lightweight sketches, state transitions, and explicit non-goals—resolves misunderstandings before code is written.
- **Ruthless Brevity and Living Maintenance:** Specifications fail when treated as write-once legal contracts. Short, scannable specs that highlight open questions, assign a single document owner, and evolve alongside early prototype feedback stay alive and trusted throughout execution.

### 🏢 Real-World Example / Case Study
After an initial browser-based app-builder prototype collapsed in 2015 under fragile architecture and sprawling scope, Notion Labs co-founders Ivan Zhao and Simon Last faced near-exhaustion of runway and an incoherent product roadmap. Subletting their San Francisco workspace and relocating temporarily to Kyoto, the pair discarded bloated feature ambitions and rebuilt around an uncompromisingly clear vision and architectural specification. Instead of trying to satisfy every possible software-creation use case simultaneously, they anchored the entire specification on one unified composable primitive: flexible content blocks capable of serving seamlessly as notes, documents, tasks, and lightweight databases inside a single workspace. That disciplined, minimalist specification eliminated competing internal interpretations, allowed a tiny engineering team to rebuild the core platform cleanly, and gave Notion 1.0 a remarkably coherent user experience at launch.

### ⚙️ Actionable Rules of Thumb
- Limit every project vision summary to one or two pages answering four essentials: target user, painful problem, desired outcome, and explicit non-goals.
- Replace abstract feature bullets with end-to-end user scenarios, simple flow diagrams, and explicit edge-case behavior so engineering and QA share identical expectations.
- Maintain a dedicated 'Open Questions' table at the top of every spec with named owners and decision deadlines so unresolved ambiguity never stalls development silently.

> [!question] Diagnostic Self-Test
> *Could a newly onboarded engineer and tester read your current specification in fifteen minutes and describe the exact same user behavior and edge cases—or would each fill in crucial gaps with different assumptions?*

## 4. Making Good Decisions Under Pressure
*Decisions*

> [!quote] Core Thesis
> High-velocity execution depends on naming explicit decision owners, scaling analytical effort to reversibility, and making timely, good-enough calls rather than stalling in paralyzed consensus-seeking.

### 🎯 When to Read (Real-World Symptom)
Crucial product and technical choices bounce endlessly across Slack threads and weekly meetings with no resolution—or an overwhelmed manager snaps under deadline pressure and forces an unexamined, brittle decision.

### 🧠 Core Mental Models & Tactical Mechanisms
- **Reversibility-Based Decision Triage:** Treating every minor UI tweak or internal workflow change like an irreversible architectural bet suffocates project velocity. Separating easily reversible calls from high-stakes, hard-to-undo commitments lets teams resolve routine forks rapidly while reserving deep analysis for genuine inflection points.
- **Single Decision Owner Over False Consensus:** Demanding unanimous agreement across engineering, design, and business stakeholders creates slow, watered-down compromises where nobody feels accountable. Assigning one named decider—who explicitly solicits dissenting input before locking the call—preserves both team buy-in and forward momentum.
- **Timeboxed Criteria and Option Framing:** Pressure narrows tunnel vision and tempts leaders to debate the first reactive proposal on the table. Forcing contributors to put at least two or three concrete alternatives against three clear decision criteria on a fixed clock surfaces hidden risks quickly without inviting analysis paralysis.

### 🏢 Real-World Example / Case Study
Explosive global adoption during the spring of 2020 propelled Zoom Video Communications from a workplace conferencing vendor into essential infrastructure for schools, hospitals, and families almost overnight, immediately exposing severe security gaps, meeting-hijacking vulnerabilities, and encryption weaknesses. As enterprise buyers paused rollouts and regulators opened inquiries, product, legal, and engineering leaders faced conflicting pressures between shipping promised customer features and remediating structural risks. Rather than letting parallel committees slowly negotiate compromises across dozens of product lines, CEO Eric Yuan executed a decisive ninety-day feature freeze across the entire engineering organization. Halting all non-security feature work redirected engineering capacity onto authentication hardening, cryptographic upgrades, and vulnerability triage, paired with regular public progress updates. That rapid, unambiguous prioritization decision under intense scrutiny prevented split focus, restored customer confidence, and created a secure baseline for future releases.

### ⚙️ Actionable Rules of Thumb
- Assign a single named decider and a hard decision deadline to every blocked issue before ending a meeting; never leave an open fork owned by 'the team.'
- Classify pending choices as reversible or irreversible, and force reversible calls to be decided within twenty-four hours using available evidence.
- Require proponents of contentious decisions to write a half-page brief listing three viable options, key assumptions, and the top downside risk before debating live.

> [!question] Diagnostic Self-Test
> *Which unresolved choices on your project have lingered past one week simply because nobody has explicitly named who holds final decision authority and when the clock expires?*

## 5. Communication and the Art of Diplomacy
*People*

> [!quote] Core Thesis
> Complex projects break far more often from unspoken cross-team friction and miscommunicated assumptions than from technical difficulty, making active diplomacy and clean communication channels core operational infrastructure.

### 🎯 When to Read (Real-World Symptom)
Specialist teams nod politely during status syncs while building incompatible components in silos, nursing unspoken resentment over priorities, and allowing minor territorial misunderstandings to harden into integration-blocking standoffs.

### 🧠 Core Mental Models & Tactical Mechanisms
- **Surfacing Underlying Constraints Beneath Friction:** When cross-functional partners dig in over deadlines, interfaces, or tooling, rigid positions usually mask unstated pressures around risk, bandwidth, or accountability. Diplomatic leaders probe neutrally for each side's real constraint before proposing workable compromises.
- **Matching Medium to Message Stakes:** Complex disagreements and emotional friction explode when handled over terse chat or broad email chains. Effective project managers reserve asynchronous writing for confirmed decisions and specification updates, while moving contentious trade-offs immediately into direct, high-bandwidth conversations.
- **Early Private Resolution Over Public Ambush:** Polite avoidance lets incompatible assumptions compound quietly until integration day. Addressing emerging mismatches privately, calmly, and early—framing issues around shared user outcomes rather than personal blame—preserves trust across interdependent teams.

### 🏢 Real-World Example / Case Study
Spanning decentralized engineering centers across Europe, Airbus split design and manufacturing of the A380 double-deck airliner in the mid-2000s, assigning major fuselage outfitting to teams in Hamburg, Germany, while final assembly sat in Toulouse, France. Separated by geography, organizational silos, and competing local priorities, engineering groups operated on mismatched versions of their CATIA three-dimensional design software without unified diplomatic oversight or synchronized change-control protocols. Rather than confronting cross-site interface mismatches openly as designs evolved, teams worked around friction locally inside their own reporting lines. When giant fuselage sections reached the Toulouse final assembly line, electrical wiring harnesses proved slightly too short to mate across structural boundaries. Fixing the integration breakdown forced costly delivery delays, executive restructuring, and a permanent cross-site governance reset around shared digital mockups and joint communication rhythms.

### ⚙️ Actionable Rules of Thumb
- Whenever an email or chat thread crosses three tense replies without convergence, close the thread immediately and resolve the underlying constraint in a live conversation.
- Follow every cross-team decision meeting with a brief written recap naming exact owners, agreed interface boundaries, and open dependencies so silent assumptions cannot drift between syncs.
- Meet privately with skeptical or dissenting stakeholders before major milestone reviews to surface hidden objections early and co-design workable adjustments without triggering public defensiveness.

> [!question] Diagnostic Self-Test
> - *Where across your project's team boundaries are polite surface updates hiding incompatible tools, silent workarounds, or unresolved interpersonal friction that will only explode at final integration?*
> - *Do your distributed contributors share one verifiable source of truth for interface changes, or are critical updates trapped in local side channels?*

## 6. What to Do When Things Go Wrong (Mid-Flight Crises)
*Crises*

> [!quote] Core Thesis
> When a project derails mid-flight, recovery demands halting denial immediately, conducting an unvarnished reality audit, ruthlessly slashing nonessential scope, and rebuilding momentum around a credible reset plan.

### 🎯 When to Read (Real-World Symptom)
Your flagship initiative has slipped past three milestones while team morale sinks, status decks stay artificially 'yellow' to avoid executive backlash, and exhausted builders keep stacking new code onto unstable, broken architecture.

### 🧠 Core Mental Models & Tactical Mechanisms
- **Halting Denial With an Unfiltered Reality Audit:** Mid-flight crises compound whenever teams disguise structural failure behind polite status colors or vague optimism. Calling an immediate pause to inventory true defect counts, blocked dependencies, and missing capabilities replaces rumor and panic with shared operational truth.
- **Brutal Scope Triage Over Heroic Overtime:** Demanding sixty-hour weeks to preserve an impossible feature wishlist guarantees burnout and cascading regressions. Separating mission-critical core deliverables from expendable enhancements—and visibly cutting or deferring everything secondary—reclaims the bandwidth required to stabilize quality.
- **Reset Cadence and Focused Stabilization:** Simply adding headcount onto a fractured project slows delivery further through coordination drag. Concentrating senior troubleshooters on root architectural bottlenecks, enforcing short recovery checkpoints, and communicating transparent reset dates rebuilds both team confidence and stakeholder trust.

### 🏢 Real-World Example / Case Study
Catastrophic server bottlenecks, cumbersome navigation, and unpolished game systems marred Square Enix's original 2010 launch of Final Fantasy XIV, triggering harsh player backlash and threatening one of the company's most prized franchises. Rather than hiding behind incremental patch promises while clinging to flawed foundations, Square Enix brought in producer and director Naoki Yoshida in late 2010 to execute a mid-flight crisis reset. Yoshida opened with a frank assessment acknowledging severe structural defects, replaced opaque corporate messaging with candid public developer letters, and enforced ruthless project triage. Instead of stretching teams across conflicting fixes, he partitioned effort cleanly: stabilizing the existing service just enough to sustain player trust while driving a disciplined, newly scoped rebuild—A Realm Reborn—around clean engine architecture and streamlined milestones. That decisive scope-and-foundation reset transformed a failing flagship into an enduring commercial success.

### ⚙️ Actionable Rules of Thumb
- Call a mandatory project triage freeze the moment a critical milestone slips twice, requiring every workstream lead to present raw defect, dependency, and readiness truth without spin.
- Cut at least thirty percent of remaining non-core features or defer them to a post-launch release so engineers can stabilize the essential core path.
- Replace broad monthly status meetings with twice-weekly crisis checkpoints focused strictly on blocker removal, critical-path burn-down, and verified integration health.

> [!question] Diagnostic Self-Test
> - *If you stripped away executive wishful thinking today, which features on your troubled project are actively jeopardizing the survival of the core launch?*
> - *Are your current status reports surfacing raw failure data early—or rewarding contributors for hiding bad news until rescue becomes exponentially harder?*

## 7. Endgame: Shipping the Project Across the Line
*Shipping*

> [!quote] Core Thesis
> Shipping across the finish line requires switching from creative expansion to strict endgame triage, progressive change freezes, explicit release criteria, and structured post-mortem learning.

### 🎯 When to Read (Real-World Symptom)
Your product remains stuck at 'ninety-five percent complete' for weeks while engineers slip in unapproved tweaks, minor cosmetic defects derail critical bug fixes, and nobody can agree on what quality bar actually triggers launch.

### 🧠 Core Mental Models & Tactical Mechanisms
- **Ship-Stopper Bug Triage Discipline:** Late-stage schedules collapse when minor polish requests compete directly with severe defects. Running crisp daily triage meetings that strictly separate true ship-stoppers—crashes, security holes, data corruption, broken primary flows—from deferrable edge issues lets teams drive critical risk to zero.
- **Progressive Freeze and Regression Control:** Every last-minute feature tweak or speculative refactor reopens tested code and injects unpredictable regressions. Tightening approval gates as launch nears—requiring explicit sign-off for every change—ensures the defect curve bends decisively downward instead of churning endlessly.
- **Explicit Release Exit Criteria and Post-Mortem Closure:** Perfectionism thrives whenever 'done' remains subjective. Establishing verifiable launch gates upfront prevents endless pre-launch drift, while holding a candid, blameless post-mortem shortly after shipping captures operational lessons before teams scatter.

### 🏢 Real-World Example / Case Study
Preparing to move Figma from years of quiet browser engineering into public beta and general availability in the mid-2010s, co-founders Dylan Field and Evan Wallace confronted intense pressure to match sprawling desktop design suites feature for feature before opening the doors. Trying to polish every requested plugin hook, export variant, and niche illustration tool prior to launch risked destabilizing the fragile core promise: fast WebGL canvas rendering paired with seamless real-time multiplayer editing inside a web browser. Rather than letting endless feature parity delay release indefinitely, Figma's team maintained tight endgame discipline, triaging engineering attention relentlessly onto multiplayer synchronization reliability, rendering speed, and file durability while deferring secondary enhancements to post-launch updates. That clear exit standard enabled a small team to ship a remarkably dependable core release and accelerate real-world customer feedback.

### ⚙️ Actionable Rules of Thumb
- Establish a written Release Exit Checklist two weeks before ship date specifying exact bug-severity thresholds, performance benchmarks, and rollback readiness required for launch.
- Hold a fifteen-minute daily endgame triage to classify every new bug strictly as 'must-fix-to-ship' or 'post-launch backlog,' rejecting unauthorized late scope additions.
- Schedule a mandatory sixty-minute post-mortem within one week of shipping to document what estimation, spec, and triage habits to keep or change next cycle.

> [!question] Diagnostic Self-Test
> - *Could every member of your project team point to the same objective exit criteria that separate a shippable release from an eternal work-in-progress?*
> - *During your final two weeks before launch, who holds authority to block a well-meaning 'quick improvement' that risks breaking verified core workflows?*

---

## 🔗 See Also

- [[results-without-authority|Results Without Authority]] — Cross-functional management
- [[the-goal|The Goal: A Process of Ongoing Improvement]] — Project throughput
