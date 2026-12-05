---
title: "The Design of Everyday Things"
author: "Donald Norman"
category: "Design"
book_index: 89
edition: "Basic Books Revised and Expanded Edition"
description: "Blaming users for human error when products fail due to poor affordances, misleading signifiers, and absent feedback."
tags:
  - mba
  - mba/design
---

*by **Donald Norman** · Basic Books Revised and Expanded Edition · Category: [Design](./index.md)*

> [!abstract] Core Bottleneck Solved
> Blaming users for human error when products fail due to poor affordances, misleading signifiers, and absent feedback.

> [!tip] Read When
> Users find your software, product, or service confusing and make frequent operational errors.

> [!warning] Skip When
> You are designing an intentionally unsolvable escape room puzzle.

> [!info] 15-Minute Triage Test
> Observe a new user for 5 minutes with zero instruction: where do they pause or click the wrong button? That is a design flaw.

---

## 1. The Psychopathology of Everyday Things: Affordances and Signifiers
*Foundations*

> [!quote] Core Thesis
> When users struggle with a product, the culprit is rarely human stupidity—it is a design that fails to surface clear affordances, perceptible signifiers, natural mappings, and immediate feedback.

### 🎯 When to Read (Real-World Symptom)
Support tickets spike on seemingly simple workflows, new users hesitate or click the wrong control, and teams resort to slapping warning labels, onboarding tooltips, or blame onto customers instead of fixing the interface itself.

### 🧠 Core Mental Models & Tactical Mechanisms
- **Affordances vs. Signifiers:** An affordance is the physical or digital relationship between an object's properties and a person's capabilities—what actions are actually possible. A signifier is the perceptible cue (a handle, a flat plate, a raised button) that communicates where and how to act; without clear signifiers, true affordances remain invisible.
- **Discoverability and Feedback:** Users should be able to determine all possible actions simply by inspecting the product, and receive immediate, unambiguous confirmation when an action registers. Missing or delayed feedback causes repeated clicks, abandoned tasks, and erratic user workarounds.
- **Conceptual Models Through the System Image:** Designers build a mental model of how a system works, while users form their own model solely from what they can see and touch—the system image. Because designers cannot sit beside every user to explain their intent, every mismatch between those two models produces predictable operational failure.

### 🏢 Real-World Example / Case Study
In The Design of Everyday Things, Donald Norman highlights Mercedes-Benz's door-mounted power seat controls as a benchmark for natural mapping and unmistakable signifiers. Most automakers historically buried seat adjustments in clusters of identical, unlabeled rocker switches hidden low beside the seat cushion, forcing drivers to grope blindly and guess which switch moved the backrest versus the base. Mercedes-Benz instead shaped the control cluster directly like a miniature side-profile seat mounted in plain sight on the inner door panel. Pushing the miniature seat cushion forward slides the real seat forward; tilting the miniature backrest tilts the actual backrest. The physical form itself acts as both signifier and conceptual model, eliminating manuals, text labels, and trial-and-error fumbling—standing in sharp contrast to architectural 'Norman doors' whose vertical grab bars falsely signal 'pull' on a push-only door until owners tape paper signs over the glass.

### ⚙️ Actionable Rules of Thumb
- Audit every customer-facing screen or physical station for bolted-on explanatory labels ('Push', 'Click here first', 'Do not close'): treat each required sign or tooltip as proof of a broken signifier.
- Align spatial controls directly with the physical or logical layout of what they govern so users can infer operation without reading documentation.
- Watch five first-time users attempt a core task in total silence; record every pause or wrong tap as a system-image defect rather than user error.

> [!question] Diagnostic Self-Test
> *Where are your customers relying on printed signs, support articles, or memory because your product's visible signifiers contradict its real affordances?*

## 2. The Psychology of Everyday Actions: The Seven Stages of Action
*Action*

> [!quote] Core Thesis
> Every human interaction crosses two psychological chasms—the Gulf of Execution (figuring out how to act) and the Gulf of Evaluation (interpreting what happened)—and good design bridges both across all seven stages of action.

### 🎯 When to Read (Real-World Symptom)
Users abandon multi-step workflows halfway through, click submit buttons repeatedly because nothing visibly changes, or silently blame themselves ('I'm just bad with technology') for opaque software and hardware.

### 🧠 Core Mental Models & Tactical Mechanisms
- **The Seven Stages of Action:** Action begins with forming a goal, then crosses three execution stages—planning, specifying an action sequence, and performing it—followed by three evaluation stages—perceiving the system state, interpreting that perception, and comparing it against the original goal.
- **Bridging the Two Gulfs:** Feedforward mechanisms (signifiers, constraints, mappings, and clear conceptual models) narrow the Gulf of Execution before the user acts. Immediate, meaningful feedback aligned with the user's conceptual model closes the Gulf of Evaluation afterward.
- **Visceral, Behavioral, and Reflective Processing:** Design operates at three emotional and cognitive levels—visceral (instant sensory appeal), behavioral (smooth, expectation-matching control), and reflective (post-action pride or frustration). Failure at the behavioral level breeds learned helplessness, where users internalize design flaws as personal incompetence.

### 🏢 Real-World Example / Case Study
Throughout the 1980s and 1990s, home videocassette recorders became notorious symbols of everyday frustration, with blinking '12:00' clocks and arcane programming codes that left millions unable to record a television show reliably. Both gulfs yawned wide: viewers could neither map cryptic remote buttons to recording rules (Execution) nor verify cleanly from an LED code whether the tape would actually capture the broadcast (Evaluation). Launching the first consumer DVR in 1999, TiVo co-founders Jim Barton and Mike Ramsay rebuilt the entire action cycle around human perception. Instead of a crowded grid of identical rectangular keys, TiVo introduced a sculpted, peanut-shaped remote whose distinct button contours let users locate pause, play, and record by touch alone without breaking gaze from the screen. On screen, a translucent horizontal status bar instantly visualized the live broadcast position, recorded buffer, and playback speed, accompanied by crisp audio chimes and distinct thumbs-up and thumbs-down controls that confirmed every command immediately.

### ⚙️ Actionable Rules of Thumb
- Map every critical customer journey against all seven stages of action, pinpointing separately where users stall before clicking (Gulf of Execution) and where they doubt what occurred afterward (Gulf of Evaluation).
- Provide unmistakable system-state indicators—progress bars, pending-state locks, and explicit confirmation summaries—within fractions of a second of every user input.
- Eliminate error messages that scold or assume user fault; rewrite every failure state to explain what happened and reveal the immediate next action.

> [!question] Diagnostic Self-Test
> *During your product's most frequent workflow, can a user tell within one second both what action to take next and whether their previous action actually succeeded?*

## 3. Knowledge in the Head and Knowledge in the World
*Knowledge*

> [!quote] Core Thesis
> People operate with remarkable precision despite fragile human memory whenever designers place the right cues directly in the environment rather than forcing users to memorize arbitrary rules.

### 🎯 When to Read (Real-World Symptom)
Employees keep sticky notes taped to monitors with login sequences, customers forget infrequent workflows between visits, and complex tools require thick training binders just to prevent routine missteps.

### 🧠 Core Mental Models & Tactical Mechanisms
- **Precise Behavior from Imprecise Knowledge:** Human memory is notoriously vague—most people cannot draw an everyday coin accurately from memory—yet they spend coins accurately because the physical world supplies distinguishing constraints. Reliable performance emerges from combining partial knowledge in the head with visible, tactile knowledge in the world.
- **The Speed vs. Learnability Tradeoff:** Knowledge in the world (visible menus, distinct physical shapes, contextual prompts) requires virtually no prior training and remains immediately discoverable. Knowledge in the head (keyboard shortcuts, domain jargon, memorized procedures) makes experts fast, but collapses under stress, distraction, or infrequent use.
- **Natural Mappings Over Arbitrary Codes:** Controls arranged to mirror the physical layout or natural scale of what they govern—such as left-to-right sliders or burner-aligned stove knobs—offload recall onto perception. Arbitrary part numbers, invisible gesture commands, and look-alike controls exhaust working memory and multiply mistakes.

### 🏢 Real-World Example / Case Study
Cashiers and shoppers across the United States rejected the 1979 Susan B. Anthony dollar coin almost immediately because it forced users to rely on slow mental inspection rather than unmistakable cues in the coin itself. As Donald Norman examines in The Design of Everyday Things, the U.S. Mint struck the coin in the same silver-colored copper-nickel cladding, with the same reeded edge, and at a diameter nearly indistinguishable from a standard quarter. Because everyday commerce depends on fast tactile sorting and peripheral glances—knowledge in the world—cashiers repeatedly handed out dollars as quarters by mistake. Two decades later, when the U.S. Mint introduced the Sacagawea dollar coin, designers embedded stronger sensory distinctions directly into the object: a warm golden alloy and a completely smooth edge, giving hands and eyes immediate physical differentiation without requiring conscious memorization.

### ⚙️ Actionable Rules of Thumb
- Audit every infrequent workflow (quarterly tax filings, password resets, emergency shutoffs) and move all required steps out of memory into visible on-screen or physical prompts.
- Reserve hidden shortcuts and dense command syntax strictly as optional accelerators for power users—never as the sole path for novices.
- Differentiate high-stakes controls or SKUs across multiple sensory channels (color, shape, size, and spatial separation) rather than relying solely on small text labels.

> [!question] Diagnostic Self-Test
> *Which critical steps in your customer or employee workflows currently exist only inside veterans' heads rather than being visibly cued inside the tool itself?*

## 4. Knowing What to Do: Constraints, Discoverability, and Feedback
*Mechanisms*

> [!quote] Core Thesis
> Well-chosen physical, cultural, semantic, and logical constraints guide users straight to the single right action—while forcing functions make catastrophic failures physically or digitally impossible.

### 🎯 When to Read (Real-World Symptom)
Operators repeatedly plug cables into wrong ports, bypass safety steps under deadline pressure, or submit malformed records that silently corrupt downstream systems.

### 🧠 Core Mental Models & Tactical Mechanisms
- **Four Classes of Constraints:** Physical constraints mechanically block invalid actions (a plug that fits only one orientation); cultural constraints enforce learned conventions (red means stop); semantic constraints rely on situational meaning (a windshield belongs in front of the driver); and logical constraints narrow options by deduction (the last remaining part must fit the last remaining slot).
- **Forcing Functions—Interlocks, Lock-Ins, and Lockouts:** When failure carries high cost, gentle cues are insufficient. Interlocks force operations into a strict sequence (a microwave stops before the door opens); lock-ins keep an active process running until safe completion (software prompting before unsaved closure); and lockouts physically bar entry into dangerous states.
- **Standardization as a Last-Resort Constraint:** When natural mappings and physical limits cannot prevent ambiguity, deliberate conventions—applied uniformly across buttons, icons, and terminology—stabilize expectations. Because standards constrain future innovation, however, they should be adopted thoughtfully and guarded fiercely once established.

### 🏢 Real-World Example / Case Study
Conventional cabinet table saws spin heavy steel teeth fast enough to maim an operator faster than human reflexes can react, historically leaving woodshops reliant on removable plastic guards, warning decals, and constant vigilance. Recognizing that safety rules collapse the moment a carpenter gets tired or distracted, physicist Dr. Stephen Gass built SawStop around an unmistakable physical forcing function. SawStop continuously feeds a tiny electrical signal into the spinning blade and monitors for capacitance changes. Dry wood leaves the signal undisturbed, but the moment conductive human skin touches a tooth, an automated cartridge releases a spring-loaded aluminum brake block into the blade while angular momentum drops the assembly below the tabletop within milliseconds. By shifting safety from fallible human attention into an automatic mechanical interlock, SawStop turns a potentially life-altering mistake into a ruined blade and an uninjured operator.

### ⚙️ Actionable Rules of Thumb
- Replace 'Be careful' policy memos and modal warning popups with hard interlocks that prevent destructive actions until prerequisites are satisfied.
- Use asymmetric physical connectors, validation masks, and disabled submit buttons so users can tell at a glance what inputs are valid before trying.
- Audit your product for legacy exceptions to internal UI conventions; standardize labels, color meanings, and primary button placement across every screen.

> [!question] Diagnostic Self-Test
> *Where does your operation still depend on employees or customers 'remembering to be careful' instead of enforcing a mechanical or software forcing function?*

## 5. Human Error: No, Bad Design: Slips and Mistakes
*Error*

> [!quote] Core Thesis
> Almost every failure labeled 'human error' is actually a design failure that ignores how attention slips, memory lapses, and misleading system feedback predictably derail capable people.

### 🎯 When to Read (Real-World Symptom)
Post-incident reviews conclude with 'retrain the operator' or 'remind staff to double-check,' yet the exact same costly mistake recurs months later under time pressure.

### 🧠 Core Mental Models & Tactical Mechanisms
- **Slips vs. Mistakes:** A slip occurs when the user forms the right goal but executes the wrong action—such as hitting an identical adjacent button (description-similarity slip), acting out of autopilot habit (capture slip), losing place after an interruption (memory-lapse slip), or triggering an unexpected state (mode error). A mistake occurs when the user selects the wrong goal or plan altogether due to flawed rules or a deceptive mental model.
- **Root-Cause Diagnosis Over Blame:** Labeling an incident 'operator error' halts investigation at the symptom. Applying iterative why-questioning exposes the real culprits: poor control grouping, hidden system modes, uninformative alarms, and organizational pressure to bypass checks.
- **Resilience via Reversibility and Discoverability:** Because humans inevitably err under distraction or fatigue, interfaces must make mistakes obvious immediately and trivial to reverse through robust Undo paths. Routine 'Are you sure?' confirmation popups fail because users click past them automatically; destructive actions require distinct workflows or reversible staging.

### 🏢 Real-World Example / Case Study
During the March 1979 accident at Pennsylvania's Three Mile Island Nuclear Generating Station, initial public narratives blamed control-room operators for throttling back emergency cooling water. As Donald Norman documents in The Design of Everyday Things, closer human-factors scrutiny revealed a textbook trap engineered by the control room itself. A barrage of poorly prioritized warning lights and sirens overwhelmed crews simultaneously, critical gauges sat hidden behind control panels, and the indicator for a stuck-open relief valve reported only that an electrical signal to close had been sent—not whether the valve had physically seated. Trusting a deceptive indicator rather than true system state, experienced operators formed an inaccurate mental model and committed a knowledge-based mistake dictated by broken feedback, proving that punishing frontline staff leaves the underlying hazard intact.

### ⚙️ Actionable Rules of Thumb
- Ban 'human error' as a final root cause in incident postmortems; require every review to identify at least one UI, physical, or workflow flaw that enabled the failure.
- Separate look-alike destructive controls ('Delete' vs. 'Save', 'Production' vs. 'Staging') spatially, visually, and mechanically to eliminate description-similarity and mode slips.
- Replace mindless confirmation dialogs with instant Undo, soft-delete trash queues, and clear status indicators that report actual system state rather than commands sent.

> [!question] Diagnostic Self-Test
> *When someone on your team or among your customers makes a costly mistake, can they reverse it in one click—and does your postmortem fix the interface rather than lecture the person?*

## 6. Design Thinking: Double Diamond Model
*Method*

> [!quote] Core Thesis
> Great design refuses to solve the first problem stated on the brief—instead using the Double Diamond of divergent discovery and convergent testing to find the real problem before building the right solution.

### 🎯 When to Read (Real-World Symptom)
Product teams sprint for months to ship a requested feature exactly as specified in a requirements doc, only to discover upon launch that users ignore it or invent messy manual workarounds.

### 🧠 Core Mental Models & Tactical Mechanisms
- **Diamond One—Find the Right Problem (Discover & Define):** Rather than accepting a client's or executive's initial symptom at face value, teams first diverge through open field observation to explore hidden context, then converge on a sharply framed definition of the true underlying bottleneck.
- **Diamond Two—Solve the Problem Right (Develop & Deliver):** With the core problem verified, teams diverge again to sketch and prototype multiple competing solution paths, then converge through empirical testing with real users in tight, iterative loops of observation, ideation, prototyping, and evaluation.
- **Activity-Centered and Inclusive Observation:** Surveys and focus groups capture what users claim they want; watching actual activities in real environments exposes silent workarounds. Designing for edge constraints—high stress, poor lighting, or limited dexterity—regularly produces breakthroughs that delight mainstream users.

### 🏢 Real-World Example / Case Study
Preparing a simple dinner in the late 1980s, retired housewares executive Sam Farber watched his wife Betsey struggle painfully to maneuver a thin, stamped-metal vegetable peeler with arthritic hands. Teaming up with industrial design firm Smart Design, Farber resisted the temptation to simply slap foam tape onto an existing blade. Instead, the team ran a full divergent discovery phase—observing professional chefs, everyday cooks, and geriatric patients in wet, hectic kitchens—before redefining the root problem around pinch-grip torque and soapy-hand slippage rather than blade sharpness. Moving into the second diamond, designers carved a wide series of experimental handles inspired by bicycle grips, tested oversized oval profiles and flexible fins with diverse cooks, and converged on the cushioned, non-slip OXO Good Grips line. By solving for extreme physical friction first, OXO transformed mundane kitchen tools into effortless instruments prized across all households.

### ⚙️ Actionable Rules of Thumb
- Forbid solution brainstorming during the first week of a new initiative; require field observation of at least five real users performing the current activity end-to-end.
- Present three distinct, low-fidelity prototypes (sketches, cardboard mockups, or clickable wireframes) to test teams before writing production code or cutting tooling.
- Include edge-case participants—novices, fatigued operators, or users with visual or motor constraints—in every usability test to surface friction average users silently tolerate.

> [!question] Diagnostic Self-Test
> *Did your current project spend time diverging to verify whether you are solving the real underlying user problem—or did you jump straight from a stakeholder request into building?*

## 7. Design in the World of Business: Competitive Realities
*Business*

> [!quote] Core Thesis
> Even brilliant designers ship bloated, confusing products when competitive feature checklists, organizational silos, and rigid shipping deadlines override user clarity.

### 🎯 When to Read (Real-World Symptom)
Your flagship product wins procurement RFPs because its feature grid checks every box, yet churn climbs as new users drown in cluttered menus and engineering spends most of its time patching legacy bloat.

### 🧠 Core Mental Models & Tactical Mechanisms
- **Creeping Featurism (Featuritis):** In crowded markets, sales and marketing teams react to rivals by demanding every competing capability inside next quarter's release. Because buyers compare spec sheets on a retail shelf or procurement spreadsheet before experiencing daily friction, products steadily accumulate controls and modes until complexity breaks usability—creating an opening for a nimble, single-purpose competitor.
- **Organizational Silos and Schedule Compression:** Marketing, engineering, industrial design, and support often optimize conflicting scorecards across separate departments with weak communication channels. When release deadlines compress, field observation and usability testing are the first steps cut, shipping unverified conceptual models directly to frustrated customers.
- **Coordinated Total Experience and Deliberate Subtraction:** Great commercial design requires cross-functional teams owning the entire customer journey—from unboxing and onboarding to ongoing maintenance and support—combined with leadership willpower to delete underused features and preserve a coherent, understandable core.

### 🏢 Real-World Example / Case Study
By the early 2010s, Evernote had earned passionate word-of-mouth around a crisp, focused promise: capture any note, photo, or web clip and retrieve it effortlessly across devices. Yet as competition intensified across cloud productivity suites and enterprise collaboration tools, Evernote succumbed to classic creeping featurism. Rather than perfecting sync speed and core search reliability, the company expanded across disparate directions—launching Work Chat, Presentation Mode, Evernote Food, Evernote Hello, Context recommendations, and even an online physical lifestyle store. As features multiplied, menus grew crowded, synchronization bugs surfaced, and everyday note-taking felt sluggish and cluttered. Recognizing that bloat was eroding its core advantage, Evernote under CEO Chris O'Neill subsequently shuttered peripheral apps, closed the physical merchandise store, and refocused engineering discipline back onto reliable capture, organization, and retrieval.

### ⚙️ Actionable Rules of Thumb
- Establish a strict 'one feature in, one feature out' deprecation policy so every new workflow added to the interface requires retiring or simplifying an obsolete control.
- Embed customer support leads and usability researchers inside product-planning reviews alongside sales so buyer-checklist requests are weighed against daily user friction.
- Protect a non-negotiable usability testing window before major release freezes; never treat schedule slippage as license to skip real-user verification.

> [!question] Diagnostic Self-Test
> *Which features shipped over the past year to satisfy a sales checklist or executive request are actively cluttering the screen for the majority of everyday users?*

---

## 🔗 See Also

- [[universal-principles-of-design|Universal Principles of Design]] — Design principles
- [[rework|Rework]] — Simplicity in UX
