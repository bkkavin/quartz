---
title: "Show Me The Numbers"
author: "Stephen Few"
category: "Communication"
book_index: 52
edition: "Analytics Press 2nd Edition"
description: "Designing cluttered, misleading charts (3D pie charts, rainbow colors) that obscure quantitative insight."
tags:
  - mba
  - mba/communication
---

*by **Stephen Few** · Analytics Press 2nd Edition · Category: [Communication](./index.md)*

> [!abstract] Core Bottleneck Solved
> Designing cluttered, misleading charts (3D pie charts, rainbow colors) that obscure quantitative insight.

> [!tip] Read When
> You are building executive dashboards, financial reports, or analytics decks for stakeholders.

> [!warning] Skip When
> You are designing abstract modern museum paintings.

> [!info] 15-Minute Triage Test
> Audit your chart: can an executive extract the core quantitative comparison in under 5 seconds?

---

## 1. Introduction to Quantitative Information Design
*Foundations*

> [!quote] Core Thesis
> Quantitative information design succeeds only when the display medium—table or graph—matches the reader's exact cognitive task rather than aesthetic decoration.

### 🎯 When to Read (Real-World Symptom)
Leadership meetings stall in endless debates over spreadsheet printouts or flashy 3D slide decks because nobody can spot the underlying operational trend or look up an exact unit figure without squinting.

### 🧠 Core Mental Models & Tactical Mechanisms
- **Tables Encode Value via Text; Graphs Encode via Visual Attributes:** A table arranges discrete numbers in rows and columns so the eye and brain read exact individual figures directly. A graph translates quantities into visual objects—bar lengths, line slopes, or point positions—allowing the visual cortex to absorb overall patterns, trends, and anomalies in milliseconds.
- **Task-Driven Medium Selection:** Neither tables nor graphs are universally superior. Tables excel when readers must look up specific individual figures, compare exact multi-unit values across rows, or verify precision. Graphs dominate when readers need to perceive shape, rate of change, clustering, or outliers across many data points simultaneously.
- **Design as Communication, Not Decoration:** Every extra flourish—gradients, faux textures, drop shadows, or rotated 3D perspectives—forces the viewer to spend working memory separating ornamentation from numerical signal. Clarity comes from removing everything that does not serve rapid, accurate interpretation.

### 🏢 Real-World Example / Case Study
Newsroom graphics desks once treated business charts primarily as editorial illustrations meant to break up dense columns of financial prose, frequently squeezing multi-country economic comparisons into cluttered pie graphics or decorative dial motifs. Recognizing that readers needed rapid precision rather than visual fireworks, The Financial Times data visualization team led by Alan Smith codified the FT Visual Vocabulary—a disciplined decision framework matching every analytical story to its optimal quantitative form. Instead of letting designers improvise around stylistic preferences, reporters first identified whether the reader needed exact individual lookup (favoring clean, well-aligned reference tables) or comparative shape across time, ranking, or deviation (favoring crisp line charts, bar charts, or dot plots). Institutionalizing that task-first separation eliminated distracting embellishments across print and digital editions and turned dense macroeconomic releases into immediately scannable briefings for global decision-makers.

### ⚙️ Actionable Rules of Thumb
- Identify whether your audience needs exact individual values or big-picture patterns before opening any charting software.
- Use a clean table whenever exact numerical precision or side-by-side comparison of disparate units is required, and resist converting it into a chart for visual variety.
- Replace decorative chart elements—such as 3D bars, glossy gradients, and picture fills—with flat, plain-geometry encodings whose sole job is accurate perception.

> [!question] Diagnostic Self-Test
> *If you hand your current report to an executive for ten seconds, can they tell whether they are meant to look up an exact figure or interpret a broader pattern without asking you to explain the slide?*

## 2. Numbers Worth Knowing and Data Types
*Data Types*

> [!quote] Core Thesis
> Every quantitative display fails before the first chart is drawn if the designer confuses categorical labels, ranked orderings, and true interval measurements or aggregates incompatible units.

### 🎯 When to Read (Real-World Symptom)
Analysts average five-point survey satisfaction scores to two decimal places, connect unrelated product categories with a line graph, or compare raw department totals without normalizing for headcount or revenue.

### 🧠 Core Mental Models & Tactical Mechanisms
- **Nominal, Ordinal, and Quantitative Scales:** Nominal data names distinct categories without intrinsic sequence, such as sales regions, product lines, or acquisition channels. Ordinal data carries meaningful rank order without equal spacing between steps, such as credit tiers or customer satisfaction ratings. Only quantitative interval and ratio values—revenue dollars, unit counts, or cycle duration—support true arithmetic magnitude, subtraction, and proportional visual encoding.
- **Visual Encodings Must Respect Scale Properties:** Connecting nominal categories with a continuous line tricks the eye into perceiving an imaginary trajectory across unrelated buckets. Likewise, assigning a sequential color gradient to nominal categories falsely implies increasing rank or magnitude, whereas distinct hues belong to categorical separation and varying lightness belongs to ordered intensity.
- **Distinguishing Measures, Precision, and Context:** Raw counts frequently mislead decision-makers when underlying scale differs across groups, and excessive decimal precision creates false confidence. Pairing absolute metrics with meaningful rates, ratios, and consistent summary statistics—knowing when the median resists extreme outlier skew far better than the arithmetic mean—prevents costly operational misdiagnoses.

### 🏢 Real-World Example / Case Study
Arriving at the Scutari barracks hospital during the Crimean War, Florence Nightingale found British Army Medical Department ledgers mixing wildly inconsistent death classifications and unstandardized headcounts across regiments. Officials routinely glanced at aggregate casualties and assumed battlefield combat explained the toll. Working alongside statistician William Farr in 1858, Nightingale overhauled military mortality reporting by enforcing strict nominal separation between preventable zymotic diseases, combat wounds, and other causes, while normalizing monthly fatalities against troop strength per thousand soldiers. Once categorical labels were separated cleanly and expressed as consistent quantitative rates, her famous coxcomb diagrams proved beyond dispute that unsanitary hospital conditions killed vastly more British soldiers than enemy fire—triggering sweeping War Office sanitation reforms.

### ⚙️ Actionable Rules of Thumb
- Classify every field in your dataset as nominal, ordinal, or quantitative before choosing chart axes, line connectors, or color palettes.
- Replace arithmetic averages of skewed metrics—such as customer order values or support resolution times—with medians or distribution summaries.
- Normalize raw volume metrics by a consistent denominator (revenue per employee, defects per thousand units) whenever comparing entities of unequal size.

> [!question] Diagnostic Self-Test
> *Are any lines, color gradients, or arithmetic averages in your current report treating arbitrary category codes or ranked ratings as continuous numeric quantities?*

## 3. Tables: When and How to Use Them
*Tables*

> [!quote] Core Thesis
> Well-designed tables strip away heavy grid cages and rely on disciplined alignment, tabular numerals, whitespace, and logical sorting so readers can look up exact values and scan columns effortlessly.

### 🎯 When to Read (Real-World Symptom)
Financial review packs drown readers in spreadsheets bordered by thick black cell outlines, centered currency decimals, and alphabetical product lists that hide the highest-margin outliers.

### 🧠 Core Mental Models & Tactical Mechanisms
- **Alignment Mirrors Data Type:** Left-align text labels so category names share a clean vertical reading edge, and right-align quantitative values—using fixed-width tabular numerals and consistent decimal places—so digits of equal place value stack vertically and magnitudes stand out at a glance.
- **Whitespace and Subtle Rules Replace Heavy Grid Cages:** Wrapping every cell in dark vertical and horizontal borders creates visual vibration that competes with the numbers inside. Eliminating vertical lines altogether and using generous cell padding, subtle alternating fill tints, or faint horizontal rules groups rows cleanly without visual noise.
- **Meaningful Ordering and Summary Placement:** Alphabetical row sorting only serves lookup by name; sorting by primary metric magnitude immediately reveals top performers and lagging divisions. Placing totals and group subtotals consistently—at the bottom for additive detail or prominently shaded at the top for executive rollups—keeps hierarchy unmistakable.

### 🏢 Real-World Example / Case Study
Mutual fund prospectuses in the mid-1980s routinely buried investors inside inconsistent tables cluttered with heavy boxed rules, uneven decimal rounding, and footnote-laden fee schedules that made cross-fund comparison exhausting. When Joe Mansueto founded Morningstar in 1984 and later teamed with analyst Don Phillips to standardize independent fund reporting, the company transformed how complex multi-unit portfolio metrics were tabulated on a single reference sheet. Morningstar stripped away decorative grid framing, aligned trailing returns, expense ratios, and risk measures in crisp right-aligned numeric columns with uniform decimal precision, and organized fund holdings into predictable, whitespace-separated blocks. Advisors and individual savers could suddenly verify exact fee drag alongside multi-year performance figures in seconds, turning disciplined table typography into an industry-wide analytical benchmark.

### ⚙️ Actionable Rules of Thumb
- Remove all vertical gridlines and heavy cell borders from your reporting tables, using whitespace and light gray horizontal rules or subtle row banding instead.
- Right-align every numeric column with uniform decimal precision and tabular numerals while left-aligning text labels and matching header alignment to column data.
- Sort table rows by the primary decision metric (such as revenue contribution or variance) rather than defaulting to alphabetical order unless pure name lookup is the goal.

> [!question] Diagnostic Self-Test
> *Can a reader scan straight down your numeric columns and instantly spot the largest and smallest magnitudes by digit length and decimal alignment without squinting through dark cell borders?*

## 4. Graphs: Matching Relationships to Graph Types
*Graphs*

> [!quote] Core Thesis
> Every business question expresses one of seven core quantitative relationships, and accurate comprehension depends on mapping each relationship to the graph encoding that human eyes judge most precisely.

### 🎯 When to Read (Real-World Symptom)
Presenters pick flashy pie, donut, or radar charts from spreadsheet templates, forcing executives to guess wedge angles and area ratios instead of seeing clear rankings or trends.

### 🧠 Core Mental Models & Tactical Mechanisms
- **Seven Fundamental Quantitative Relationships:** Business data answers seven structural questions: time-series progression, ranking order, part-to-whole composition, deviation from a reference baseline, distribution spread, correlation between paired variables, and nominal comparison across discrete groups.
- **Encoding Precision Hierarchy:** Human perception judges 2D position along a common scale and bar length far more accurately than angles, circular areas, or color saturation. Consequently, bar charts and dot plots outperform pie charts for part-to-whole or nominal comparisons, line charts capture continuous time trends, diverging bars expose positive-versus-negative variance around zero, histograms or box plots reveal distribution shape, and scatter plots uncover bivariate correlation.
- **Zero Baselines and Honest Axes:** Bar lengths must always originate at zero because readers interpret total bar height visually; truncating a bar axis exaggerates minor differences into artificial crises. Conversely, line charts or dot plots tracking small fluctuations around a high baseline may narrow the scale when changes matter, provided the non-zero axis is unmistakably labeled.

### 🏢 Real-World Example / Case Study
Spreadsheet users staring at rows of sales transactions in the late 1990s routinely clicked chart wizards by trial and error, producing warped 3D cones and overcrowded pie slices whenever reporting deadlines loomed. Coming out of Stanford University's Polaris visual database research, Chris Stolte, Pat Hanrahan, and Christian Chabot co-founded Tableau Software in 2003 to bind relational queries directly to perceptually sound visual grammar. Rather than leaving analysts to guess among dozens of ornamental templates, Tableau introduced its 'Show Me' logic to examine the mix of categorical dimensions and quantitative measures selected by the user and recommend matching structural forms—line graphs for time series, horizontal bars for rankings, scatter plots for correlations, and small-multiple grids when comparisons multiplied. Embedding relationship-to-graph discipline straight into everyday analyst software helped enterprise teams abandon decorative guesswork and standardize on clear, comparable visual evidence.

### ⚙️ Actionable Rules of Thumb
- Name the exact relationship your chart must reveal—trend, ranking, deviation, distribution, correlation, part-to-whole, or nominal comparison—before picking a visual form.
- Eliminate pie, donut, and radar charts from operational reporting; use sorted horizontal bar charts or dot plots so readers compare values along a common aligned baseline.
- Anchor every bar chart strictly at a zero baseline, and reserve horizontal bars for long category labels so readers never tilt their heads to read rotated text.

> [!question] Diagnostic Self-Test
> *If you replace your current pie or multi-axis chart with a simple sorted bar chart, line graph, or scatter plot, does the critical comparison become faster to judge accurately?*

## 5. Visual Perception and Gestalt Principles
*Perception*

> [!quote] Core Thesis
> Great quantitative displays work with human visual biology by exploiting preattentive attributes and Gestalt grouping laws so the eye grasps structure before conscious reading begins.

### 🎯 When to Read (Real-World Symptom)
Dashboards use ten competing bright colors, scattered legends, and cramped box borders, exhausting viewers' short-term working memory before they locate a single operational anomaly.

### 🧠 Core Mental Models & Tactical Mechanisms
- **Preattentive Visual Processing:** Before conscious attention kicks in, the visual cortex detects differences in length, 2D position, hue, color intensity, size, orientation, and enclosure in a fraction of a second. Reserving bright contrast or bold markers strictly for the single anomaly or target metric makes critical exceptions pop out instantaneously.
- **Gestalt Principles of Grouping:** The brain automatically organizes visual marks into coherent groups using proximity (nearby items belong together), similarity (matching color, shape, or size signals shared category), enclosure (subtle shaded regions or light borders bind related metrics), closure, continuity, and connection (lines linking sequential points express trajectory).
- **Working Memory Bottlenecks:** Conscious working memory holds only a handful of visual chunks simultaneously. When a chart forces readers to bounce back and forth between a remote color legend and twelve unaligned bars, each eye movement overwrites short-term memory and degrades analytical speed.

### 🏢 Real-World Example / Case Study
French cartographer Jacques Bertin confronted a persistent bottleneck at his Paris Laboratoire de Graphique during the 1960s: economists and planners drowned in statistical tables whose patterns remained invisible until translated onto paper, yet draftsmen lacked a coherent science for choosing marks and colors. Culminating in his landmark 1967 treatise 'Sémiologie Graphique,' Bertin systematically mapped the visual variables available on a flat plane—planar position, size, value, texture, hue, orientation, and shape—against how human eyes perceive association, order, and quantity. His laboratory demonstrated that pairing spatial proximity with consistent visual similarity allowed analysts to spot regional clusters and industrial anomalies across dense reorderable matrices in a single glance, whereas arbitrary mixes of shapes and saturated hues shattered visual grouping. Bertin's perceptual grammar became a cornerstone of modern data visualization practice.

### ⚙️ Actionable Rules of Thumb
- Highlight only the focal data series or critical exception with a high-contrast accent hue, rendering supporting context in muted neutral grays.
- Place direct text labels beside lines and bars instead of relying on distant color legends that force constant back-and-forth eye scanning.
- Group related metrics through whitespace proximity or a subtle pale enclosure tint rather than wrapping every widget in heavy dark boxes.

> [!question] Diagnostic Self-Test
> *When you glance at your chart for one second and look away, does your eye immediately land on the single most important trend or outlier via preattentive contrast?*

## 6. Eliminating Non-Data Ink and Chart Clutter
*Clutter*

> [!quote] Core Thesis
> Maximizing the data-ink ratio—stripping every non-essential border, heavy gridline, 3D distortion, and redundant label—forces the viewer's full attention onto the quantitative evidence itself.

### 🎯 When to Read (Real-World Symptom)
Quarterly business reviews showcase spreadsheet charts weighted down by dark background fills, tilted category labels, dual y-axes, and thick gridlines that drown out the actual performance curve.

### 🧠 Core Mental Models & Tactical Mechanisms
- **Reduce Non-Data Ink First:** Drawing on Edward Tufte's data-ink principle, any pixel that neither represents data values nor supports essential scale lookup is visual noise. Removing outer chart borders, heavy tick marks, shaded plot backgrounds, and drop shadows clears the canvas instantly.
- **De-emphasize Supporting Reference Ink:** Axes, tick labels, and reference gridlines exist solely to anchor reading, never to compete with the data. Rendering gridlines in ultra-light neutral gray (or removing them completely when direct data labels suffice) lets bars and lines carry clean visual weight.
- **Eliminate Redundant Encoding and Fake Depth:** Displaying exact numbers on top of every bar while also keeping a y-axis duplicates information unless precision is critical; rotating 2D charts into 3D perspective distorts bar heights and hides shorter columns behind taller ones; and stacking two unrelated scales onto dual y-axes creates misleading visual intersections.

### 🏢 Real-World Example / Case Study
Even respected business publications occasionally slip into cluttered chart habits when tight print deadlines collide with complex datasets. In a widely cited internal transparency audit led by visual data journalist Sarah Leo, The Economist's graphics team revisited dozens of its own published charts and exposed how crowded dual scales, dense overlapping tick marks, noisy shading, and truncated comparisons had obscured clear trends. Rather than defending legacy house habits, the team published side-by-side redrawn versions that stripped away heavy framing, retired confusing dual-axis overlays in favor of cleanly separated panels, muted structural gridlines into soft neutral grays, and placed concise annotations directly beside key turning points. That disciplined data-ink cleanup transformed visually congested graphics into effortless, high-trust visual arguments for millions of weekly readers.

### ⚙️ Actionable Rules of Thumb
- Audit your next slide deck by deleting outer plot boxes, dark gridlines, background gradients, and 3D depth effects from every chart.
- Mute axis lines and remaining reference gridlines to light gray so data series occupy the foreground in clean visual hierarchy.
- Split dual-y-axis charts into stacked single-scale panels sharing a synchronized x-axis so correlation never relies on arbitrary scale manipulation.

> [!question] Diagnostic Self-Test
> *If you erase one visual element at a time from your chart—a border, a gridline, a legend box, or a redundant label—does removing it hurt comprehension, or does the signal immediately sharpen?*

## 7. Designing Executive Dashboards with High Signal
*Dashboards*

> [!quote] Core Thesis
> An executive dashboard earns its screen space only when it fits on a single unscrolling view, packs dense comparative context via bullet graphs and sparklines, and immediately flags exceptions demanding action.

### 🎯 When to Read (Real-World Symptom)
Senior leaders ignore expensive business intelligence portals filled with oversized speedometer dials, scrolling carousels, and saturated red-yellow-green traffic lights that look busy yet fail to show whether performance is improving or off-target.

### 🧠 Core Mental Models & Tactical Mechanisms
- **Single-Screen Overview Without Scrolling:** A dashboard exists to support rapid situational awareness, not deep archival exploration. Fitting all primary KPIs within a single screen lets the viewer synthesize cross-functional cause and effect at a glance without hunting across hidden tabs or scrolling off-screen.
- **High-Density Micro-Visualizations (Bullet Graphs and Sparklines):** Skeuomorphic car-dashboard gauges and thermometer bars waste huge screen area to convey one lone number. Replacing them with bullet graphs—compact bars showing current value, target marker, and qualitative performance bands—alongside word-sized sparklines preserves dense historical trajectory and goal context in minimal space.
- **Exception-First Alert Discipline:** Coating every widget in bright green, yellow, and red traffic lights creates visual noise that masks genuine trouble. Muting normal in-bounds metrics in calm neutrals and reserving crisp visual alerts strictly for breaches of actionable thresholds directs immediate leadership intervention.

### 🏢 Real-World Example / Case Study
Hospital administrators and clinical teams across Intermountain Healthcare faced a classic information overload dilemma as electronic records proliferated: leadership binders bulged with disconnected compliance spreadsheets, yet care teams still struggled to spot which clinical protocols were drifting off standard in real time. Under the quality leadership of Dr. Brent James, Intermountain consolidated operational cost and patient-outcome tracking into focused, single-screen monitoring views engineered around actionable variance. Rather than cluttering screens with ornamental dials or undifferentiated green status badges, teams paired concise baseline targets with longitudinal trend curves so physicians and unit managers could immediately pinpoint outlier wards, trace protocol deviations, and intervene at the point of care. Anchoring high-density visual monitoring directly to operational thresholds turned passive reporting into continuous clinical and cost improvement.

### ⚙️ Actionable Rules of Thumb
- Constrain every operational dashboard to a single screen sized for the decision-maker's actual monitor, eliminating vertical scrolling and hidden widget tabs.
- Replace all speedometer gauges and oversized KPI number cards with compact bullet graphs paired with sparklines that show target, performance bands, and historical direction.
- Suppress bright green 'normal' indicators and apply high-contrast alert markers solely when a metric crosses a predefined action threshold.

> [!question] Diagnostic Self-Test
> *Can an executive scan your entire dashboard on one screen in thirty seconds and name the exact metric farthest below target, its recent trend direction, and who owns the fix?*

---

## 🔗 See Also

- [[how-to-lie-with-statistics|How to Lie with Statistics]] — Chart deception
- [[turning-numbers-into-knowledge|Turning Numbers Into Knowledge]] — Data analysis
