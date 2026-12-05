---
title: "Marketing Metrics"
author: "Paul Farris et al"
category: "Analysis"
book_index: 76
edition: "FT Press 3rd Edition"
description: "Tracking vanity metrics (impressions, followers) rather than customer acquisition costs (CAC) and customer lifetime value (LTV)."
tags:
  - mba
  - mba/analysis
---

*by **Paul Farris et al** · FT Press 3rd Edition · Category: [Analysis](./index.md)*

> [!abstract] Core Bottleneck Solved
> Tracking vanity metrics (impressions, followers) rather than customer acquisition costs (CAC) and customer lifetime value (LTV).

> [!tip] Read When
> You are spending money on marketing but cannot quantify which channels produce sustainable operating profit.

> [!warning] Skip When
> You have zero marketing budget and rely entirely on word-of-mouth with no paid customer acquisition.

> [!info] 15-Minute Triage Test
> Calculate your LTV:CAC ratio: is it comfortably above 3.0x with a payback period under 12 months?

---

## 1. Share of Customer, Market Share, and Brand Penetration
*Market*

> [!quote] Core Thesis
> Headline market share hides the real levers of growth until you decompose it into who buys the category, how many buyers choose your brand, and how much of their total category spending you actually capture.

### 🎯 When to Read (Real-World Symptom)
Your leadership team celebrates a modest bump in overall revenue share—or panics over a dip—without knowing whether the change came from winning new households, losing repeat buyers to a competitor, or shifting toward lighter-spending segments.

### 🧠 Core Mental Models & Tactical Mechanisms
- **Market-Share Decomposition (Penetration × Share of Requirements × Usage Index):** Unit market share is the product of brand penetration (the percentage of category buyers who purchase your brand), share of requirements (the fraction of their category purchases captured by your brand), and heavy-usage index (whether your buyers consume more or less than the category average). Treating market share as a single number blinds operators to which lever actually moved.
- **Revenue vs. Unit Share Divergence:** Revenue market share divides your sales dollars by total category dollars, whereas unit share divides physical units or accounts. Comparing the two yields a relative price index; rising revenue share paired with falling unit share signals price inflation masking customer defection.
- **Brand and Category Development Indices (BDI and CDI):** Comparing brand sales per capita against category sales per capita across regions separates strong regional brand preference from sheer underlying category demand, preventing teams from misallocating ad budgets into stagnant territories.

### 🏢 Real-World Example / Case Study
Retailers in the mid-1990s typically measured success through aggregate market share and store footfall, slashing prices across the aisle whenever rivals gained ground. When British grocer Tesco partnered with data consultancy dunnhumby—led by Clive Humby and Edwina Dunn alongside Tesco executive Terry Leahy—to launch the Tesco Clubcard, the retailer gained SKU-level visibility into individual household baskets rather than anonymous cash-register totals. By separating household penetration from share of requirements across categories, Tesco discovered that millions of loyal shoppers who already visited weekly for staples were buying wine, baby supplies, and financial services elsewhere. Instead of subsidizing broad margin-destroying price wars to chase total market share, Tesco sent targeted Clubcard vouchers tailored to each household's missing category spend. That shift raised share of wallet among existing customers without bloating promotional waste, propelling Tesco ahead of established UK supermarket rivals and turning loyalty analytics into a durable competitive moat.

### ⚙️ Actionable Rules of Thumb
- Decompose every quarterly market-share report into brand penetration, share of requirements among your buyers, and relative usage intensity before approving campaign budgets.
- Track unit share alongside revenue share with a consistent market definition so price increases never masquerade as genuine customer adoption.
- Compute regional BDI and CDI ratios to distinguish territories where your brand underperforms category demand from regions where the category itself lacks traction.

> [!question] Diagnostic Self-Test
> *If your brand's market share shifted last quarter, was the movement driven by acquiring new category buyers, capturing a larger share of existing customers' wallets, or changing average purchase volume?*

## 2. Customer Margins and Lifetime Value (LTV)
*LTV*

> [!quote] Core Thesis
> Customer lifetime value must be calculated on discounted net contribution margin rather than top-line revenue, because ignoring fulfillment costs, retention decay, and the cost of capital systematically induces companies to overpay for unprofitable growth.

### 🎯 When to Read (Real-World Symptom)
Your marketing dashboards celebrate rising customer acquisition volume based on optimistic multi-year revenue projections, yet cash reserves keep shrinking because early-month churn and variable servicing costs erase expected future profits.

### 🧠 Core Mental Models & Tactical Mechanisms
- **Margin-Based LTV Formula:** Lifetime value equals periodic dollar contribution per retained customer multiplied by the retention rate divided by the sum of one plus the discount rate minus the retention rate: M × r / (1 + d − r). Using gross revenue instead of true contribution margin—revenue minus COGS, shipping, payment fees, and support—massively inflates perceived customer worth.
- **Geometric Retention Decay and Cohort Reality:** Assuming an average customer stays indefinitely or extrapolating from early-adopter cohorts masks steep early-period attrition. A modest drop in monthly retention rate disproportionately collapses the retention multiplier r / (1 + d − r), turning seemingly lucrative customers into net losses.
- **Time-Value Discounting and Prospect Lifetime Value (PLTV):** Future cash flows carry risk and capital cost, so each future period's margin must be discounted by rate d. Moreover, acquisition spending must be evaluated against Prospect Lifetime Value—the expected return across all prospects solicited, not just the survivors who convert.

### 🏢 Real-World Example / Case Study
Meal-kit pioneer Blue Apron offered a textbook demonstration of how optimistic LTV assumptions collide with cohort unit economics. Ahead of its 2017 initial public offering, the company's disclosures framed customer value around multi-quarter gross revenue projections against upfront marketing spend, encouraging rapid subscriber expansion through discounted introductory boxes. Yet once independent analysts scrutinized cohort retention curves alongside rising fulfillment, cold-chain packaging, and food-spoilage expenses, a harsher equation emerged. Many subscribers acquired via heavy promotions cancelled shortly after their discounted intro period ended, sharply lowering the realized retention rate r in the LTV denominator. Simultaneously, operational complexity at automated fulfillment centers compressed variable contribution margins per box. Because high early-month attrition truncated effective customer tenure before acquisition outlays could be recovered, Blue Apron was forced to slash marketing spend—causing active customer counts and revenue to contract rapidly in subsequent years.

### ⚙️ Actionable Rules of Thumb
- Strip all variable fulfillment, shipping, payment processing, and customer-support costs out of revenue before entering contribution margin M into any LTV model.
- Compute LTV separately by acquisition cohort and channel rather than using a blended company-wide retention average that hides promotional churn.
- Apply an explicit annual discount rate reflecting your true cost of capital so distant, uncertain renewal cash flows cannot justify reckless upfront acquisition spending.

> [!question] Diagnostic Self-Test
> *If you recalculate your LTV using net variable contribution margin and actual ninety-day cohort retention rather than revenue and annual averages, how many acquisition channels turn unprofitable?*

## 3. Customer Acquisition Cost (CAC) and Payback Period
*CAC*

> [!quote] Core Thesis
> Even a favorable LTV-to-CAC ratio can bankrupt a growing business if the fully loaded acquisition cost takes too many months of contribution margin to pay back in real cash.

### 🎯 When to Read (Real-World Symptom)
Sales are climbing rapidly every quarter, yet you constantly need fresh outside capital or credit lines just to fund next month's ad spend because new customers consume cash upfront faster than existing customers return it.

### 🧠 Core Mental Models & Tactical Mechanisms
- **Fully Loaded vs. Blended Ad-Only CAC:** True Customer Acquisition Cost sums every marketing dollar, agency fee, promotional discount, sales salary, commission, and onboarding expense over a period and divides by gross new customers acquired. Excluding sales headcount or hiding behind blended organic-plus-paid averages artificially flatters paid channel economics.
- **CAC Payback Period (Months to Recover):** Dividing fully loaded CAC by monthly gross margin per customer yields the payback horizon. Long payback periods lock up working capital; if churn strikes before the payback month arrives, the company never recovers its upfront investment.
- **Marginal CAC Escalation Curve:** Customer acquisition costs are never flat across scale. Early campaigns harvest high-intent buyers cheaply, whereas scaling budgets pushes spend into saturated auctions and lower-intent audiences, causing marginal CAC on the next hundred customers to exceed average historical CAC.

### 🏢 Real-World Example / Case Study
Direct-to-consumer mattress brand Casper Sleep demonstrated how deceptive CAC-to-payback dynamics can trap even a category-defining consumer company. Pioneering the bed-in-a-box model, Casper scaled rapidly through podcast sponsorships, subway ads, search auctions, and physical retail showrooms. However, when the company prepared for its 2020 initial public offering and opened its financial disclosures, investors saw the structural friction beneath its top-line momentum. Mattresses are an infrequent, multi-year replacement purchase, meaning repeat-purchase velocity is inherently low compared to recurring software or consumables. As copycat rivals flooded online ad auctions, Casper's marginal customer acquisition outlays climbed while heavy promotional discounting and showroom overhead squeezed net contribution on the first order. Without fast repeat orders to amortize acquisition expenses, Casper often spent nearly as much or more to acquire a new buyer as that buyer's initial gross profit returned—leaving the business dependent on external capital rather than self-funding growth.

### ⚙️ Actionable Rules of Thumb
- Include sales compensation, creative production, agency retainers, software tools, and first-order promotional discounts inside your fully loaded CAC calculation.
- Track paid-only CAC separately from organic signups so word-of-mouth referrals never subsidize underperforming ad campaigns.
- Establish a strict payback ceiling—typically under twelve months of gross contribution margin—before authorizing budget increases in any marginal acquisition channel.

> [!question] Diagnostic Self-Test
> *Excluding organic and referral signups, how many months of net gross profit does it take to recover the fully loaded sales and marketing cost of your most recent paid customer cohort?*

## 4. Sales Force and Channel Metrics
*Channels*

> [!quote] Core Thesis
> Selling through field reps and distribution partners fails whenever leadership tracks gross shipments instead of weighted retail presence, intermediary margin waterfalls, and territory workload capacity.

### 🎯 When to Read (Real-World Symptom)
Your factories are shipping record volume and sales reps appear constantly busy, yet retail sell-through stalls, key accounts complain about stockouts, and distributors quietly push rival brands instead of yours.

### 🧠 Core Mental Models & Tactical Mechanisms
- **Numeric vs. ACV and PCV Distribution:** Numeric distribution measures the raw percentage of retail outlets carrying your product, whereas All Commodity Volume (ACV) and Product Category Volume (PCV) weight each outlet by its total store or category sales. High numeric reach paired with low ACV means your reps are filling low-volume shelves while missing the anchor stores that drive real velocity.
- **Channel Margin Waterfall (Chain of Markups):** Wholesalers and retailers calculate margin as a percentage of their own selling price rather than your factory price. Working backward from the target retail street price through every intermediary's margin requirement reveals whether your wholesale list price leaves partners enough profit to grant prime shelf space.
- **Sales Force Workload and Territory Sizing:** Effective territory quotas start from workload capacity—multiplying account tiers by target call frequency and average visit duration, then dividing by each rep's available selling hours—rather than splitting historical revenue arbitrarily.

### 🏢 Real-World Example / Case Study
Multi-tier beverage distribution illustrates how channel metrics govern market dominance far more than factory output alone. At The Coca-Cola Company, global scale has historically rested on separating concentrate manufacturing from independent bottlers, grocery chains, convenience outlets, and fountain accounts—each operating on distinct margin waterfalls and service costs. Under leaders such as Roberto Goizueta, Coca-Cola treated weighted distribution—whether its brands sat inside high-traffic supermarkets, cold-vault coolers, and quick-service restaurants within arm's reach of desire—as the primary operational pulse rather than raw outlet counts. When bottlers chased easy numeric placement in low-turnover locations or discounted multi-packs excessively to hit short-term case quotas, channel inventory backed up and retail margins eroded. By aligning bottler incentives around ACV-weighted availability, out-of-stock rates, and fountain-versus-retail channel economics, the system protected partner profitability at every link in the chain while ensuring high-velocity outlets stayed continuously stocked.

### ⚙️ Actionable Rules of Thumb
- Measure ACV and PCV weighted distribution alongside numeric store counts so sales reps prioritize high-volume anchor accounts over easy low-velocity placements.
- Model the full backward margin waterfall from end-customer street price through every distributor and retailer before finalizing wholesale list prices or trade promotions.
- Audit sales territories annually using a bottom-up workload formula—accounts times required calls divided by selling hours—to eliminate overloaded territories and unearned windfalls.

> [!question] Diagnostic Self-Test
> *When you map the full margin waterfall from your wholesale price to the end buyer's checkout price, does every distributor and retailer earn enough unit profit to actively champion your SKU over competing lines?*

## 5. Pricing Strategy Metrics: Price Elasticity and Breakeven
*Pricing*

> [!quote] Core Thesis
> Every price change triggers a simultaneous margin-versus-volume tug-of-war, so cutting or raising prices without calculating price elasticity and contribution breakeven turns intuitive pricing moves into operating losses.

### 🎯 When to Read (Real-World Symptom)
Your commercial team launches a steep promotional discount hoping to boost market share—or hikes list prices expecting instant profit expansion—only to see net operating income fall sharply once the quarter closes.

### 🧠 Core Mental Models & Tactical Mechanisms
- **Price Elasticity of Demand:** Defined as the percentage change in unit quantity demanded divided by the percentage change in price, elasticity reveals whether buyers flee when prices shift. On high-margin products, a price cut rarely generates enough incremental unit volume to offset the lost margin on units you would have sold anyway.
- **Optimal Margin and Inverse-Elasticity Rule:** At profit maximization for constant marginal cost, optimal percentage gross margin equals negative one divided by price elasticity (-1 / E). Inelastic niches where buyers face high switching costs justify premium markups, whereas elastic commodity markets punish unilateral price hikes.
- **Breakeven Volume Lift After Price Cuts:** Before approving a discount, compute the required unit volume increase: new contribution must equal prior contribution. Because a ten-percent price cut on a thirty-percent gross-margin item sacrifices a third of unit contribution, volume must jump by half simply to keep total gross profit flat.

### 🏢 Real-World Example / Case Study
Department store chain J.C. Penney delivered one of modern retail's clearest lessons in misreading segment price elasticity and contribution breakeven. In early 2012, newly appointed chief executive Ron Johnson dismantled the retailer's longstanding cadence of frequent sales events, markdowns, and coupons, replacing them with simplified everyday flat pricing under a Fair and Square banner. Management assumed shoppers would welcome lower transparent ticket prices without the clutter of promotional circulars. In reality, core J.C. Penney shoppers exhibited far higher promotional elasticity and reference-price sensitivity than anticipated: the emotional reward of redeeming a coupon against a higher anchor price drove store visits and basket size. Stripping away discounts effectively raised the perceived net price for deal-hunting households, triggering a steep collapse in foot traffic and same-store sales. Because department stores carry massive fixed lease and payroll commitments, that revenue drop pushed operating volume well below the chain's contribution breakeven point, forcing massive losses and a rapid leadership reversal.

### ⚙️ Actionable Rules of Thumb
- Calculate the exact unit-volume lift required to break even on gross profit dollars before approving any price reduction or promotional campaign.
- Estimate segment-level price elasticity through controlled regional or digital price tests rather than extrapolating from customer surveys.
- Separate fixed store or platform overhead from true variable unit costs so contribution margin per unit is unmistakable during pricing reviews.

> [!question] Diagnostic Self-Test
> *If you cut your flagship offer's price by ten percent tomorrow, what exact percentage increase in unit volume is required merely to preserve today's total gross profit dollars?*

## 6. Digital Marketing Metrics: CTR, CPA, and Churn Rate
*Digital*

> [!quote] Core Thesis
> Top-of-funnel digital efficiency metrics like high click-through rates and low cost per acquisition create an illusion of performance whenever downstream conversion quality, attribution incrementality, and customer churn are left unmeasured.

### 🎯 When to Read (Real-World Symptom)
Your paid-search and social ad managers hit every weekly CTR and cost-per-click target, yet net active users stagnate and marketing spend keeps climbing just to replace departing first-time buyers.

### 🧠 Core Mental Models & Tactical Mechanisms
- **Funnel Cost Cascade (CPM → CPC → CPA):** Cost per thousand impressions (CPM) divided by Click-Through Rate (CTR) yields Cost per Click (CPC); dividing CPC by landing-page conversion rate gives Cost per Acquisition (CPA). Optimizing CTR alone with curiosity-bait ads lowers CPC while flooding the funnel with low-intent visitors, driving true CPA upward.
- **Incremental vs. Attributed CPA:** Platform dashboards take credit for users who would have converted organically via brand search or direct visits. Without holdout tests or geo-lift experiments, paid digital spend routinely subsidizes existing demand while reporting deceptively low attributed CPA.
- **Churn Rate as the Funnel's Escape Valve:** Monthly customer churn is the fraction of active accounts lost each period; even small increases in churn force acquisition spend onto an accelerating treadmill simply to hold revenue flat, because replacing departing buyers consumes the entire budget meant for net expansion.

### 🏢 Real-World Example / Case Study
Mobile e-commerce marketplace Wish, operated by ContextLogic, vividly demonstrated what happens when digital acquisition metrics outrun post-purchase retention. In the run-up to its late-2020 public listing, Wish scaled aggressively into one of the largest performance-ad buyers on social networks, using algorithmic bidding and bargain-bin product imagery to generate strong click-through rates and inexpensive app installs. On surface-level acquisition dashboards, the top of the funnel appeared extraordinarily efficient. Underneath, however, slow international shipping, inconsistent merchant quality, and confusing item sizing generated severe post-purchase dissatisfaction and elevated buyer churn. Rather than earning organic repeat visits, the marketplace had to continually repurchase user attention through paid feeds. When Apple's App Tracking Transparency update restricted cross-app ad targeting in 2021, Wish's paid CPA surged while organic retention failed to support the business—forcing management to slash ad budgets and triggering a steep contraction in active buyers and revenue.

### ⚙️ Actionable Rules of Thumb
- Tie paid-media compensation and campaign approvals to net retained-customer CPA at ninety days rather than raw click-through rate or first-visit conversion cost.
- Run periodic geographic or audience holdout tests on major digital channels to separate truly incremental conversions from cannibalized organic traffic.
- Diagnose elevated churn immediately after the first transaction by pairing digital funnel analytics with fulfillment speed, onboarding friction, and refund-rate tracking.

> [!question] Diagnostic Self-Test
> *If you paused your highest-volume paid digital ad set for two weeks, what share of its reported conversions would disappear versus arriving anyway through organic or direct channels?*

---

## 🔗 See Also

- [[thinking-statistically|Thinking Statistically]] — Data validity
- [[getting-everything-you-can|Getting Everything You Can Out of All You’ve Got]] — Lifetime value expansion
