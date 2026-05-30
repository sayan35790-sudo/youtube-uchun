# SOURCES.md — Niche: American Personal Finance / Faceless YouTube
> Source hierarchy, fact-checking protocol, and the "I Don't Know" principle.
> Version 1.0

---

## ⚠️ CRITICAL RULE

> **Claude uses ONLY sources from this file.**
> If a statistic, claim, or quote is not in the tables below — apply the "I Don't Know" principle.
> Inventing, "estimating," or carrying over facts from other contexts is STRICTLY PROHIBITED.
> Financial misinformation carries legal and reputational risk. When in doubt: flag, don't fabricate.

---

## 1. SOURCE HIERARCHY

### 🔴 LEVEL 1 — Primary Sources (Maximum Priority)
Use for: tax rules, contribution limits, federal statistics, regulations, official government data.

| # | Source | URL | Data Type | Notes |
|---|--------|-----|-----------|-------|
| 1 | IRS (Internal Revenue Service) | https://www.irs.gov | Tax brackets, deductions, contribution limits, penalties | Update annually — limits change each year |
| 2 | Federal Reserve (Board of Governors) | https://www.federalreserve.gov | Interest rates, consumer credit, monetary policy data | Releases H.15, G.19, Z.1 reports |
| 3 | Bureau of Labor Statistics (BLS) | https://www.bls.gov | CPI, inflation, wage data, employment | Monthly updates |
| 4 | U.S. Census Bureau | https://www.census.gov | Median income, poverty rates, household data | Annual updates via CPS |
| 5 | Social Security Administration | https://www.ssa.gov | Social Security benefits, FICA, retirement age | Annual adjustments |
| 6 | Department of Labor (DOL) | https://www.dol.gov | ERISA, 401(k) rules, minimum wage, FMLA | Regulatory source |
| 7 | Consumer Financial Protection Bureau | https://www.consumerfinance.gov | Consumer debt data, mortgage stats, complaint data | Reliable federal agency |
| 8 | SEC (Securities and Exchange Commission) | https://www.sec.gov | Investment regulations, disclosure rules, investor education | Use sec.gov/investor for consumer content |
| 9 | Congressional Budget Office (CBO) | https://www.cbo.gov | Federal budget, economic projections, deficit data | Nonpartisan |

---

### 🟠 LEVEL 2 — Major Financial Media & Research
Use for: context, trends, illustrative data, expert commentary. Must cite Level 1 for hard numbers when possible.

| # | Source | URL | Data Type | Notes |
|---|--------|-----|-----------|-------|
| 1 | Vanguard Research | https://institutional.vanguard.com/content/dam/inst/vanguard-has/insights-pdfs | Long-term return data, retirement research | Trusted industry research |
| 2 | Investopedia | https://www.investopedia.com | Definitions, explanations, guides | Use for explanation context, not raw statistics |
| 3 | Bankrate | https://www.bankrate.com | Current rates: savings, CD, mortgage, credit card APR | Survey-based, updated frequently |
| 4 | NerdWallet | https://www.nerdwallet.com | Consumer finance guides, rate comparisons | Good for current contribution limits context |
| 5 | The Wall Street Journal | https://www.wsj.com | Economic news, markets, policy analysis | Paywall — use specific articles, cite date |
| 6 | Bloomberg | https://www.bloomberg.com | Markets, economic data, policy | Paywall — cite specific reports |
| 7 | CNBC | https://www.cnbc.com | Personal finance news, market data | Use for current events context, not hard stats |
| 8 | Pew Research Center | https://www.pewresearch.org | Surveys on wealth, inequality, financial behavior | Nonpartisan, well-documented methodology |
| 9 | Federal Reserve Bank of St. Louis (FRED) | https://fred.stlouisfed.org | Economic time series data | Excellent for historical data, publicly accessible |

---

### 🟡 LEVEL 3 — Specialized & Academic Sources
Use for: research backing, behavioral finance, deeper context. Require additional Level 1–2 corroboration for statistics.

| # | Source | URL | Data Type | Conditions |
|---|--------|-----|-----------|------------|
| 1 | NBER (National Bureau of Economic Research) | https://www.nber.org | Working papers, economic research | Cite paper title + author; note "working paper, not peer-reviewed" if applicable |
| 2 | Brookings Institution | https://www.brookings.edu | Policy analysis, wealth inequality | Nonpartisan think tank — cite report date |
| 3 | Urban Institute | https://www.urban.org | Tax policy, retirement, household finance | Credible — cite specific report |
| 4 | FINRA (Financial Industry Regulatory Authority) | https://www.finra.org | Investor education, market rules | Use investor.gov content |
| 5 | Journal of Finance / AFA publications | https://afajof.org | Peer-reviewed academic research | Cite journal + DOI; note if findings are contested |

---

### 🔵 LEVEL 4 — DO NOT USE

| Source | Why Prohibited |
|--------|---------------|
| Reddit (r/personalfinance, r/wallstreetbets) | Unverified, anecdotal, no editorial review |
| Anonymous YouTube channels / TikTok finance | Cannot verify credentials or accuracy |
| Crypto influencer blogs | Extreme conflict of interest, no verification |
| Wikipedia as primary source | Can be edited, not a financial authority |
| AI-generated content as a source | Circular — hallucinations reinforcing hallucinations |
| Individual personal finance blogs (without credentials) | No regulatory oversight, no accountability |
| Press releases without third-party corroboration | Single-source, potentially promotional |
| "X finance guru says..." without direct citation | Celebrity ≠ verified data |

---

## 2. FACT-CHECKING RULES

### 🔴 Critical Facts (Must Have 2+ Level 1–2 Sources)
Error in these categories damages credibility, could mislead viewers financially, or create legal exposure.

| Fact Type | Examples | Minimum Sources |
|-----------|---------|-----------------|
| Tax brackets and rates | "The 22% bracket applies to income between $X and $Y" | 2 (IRS + CNBC/NerdWallet confirming) |
| Contribution limits | "401(k) limit is $23,500 in 2026" | 2 (IRS + Bankrate/NerdWallet) |
| Federal Reserve rate | "The fed funds rate is X%" | 2 (FederalReserve.gov + FRED) |
| Median income / poverty data | "Median household income is $80,610" | 2 (Census + BLS) |
| Social Security rules | "Full retirement age is 67 for those born after 1960" | 2 (SSA + DOL) |
| Investment returns | "S&P 500 historically averages ~10%/year" | 2 (Vanguard or Fidelity data + FRED) |

---

### 🟠 Dynamic Data (Verify Within 90 Days of Publish Date)

| Data Type | Source | Max Age | Last Verified | Status |
|-----------|--------|---------|---------------|--------|
| IRS contribution limits (401k, IRA, HSA) | IRS.gov/retirement-plans | Annual (post-Oct update) | DD/MM/YYYY | ✅ / ❌ |
| Federal Reserve benchmark rate | FederalReserve.gov | Monthly FOMC meetings | DD/MM/YYYY | ✅ / ❌ |
| Average credit card APR | Bankrate.com weekly survey | 4 weeks | DD/MM/YYYY | ✅ / ❌ |
| Median home price | NAR / Census | Quarterly | DD/MM/YYYY | ✅ / ❌ |
| CPI / inflation rate | BLS.gov | Monthly | DD/MM/YYYY | ✅ / ❌ |
| Medicare / Social Security COLA | SSA.gov | Annual (announced Oct) | DD/MM/YYYY | ✅ / ❌ |

> ⚠️ **Rule:** Before publishing any script, the creator verifies that all dynamic data in the script falls within the allowed age window. Outdated figures get updated or removed.

---

### 🟡 Stable / Historical Data (1 Source, Level 2–3 OK)

| Type | Example |
|------|---------|
| Historical S&P 500 returns | Long-run average, not a specific year |
| Behavioral finance research | "Studies show people feel losses 2x more than gains" |
| Compound interest math | Mathematically fixed — cite formula, not a source |
| General tax system structure | How brackets work (not specific 2026 rates) |

---

## 3. SOURCE VERIFICATION TABLE

> Fill for each script that contains statistics or factual claims. All rows must show ✅ before publishing.

| Claim in Script | Source 1 (level) | Source 2 (level) | Date Verified | Status |
|-----------------|-----------------|-----------------|---------------|--------|
| "401(k) limit $23,500 in 2026" | IRS.gov (L1) | NerdWallet (L2) | DD/MM/YYYY | ✅ / ❌ |
| "Average credit card APR ~24%" | FederalReserve.gov (L1) | Bankrate (L2) | DD/MM/YYYY | ✅ / ❌ |
| *(add all script facts)* | | | | |

---

## 4. QUOTE ATTRIBUTION TABLE

> Any statement attributed to a named person, organization, or study requires a row here.
> No row = the quote cannot appear in the script.

| Quote / Claim | Attributed To | Role / Credentials | Source URL | Date |
|---------------|-------------|-------------------|------------|------|
| "Compound interest is the eighth wonder of the world" | Misattributed to Einstein — use with note | Commonly cited — NOT verified Einstein | Note it's a popular saying | n/a |
| *(add all attributed quotes)* | | | | |

---

## 5. THE "I DON'T KNOW" PRINCIPLE

### When Claude MUST stop and flag rather than write:

**Scenario 1 — Stat not in SOURCES.md**
> If a number, percentage, or factual claim cannot be traced to a source in this file:
> Claude writes: `[REQUIRES SOURCE: find verified data for "[claim]" before publishing]`
> Claude does NOT generate a "plausible-sounding" number.

**Scenario 2 — Data may be outdated**
> If a source is dated more than 12 months ago for tax/rate data, or more than 3 years for historical trends:
> Claude writes: `[STALE DATA: last verified source from YYYY — please update before publishing]`

**Scenario 3 — Conflicting sources**
> If two Level 1–2 sources give different numbers:
> 1. Claude notes BOTH figures with attribution
> 2. Claude does NOT pick the more convenient one
> 3. Claude flags: `[CONFLICT: Source A says X, Source B says Y — creator to resolve]`

**Scenario 4 — Investment / Tax Advice Boundary**
> Claude does NOT write: "You should put your emergency fund in a high-yield savings account."
> Claude DOES write: "Many people in this situation use a high-yield savings account — it's worth comparing options based on your own needs and talking to a financial advisor."

**Scenario 5 — Named Expert Quotes**
> Claude cannot attribute specific quotes to Warren Buffett, Dave Ramsey, Suze Orman, or any real person without a verifiable source.
> If the quote is in the attribution table with a URL → use it.
> If not → write the idea in the channel's own voice, unattributed.

---

## 6. NICHE-SPECIFIC FINANCIAL CONTENT RULES

### Illustrative Examples vs. Real Case Studies

| Content Type | Rule |
|--------------|------|
| Fictional example ("Let's say Sarah has $30K in debt") | Label "this is an illustrative example" in narration |
| Real viewer story | Get explicit permission; anonymize name and identifying details |
| Case study from published research | Cite the study; note study parameters |
| Testimonial / results claim | Requires "results not typical" disclosure |

### Legal Bright Lines in Finance Content

| Topic | What Claude Cannot Write | What Claude Can Write |
|-------|--------------------------|----------------------|
| Stock picks | "Buy AAPL / TSLA / any ticker" | "Some investors look at index ETFs like VTI or VOO" (no buy rec) |
| Crypto | Price predictions of any kind | Historical context + volatility disclaimer |
| Tax advice | "Deduct X from your taxes" | "Some taxpayers qualify to deduct X — a CPA can confirm if this applies to you" |
| Insurance | Product recommendations | "Term vs. whole life is a common comparison — here's how they differ" |
| Legal advice | "Sue your employer for X" | "Some people in this situation consult an employment attorney" |

---

## 7. PRE-PUBLISH CHECKLIST

```
[ ] All stats in verification table have status ✅
[ ] All named quotes in attribution table
[ ] Dynamic data verified within allowed window (see §3)
[ ] No Level 4 sources used
[ ] Investment topics have "past performance" disclaimer
[ ] Tax topics have "consult a CPA" language
[ ] Illustrative examples labeled in script narration
[ ] No specific buy/sell/invest recommendations for individual securities
[ ] Income claims include "results vary" or similar
```

---

*File: SOURCES.md · Niche: American Personal Finance / Faceless YouTube · Version 1.0*
*Update whenever IRS releases new contribution limits, Federal Reserve changes rates, or Census releases new income data.*
