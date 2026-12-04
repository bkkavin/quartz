---
title: "How to Lie with Statistics"
author: "Darrell Huff"
category: "Analysis"
book_index: 75
edition: "W. W. Norton Edition"
description: "Being duped by truncated chart axes, biased samples, and semi-attached statistical claims."
tags:
  - mba
  - mba/analysis
---

*by **Darrell Huff** · W. W. Norton Edition · Category: [Analysis](./index.md)*

> [!abstract] Core Bottleneck Solved
> Being duped by truncated chart axes, biased samples, and semi-attached statistical claims.

> [!tip] Read When
> Vendors, media, or competitors present sensational statistical claims to sell you products or services.

> [!warning] Skip When
> You are reading a book of pure fiction.

> [!info] 15-Minute Triage Test
> Look at any corporate growth chart: did the author start the vertical Y-axis at zero, or truncate it to exaggerate growth?

---

## 1. The Sample with the Built-In Bias
*Bias*

> [!quote] Core Thesis
> A massive dataset cannot rescue a defective selection method; whenever the mechanism used to gather respondents systematically favors one subgroup over the wider population, the resulting statistic measures the sampling filter rather than reality.

### 🎯 When to Read (Real-World Symptom)
Your product team launches a major pricing overhaul or feature pivot based on thousands of glowing survey replies from newsletter subscribers or active power users, only to watch mainstream prospect conversion collapse upon rollout.

### 🧠 Core Mental Models & Tactical Mechanisms
- **Frame-Coverage Exclusion:** Sampling from an accessible list—such as telephone books, club rosters, or paid subscriber emails—silently strips away everyone outside that directory. When the excluded group differs systematically in income, urgency, or workflow constraints, the survey projects an illusion of consensus.
- **Self-Selection and Response-Rate Skew:** Mail-in questionnaires, voluntary feedback links, and inbound polls over-represent people with intense pride, anger, or spare time. Because non-respondents rarely share the exact motives or outcomes of volunteers, even a twenty-percent return rate invalidates broad population claims.
- **Interviewer and Environment Contagion:** How and where a question is asked alters who answers and how candidly they speak. Respondents routinely soften embarrassing truths—underreporting debt, exaggerating reading habits, or echoing socially approved preferences—turning polite compliance into corrupted market intelligence.

### 🏢 Real-World Example / Case Study
Ten million postcards could not buy an accurate forecast in the autumn of 1936, when The Literary Digest—analyzed directly by Darrell Huff in his opening chapter—predicted that Republican challenger Alf Landon would crush President Franklin D. Roosevelt in a landslide. Historically, the magazine had earned national prestige by correctly calling multiple prior presidential races using massive straw polls. For 1936, its editors mailed ballots to roughly ten million Americans drawn from telephone directories, magazine subscription lists, and automobile registration records, receiving more than two million returned postcards. Yet Roosevelt carried forty-six of forty-eight states in one of the most decisive victories in American history, and the financial and reputational fallout helped push The Literary Digest out of business within two years. The fatal flaw lay not in sample size—which was enormous—but in structural frame bias combined with voluntary non-response. Amid the Great Depression, households owning telephones, cars, and magazine subscriptions skewed disproportionately affluent and anti-New Deal, while those most likely to mail back straw ballots held stronger opposition views than non-respondents. Meanwhile, scientific pollsters using small, carefully stratified quota samples accurately predicted the Roosevelt sweep because representativeness beats sheer volume every time.

### ⚙️ Actionable Rules of Thumb
- Audit the sampling frame of every customer survey, benchmark report, or analyst study by asking who was systematically excluded before a single question was asked.
- Reject conclusions drawn from opt-in website polls or low-response email blasts unless you measure and adjust for non-response bias against your total target market.
- Supplement passive digital feedback with stratified outreach to silent segments—including churned accounts, lost deals, and non-users—to verify whether vocal respondents match your true buyer base.

> [!question] Diagnostic Self-Test
> *Which profitable or at-risk segment of your target market was completely absent from the mailing list, CRM filter, or interview pool behind your latest strategic assumption?*

## 2. The Well-Chosen Average: Mean, Median, and Mode
*Averages*

> [!quote] Core Thesis
> An unqualified 'average' conceals more than it reveals because presenters deliberately swap between the arithmetic mean, the median, and the mode depending on whether extreme outliers help or hurt their argument.

### 🎯 When to Read (Real-World Symptom)
Your leadership dashboard reports healthy 'average' customer lifetime value, deal size, or employee tenure, yet frontline reps struggle with tiny, short-lived accounts that look nothing like the headline figure.

### 🧠 Core Mental Models & Tactical Mechanisms
- **Mean Sensitivity to Right-Skewed Outliers:** The arithmetic mean divides total sum by headcount, allowing a handful of whale contracts, executive bonuses, or viral spikes to drag the average sharply upward. Under skewed distributions, almost nobody in the group actually earns or experiences the mean.
- **Median vs. Mode Strategic Swapping:** The median marks the exact middle observation—half above, half below—making it immune to runaway extremes. The mode marks the single most frequent cluster. When labor negotiators, marketers, or vendors want the figure to look larger or smaller, they quietly pick whichever definition flatters their pitch.
- **Spread Suppression (Hiding Variance):** Two teams can share an identical mean and median while operating under wildly different risks—one tightly clustered near target, the other split between runaway winners and catastrophic losses. Without interquartile ranges or standard deviations, central tendency masks structural instability.

### 🏢 Real-World Example / Case Study
Conventional salary aggregators routinely distorted technology hiring markets by publishing a single undifferentiated 'average' compensation figure for broad titles like Software Engineer. Because corporate pay ladders span junior entry roles earning modest cash base all the way up to principal architects receiving massive equity grants, folding every band into an arithmetic mean created a phantom benchmark that misrepresented both ends of the market—inflating candidate expectations for mid-level offers while understating senior packages. Co-founders Zaheer Mohiuddin and Zuhayeer Musa launched Levels.fyi to expose what blended averages concealed. Rather than collapsing diverse career tracks into one number, their platform anchored verified crowdsourced submissions to explicit company level equivalencies, reported medians instead of outlier-skewed means, and displayed full percentile spreads alongside separate base, equity, and bonus components. By replacing an opaque generic average with stratified medians and distribution bands, candidates and compensation teams gained an accurate operational map of actual market pay rather than an arithmetic artifact.

### ⚙️ Actionable Rules of Thumb
- Ban the unqualified word 'average' in board decks, KPI reviews, and vendor evaluations; require every metric owner to label whether the figure is a mean, median, or mode.
- Pair every skewed business metric—such as order value, ticket resolution time, and customer revenue—with both its median and its 25th-to-75th percentile range.
- Segment heterogeneous cohorts into distinct operational tiers before computing averages so whale enterprise accounts never mask churn among small-business buyers.

> [!question] Diagnostic Self-Test
> *If you removed the top five percent of whale deals, outlier salaries, or power users from your primary KPI today, would your current 'average' still support your operational plan?*

## 3. The Little Figures That Are Not There
*Significance*

> [!quote] Core Thesis
> Headline percentages and impressive averages are operationally meaningless whenever the presenter omits sample size, standard error, and dispersion—the missing figures that separate genuine signal from coin-flip luck.

### 🎯 When to Read (Real-World Symptom)
Your marketing or sales lead declares an A/B test a decisive victory after seeing a huge relative conversion jump on Tuesday, only for performance to evaporate the following week once real traffic volume arrives.

### 🧠 Core Mental Models & Tactical Mechanisms
- **Small-Sample Variance Illusion:** Just as flipping a fair coin four times frequently yields three or four heads, tiny pilot batches produce extreme percentages purely by random chance. Reporting a bold headline percentage while hiding the tiny denominator exploits audience intuition that rates are stable.
- **Standard Error and Confidence Interval Concealment:** Every sample estimate floats inside a band of probable error that shrinks only with the square root of sample size. Omitting the plus-or-minus margin lets noisy point estimates masquerade as razor-sharp precision.
- **Range and Baseline Suppression:** Claiming that a software patch cut latency by half or that an investment returned ten percent hides the dispersion across accounts and the starting baseline. Knowing whether outcomes clustered tightly or swung from disaster to windfall completely changes the risk decision.

### 🏢 Real-World Example / Case Study
Evaluating a rare-event medical intervention requires confronting the silent denominators and error margins that small pilot studies conveniently overlook. When Jonas Salk developed his killed-virus polio vaccine in the early 1950s, encouraging preliminary laboratory antibody results could not prove real-world protection because paralytic polio struck relatively few children per thousand and fluctuated unpredictably across seasons and neighborhoods. A small local trial might look miraculously effective simply because a mild outbreak skipped that county that summer. Sponsored by the National Foundation for Infantile Paralysis, epidemiologist Dr. Thomas Francis Jr. at the University of Michigan refused to rely on ambiguous small-sample comparisons. Instead, Francis designed a rigorous 1954 nationwide field trial enrolling roughly 1.8 million schoolchildren—known as the Polio Pioneers—with a massive randomized, double-blind placebo arm alongside observed controls. By pre-specifying sample power, preserving complete denominators, and calculating formal confidence bounds before unblinding the data, the Francis Report eliminated statistical guesswork and proved genuine efficacy beyond random seasonal noise.

### ⚙️ Actionable Rules of Thumb
- Enforce a mandatory 'N and Margin' rule on every internal dashboard, experiment readout, and vendor case study: reject any percentage that lacks both raw numerator/denominator counts and error bounds.
- Pre-calculate minimum sample sizes before launching A/B tests, pricing experiments, or pilot rollouts instead of peeking early and stopping when results look flattering.
- Require dispersion metrics—such as minimum, maximum, and interquartile ranges—alongside every performance claim so extreme variance cannot hide behind a smooth point estimate.

> [!question] Diagnostic Self-Test
> *Which celebratory conversion rate, defect reduction, or benchmark claim on your desk right now hides a tiny sample size or omits its confidence interval?*

## 4. Much Ado About Practically Nothing
*Differences*

> [!quote] Core Thesis
> Small numerical differences between competing rankings, test scores, or quarterly metrics frequently sit well inside normal measurement noise, meaning teams waste resources chasing statistical ghosts.

### 🎯 When to Read (Real-World Symptom)
Managers spend weeks investigating why one regional branch slipped three ranking spots or launch urgent product rewrites after a competitor beats them by half a percentage point in a benchmark survey.

### 🧠 Core Mental Models & Tactical Mechanisms
- **Probable Error Overlap:** Every measurement instrument—whether an aptitude exam, customer satisfaction survey, or conversion tracker—carries inherent sampling and test-retest jitter. When two figures differ by less than their combined margins of error, the apparent gap is indistinguishable from random fluctuation.
- **False Precision in Point Rankings:** Converting fuzzy band estimates into crisp integer ranks or single-decimal percentages tricks human judgment into treating noisy ties as meaningful hierarchies. Moving from fourth place to ninth place often reflects rounding noise rather than operational decay.
- **Statistical vs. Practical Significance Confusion:** With massive automated traffic, even a trivial, commercially worthless difference can cross formal significance thresholds. Conversely, noisy week-over-week swings tempt operators to overreact to random variance as if a structural shift occurred.

### 🏢 Real-World Example / Case Study
Scoreboards and ordinal rankings routinely tempt evaluators to treat tiny numerical gaps as decisive proof of superiority. In standardized university admissions, applicants, parents, and test-prep marketers frequently obsess over narrow ten- or twenty-point differences on the SAT—celebrating one student or coaching method as clearly stronger than another. Yet Educational Testing Service (ETS) and the College Board explicitly publish the exam's Standard Error of Measurement alongside every score report to warn against exactly this illusion. Because an individual's performance fluctuates across testing days, question mixes, and fatigue levels, any observed test score represents only an approximate range rather than a pinpoint truth. Under College Board's documented measurement guidelines, two test-takers separated by only a couple dozen points have overlapping true-score bands and are statistically indistinguishable in underlying readiness. When admissions officers or hiring teams instead filter candidates using rigid single-point cutoffs without respecting error bands, they mistake normal testing noise for genuine capability gaps.

### ⚙️ Actionable Rules of Thumb
- Display explicit confidence bands or error bars on every KPI comparison, employee evaluation rubric, and A/B test report before allowing teams to declare winners or losers.
- Establish minimum practical-effect thresholds in advance—such as a required margin lift above customer-acquisition cost—so statistically real but commercially trivial noise never triggers costly engineering sprints.
- Refuse to rank sales reps, branch offices, or vendors into strict top-to-bottom ladders when their performance scores cluster within one standard error of the group mean.

> [!question] Diagnostic Self-Test
> *Which apparent drop, ranking shift, or competitor lead currently consuming executive attention actually falls inside normal measurement error?*

## 5. The Gee-Whiz Graph: Truncated Y-Axes
*Graphs*

> [!quote] Core Thesis
> Chopping off the zero baseline or stretching a chart's aspect ratio turns routine single-digit fluctuations into visual rockets or cliffs without altering a single number in the underlying spreadsheet.

### 🎯 When to Read (Real-World Symptom)
Quarterly investor decks or vendor pitch slides showcase dramatic hockey-stick growth curves and towering comparison bars, yet the actual percentage improvement barely moves the needle on net margin.

### 🧠 Core Mental Models & Tactical Mechanisms
- **Baseline Truncation (The Gee-Whiz Crop):** When a presenter cuts away the bottom eighty or ninety percent of the vertical Y-axis so the scale begins just below the lowest data point, a modest five-percent climb fills the entire chart height and visually mimics a tenfold explosion.
- **Aspect-Ratio Stretching and Compression:** Changing the ratio between horizontal width and vertical height alters the perceived slope of any line chart. Compressing the time axis horizontally while stretching the value axis vertically manufactures an urgent crisis; widening the horizontal axis flattens steep growth into apparent stagnation.
- **Axis Ordering and Dual-Scale Sleight of Hand:** Unlabeled grid intervals, inverted vertical axes, or dual Y-axes with mismatched scales allow an author to force unrelated trend lines to cross or diverge on demand—guiding a viewer's eye toward a pre-selected narrative.

### 🏢 Real-World Example / Case Study
Visual illusions on official dashboards rarely require altering a single underlying spreadsheet cell—manipulating the axes alone suffices to invert reality. In May 2020, as public officials evaluated reopening timelines, the Georgia Department of Public Health published a daily bar chart tracking newly confirmed COVID-19 cases across its hardest-hit counties. At first glance, the chart presented a reassuring downward staircase from left to right, visually signaling that outbreaks were steadily subsiding across the state. When independent data analysts inspected the horizontal X-axis labels underneath the bars, however, they discovered the dates were not arranged chronologically. Instead, the bars had been sorted in descending order of total daily height—jumping backward and forward across non-sequential days—while individual county bars inside each date cluster were also reshuffled from day to day. Paired with truncated vertical baselines common across corporate reporting, this axis manipulation created an instant visual impression of steady decline even where raw numbers remained flat or uneven, forcing the agency to apologize and rebuild the graphic with true chronological ordering.

### ⚙️ Actionable Rules of Thumb
- Mandate a true zero baseline on every bar chart and magnitude comparison presented in financial reviews, vendor pitches, and operational dashboards.
- Inspect both X- and Y-axis tick labels, spacing intervals, and chronological order before interpreting the slope or direction of any chart.
- Re-plot suspiciously steep vendor growth curves at a balanced aspect ratio starting from zero—or read the raw data table directly—before committing budget.

> [!question] Diagnostic Self-Test
> *If you restored a true zero baseline and equal chronological spacing to the most dramatic chart in this week's executive deck, would its visual slope still justify urgency?*

## 6. The One-Dimensional Picture: Visual Distortions
*Pictograms*

> [!quote] Core Thesis
> Doubling the height of a pictogram, icon, or 3D graphic automatically squares its surface area and cubes its implied volume, exaggerating a modest twofold gain into a fourfold or eightfold visual illusion.

### 🎯 When to Read (Real-World Symptom)
Marketing brochures, annual reports, and executive slides replace plain bar charts with scaled icons—giant stacks of coins, bloated 3D cylinders, or tilted pie wedges—leaving stakeholders with wildly inflated impressions of relative scale.

### 🧠 Core Mental Models & Tactical Mechanisms
- **Quadratic Area and Cubic Volume Multiplication:** Human eyes judge the size of two-dimensional shapes by surface area and three-dimensional objects by volume rather than linear height. When an illustrator doubles both the height and width of a money bag or oil barrel to represent a twofold increase, the viewer perceives four times the area and eight times the physical volume.
- **Three-Dimensional Perspective and Pie-Slice Tilt:** Tilting a pie chart into pseudo-3D perspective enlarges foreground wedges while shrinking background wedges of identical numerical share, visually distorting market-share or budget allocations without changing any printed label.
- **Non-Uniform Unit Repetition vs. Linear Bars:** True pictorial statistics—pioneered by the ISOTYPE system—represent quantity by repeating identical, uniformly sized icons in clean rows, whereas stretching a single icon proportionally turns quantitative comparison into visual exaggeration.

### 🏢 Real-World Example / Case Study
Scaling an illustrated object simultaneously in height and width hijacks human spatial perception even when printed captions tell the truth. During the 1980s, USA Today—published by Gannett—revolutionized newspaper graphics by replacing dense statistical tables with colorful, eye-catching pictorial charts featuring illustrated shopping bags, airplanes, buildings, and stacks of bills. Information-design theorist Edward Tufte audited these widely imitated corporate and media graphics and documented how decorative scaling, three-dimensional extrusion, and perspective angles introduced severe visual distortion—a metric Tufte termed the 'Lie Factor,' defined as the ratio between the size of an effect shown in the graphic and the size of the effect in the data. When a newspaper or annual report drew a second icon twice as tall and twice as wide to depict a doubled budget or ridership figure, readers instinctively processed the fourfold area jump rather than the twofold linear height. Modern business-intelligence standards consequently banned 3D extrusions and proportional icons in favor of flat bar charts and equal-size repeated unit grids.

### ⚙️ Actionable Rules of Thumb
- Eliminate all scaled pictograms, 3D pie charts, bubble-size guesses, and perspective bar graphics from internal reporting and external marketing decks.
- Whenever illustrating counts with icons for non-technical audiences, keep every symbol identical in pixel dimensions and express larger quantities strictly by repeating whole units.
- Calculate the visual 'Lie Factor' before publishing any infographic by comparing the physical pixel ratio of the largest versus smallest element against the actual numerical ratio.

> [!question] Diagnostic Self-Test
> *Where in your sales collateral, board reports, or product analytics do 3D effects, bubble areas, or oversized icons visually exaggerate modest numerical differences?*

## 7. The Semi-Attached Figure and Post Hoc Fallacies
*Fallacies*

> [!quote] Core Thesis
> When presenters cannot prove a direct causal claim, they attach a genuine statistic from an adjacent or unrelated context—or treat mere temporal correlation as cause and effect—to borrow undeserved credibility.

### 🎯 When to Read (Real-World Symptom)
Sales decks claim your industry peers achieve dramatic efficiency gains after adopting a vendor's platform, yet independent audits reveal the cited benchmark came from an unrelated test or a seasonal market rebound.

### 🧠 Core Mental Models & Tactical Mechanisms
- **The Semi-Attached Figure Bait-and-Switch:** When someone cannot verify that Product X solves Problem Y, they cite a real number proving Product X correlates with Trait Z—hoping the listener equates Trait Z with Problem Y. Laboratory killing of germs in a petri dish says nothing about curing colds in living airways, yet the clinical statistic sits beside the retail promise.
- **Post Hoc Ergo Propter Hoc (Sequence Mistaken for Cause):** Observing that B followed A—revenue rose after a website redesign, or productivity dipped after adopting remote work—proves chronology, not causation. Confounding third variables, seasonality, and natural recovery routinely drive both events simultaneously.
- **Reverse Causation and Proxy Substitution:** High-performing companies invest in training, and college graduates earn more than non-graduates, yet attributing the entire outcome to the visible badge ignores preexisting selection advantages, capital reserves, and customer momentum.

### 🏢 Real-World Example / Case Study
Detaching an authentic measurement from its original boundary conditions lets a marketing narrative borrow scientific authority without proving its core premise. During the aggressive commercial rollout of OxyContin in the late 1990s, Purdue Pharma's promotional literature and physician sales pitches frequently cited a 1980 letter to the editor in The New England Journal of Medicine by Jane Porter and Dr. Hershel Jick to reassure doctors that opioid addiction was extraordinarily rare. On paper, the source was a real medical publication. In substance, however, the citation was a textbook semi-attached figure: Porter and Jick's five-sentence note merely tallied hospitalized patients receiving short-term narcotics under strict inpatient nursing supervision. Purdue Pharma detached that inpatient finding from acute hospital care and applied it to long-term, unsupervised outpatient prescriptions for chronic pain—an entirely different clinical regime with radically different dependence dynamics. Treating a narrow inpatient tally as proof of chronic outpatient safety obscured severe real-world addiction risk and ultimately triggered massive regulatory, medical, and legal reckoning.

### ⚙️ Actionable Rules of Thumb
- Match every cited statistic word-for-word against the exact claim being made: verify that the test subject, environment, time horizon, and metric definition match your operational reality.
- Whenever an internal initiative appears to drive a sudden KPI jump, demand a control group or historical seasonal baseline before crediting the intervention.
- List at least two plausible confounding variables—such as pricing shifts, macroeconomic tailwinds, or customer mix changes—for every correlation presented in quarterly business reviews.

> [!question] Diagnostic Self-Test
> *Is the impressive statistic justifying your current vendor purchase or policy shift actually measuring the exact outcome you want, or was it borrowed from an adjacent, easier context?*

## 8. How to Talk Back to a Statistic: Five Questions
*Defense*

> [!quote] Core Thesis
> Every operator can neutralize misleading data in under five minutes by cross-examining any claim with five diagnostic questions: who says so, how they know, what is missing, whether the subject changed, and whether it makes physical sense.

### 🎯 When to Read (Real-World Symptom)
Executive teams rubber-stamp glossy consultant decks, fund pitches, or vendor ROI projections solely because the numbers appear mathematically sophisticated, only to discover fatal assumptions after cash is committed.

### 🧠 Core Mental Models & Tactical Mechanisms
- **Incentive and Methodology Audit ('Who Says So?' and 'How Does He Know?'):** Track down both the financial or ideological stake of the publisher and the exact data-collection mechanism. Unchecked self-reporting, biased frames, and microscopic samples invalidate smooth conclusions regardless of how prestigiously they are packaged.
- **Omission and Definition-Shift Detection ('What Is Missing?' and 'Did Somebody Change the Subject?'):** Hunt for suppressed denominators, absent standard errors, omitted non-response rates, and sneaky mid-argument swaps—such as shifting from gross revenue to net cash, or from supervised trials to unsupervised field use.
- **Domain-Physics Sanity Check ('Does It Make Sense?'):** Compare any sensational statistic against independent operational constraints—headcount, market capacity, unit economics, and physical time limits. When a number violates basic domain reality, distrust the model before adjusting reality.

### 🏢 Real-World Example / Case Study
Five disciplined questions can systematically dismantle even a multi-billion-dollar quantitative mirage without inside access. Beginning in 1999, derivatives analyst Harry Markopolos—working at Rampart Investment Management—was asked to replicate the steady, low-volatility returns reported by Bernard L. Madoff Investment Securities. Applying a rigorous cross-examination mirroring Darrell Huff's five-question defense, Markopolos immediately spotted impossible anomalies. Asking 'Who says so?' and 'How does he know?' revealed that Madoff self-custodied client assets and relied on a tiny, obscure storefront accounting firm rather than a major independent auditor, while reporting an unnaturally smooth return stream with virtually no losing months through severe market downturns. Asking 'What is missing?' and 'Does it make sense?' exposed the fatal physical contradiction: Madoff's stated split-strike conversion strategy required trading S&P 100 index option contracts at a dollar scale exceeding the entire open interest available on the Chicago Board Options Exchange. Although regulators ignored his repeated submissions for years, Markopolos's external numerical audit proved mathematically that the reported track record was physically impossible long before the firm collapsed in 2008.

### ⚙️ Actionable Rules of Thumb
- Run Darrell Huff's five-question checklist—Who says so, How do they know, What is missing, Did someone change the subject, and Does it make sense—before approving any major budget, acquisition, or vendor contract.
- Require every external pitch or internal forecast to list its primary data source, excluded populations, sample sizes, and physical capacity ceilings on an explicit assumptions appendix.
- Assign a rotating devil's advocate during quarterly business reviews whose sole job is checking denominators, definition consistency, and physical plausibility across headline metrics.

> [!question] Diagnostic Self-Test
> *Which high-stakes metric or vendor ROI projection currently guiding your roadmap would collapse if subjected to Huff's five-question cross-examination?*

---

## 🔗 See Also

- [[thinking-statistically|Thinking Statistically]] — Statistical concepts
- [[show-me-the-numbers|Show Me The Numbers]] — Ethical charting
