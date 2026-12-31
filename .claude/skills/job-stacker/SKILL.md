---
name: job-stacker
description: "Weekly pipeline review — rank all open estimates and active leads by close probability so the contractor knows exactly who to call today and in what order. Scores deals with the HEAT system across 4 dimensions, classifies by job type, flags stale estimates and seasonal risks, and builds a day-by-day action plan. Uses Perplexity for seasonal demand context and local market conditions."
---

# Job Stacker / Pipeline Prioritizer Skill

> **Purpose:** Stop working 15 estimates equally. Stack-rank your pipeline so you spend this week on the 3 jobs most likely to close and pay you.

---

## TOOLS (all optional)
- **Perplexity MCP** — seasonal demand context, local market conditions (recommended)

**None of these are required.** This skill runs on Claude Code's built-in web search (WebSearch) and page reader (WebFetch). The tools above are upgrades: use each one when it's connected. When one isn't, use the fallback below and keep going. Never stop to ask the user to install something.

| Upgrade | Fallback when it's not connected |
|---------|----------------------------------|
| Perplexity | WebSearch. Run 2-3 focused searches in place of one Perplexity question, and read the top results with WebFetch when the snippet isn't enough. |
| Firecrawl (scrape/search) | WebFetch on the page URL. To find a URL, WebSearch with `site:` plus the name or address. |

Big sites (Redfin, Zillow, Yelp, Google Maps) often block WebFetch. When a page is blocked, try another source, use the facts shown in search result snippets, and mark those fields **(unverified)**. If you still can't get a fact, ask the user for it in one line and continue with the rest.

When any fallback was used, end the output with one line naming the data that Perplexity or Firecrawl would have made deeper, and point to the README's "Optional upgrades" section.

---

## WHAT THIS SKILL DOES

- Takes your entire pipeline (3, 10, or 50 leads/estimates) and ranks them by close probability
- Scores each job across 4 dimensions using the **HEAT Score** (0-20)
- Classifies into 4 priority buckets: **Emergency / Hot / Warm / Cold**
- Identifies your **TOP 3 jobs to close this week**
- Flags stale estimates, expiring quotes, seasonal risks, and pipeline problems
- Recommends the **ONE next action per job** that moves it forward
- Estimates **revenue at risk** from stale or expiring estimates
- Builds a **day-by-day action plan starting from TODAY**
- Calculates pipeline health metrics

## WHAT THIS SKILL DOES NOT DO

- Does not manage your pipeline for you (you update the data)
- Does not pull data from your CRM automatically
- Does not guarantee which jobs will close — it's a prioritization framework, not a crystal ball

---

## SKILL CHAIN INTEGRATION

Job Stacker is Skill #4 in the chain. If previous skills ran on a lead, USE THAT DATA.

| If This Skill Was Run | Data Available | How to Use It |
|-----------------------|---------------|---------------|
| Lead Recon | Property data, system age, lead classification | Pre-populates job details, uses lead bucket for scoring |
| Quote Builder | 3-tier estimate, rebates, financing, anchor tier | Use for job value scoring. Know which tier was presented. |
| Sales Coach | Customer type, follow-up history, objection status | Use for readiness scoring. Know where the conversation stands. |

```
IF Lead Recon was run → Use its lead classification for initial HEAT scoring
IF Quote Builder was run → Use the anchored tier for job value, know the pricing
IF Sales Coach was run → Use its customer type + follow-up status for readiness
IF no previous skills were run → Score with available data, note gaps
```

---

## INPUTS NEEDED

| Input | Required | Example |
|-------|----------|---------|
| Open estimates / leads | Yes | See format below |
| Your goal this month | Helpful | "Need to close $40K in revenue" or "Close 5 jobs" |
| Hours available this week | Helpful | "I can do 30 hours of sales this week" |
| Previous skill data | Helpful | "I already ran Quote Builder on Lead #1" |

**Job format (per job):**
```
Customer: Sarah M.
Address: 3847 Oakwood Dr, Memphis TN 38128
Job type: Replacement / Repair / Maintenance plan / Tune-up
Estimate: $9,200 (Better tier quoted)
Lead source: Google / LSA / Angi / Referral / Repeat customer
Urgency: System down / Aging / Shopping / Planning
Last contact: 3 days ago — "let me look it over"
Days in pipeline: 5
Notes: Getting 2 other quotes. Quote shopper.
```

Provide as much or as little as you have. More data = better ranking.

---

## FRAMEWORK: The HEAT Score

Each job gets a score from 0-20 across 4 dimensions (0-5 each).

### HOT (Urgency) — 0 to 5

| Urgency Signal | Score |
|---------------|-------|
| System is down / no heat / no AC / safety issue | 5 |
| System struggling, customer uncomfortable | 4 |
| System aging, customer actively getting quotes | 3 |
| Customer wants to replace "sometime" / exploring | 2 |
| Maintenance / tune-up only | 1 |
| Unknown urgency | 2 (neutral) |

### EQUITY (Job Value) — 0 to 5

| Estimated Revenue | Score |
|------------------|-------|
| $10,000+ replacement | 5 |
| $7,000-$9,999 replacement | 4 |
| $4,000-$6,999 replacement or major repair | 3 |
| $1,000-$3,999 repair | 2 |
| Under $1,000 (tune-up, minor repair, maintenance plan) | 1 |

### APPETITE (Customer Readiness) — 0 to 5

| Customer Signal | Score |
|----------------|-------|
| Verbal yes / ready to schedule / "let's do it" | 5 |
| Asking about financing, scheduling, or next steps | 4 |
| Engaged, asking good questions, responding quickly | 3 |
| Comparing quotes, slow responses, "thinking about it" | 2 |
| Cold lead, no engagement, "not now" | 1 |
| New lead, haven't spoken yet | 2 (neutral) |

### TIMING (Speed to Close) — 0 to 5

| Timeline | Score |
|----------|-------|
| Can close today / this weekend | 5 |
| Can close within 7 days | 4 |
| Can close within 14 days | 3 |
| 2-4 weeks | 2 |
| 30+ days or no clear timeline | 1 |

### HEAT Score Calculation

```
HEAT Score = HOT + EQUITY + APPETITE + TIMING
Maximum: 20 points
```

### Score → Priority Bucket

| HEAT Score | Bucket | Action |
|-----------|--------|--------|
| 16-20 | **EMERGENCY** | Drop everything. Close this today/tomorrow. |
| 11-15 | **HOT** | Daily attention. Active follow-up. |
| 6-10 | **WARM** | Scheduled follow-up. Weekly touchpoints. |
| 0-5 | **COLD** | Monthly drip or remove. Don't spend time here. |

---

## PIPELINE HEALTH FLAGS

After scoring all jobs, flag these conditions:

```
🔥 EMERGENCY:       System-down lead with no response from you in 4+ hours
⚠️ EXPIRING:        Estimate sent 14+ days ago with no follow-up
⚠️ STALE:           No contact in 7+ days on active lead
⚠️ SEASONAL RISK:   Heating estimate sent in spring (customer may wait until fall)
⚠️ QUOTE SHOPPER:   Customer mentioned getting other estimates
⚠️ NO FOLLOW-UP:    Estimate sent with zero follow-up touches
⚠️ MAINTENANCE OPP: Repair customer not pitched on maintenance plan
⚠️ TOP HEAVY:       Too many big replacements, not enough quick wins
⚠️ PIPELINE EMPTY:  Fewer than 5 active leads
⚠️ DEAD WEIGHT:     Multiple leads scoring 0-5 clogging the pipeline
⚠️ NO REVIEWS:      Completed jobs in last 30 days with no review request sent
💰 REVENUE AT RISK:  Total value of estimates going stale or expiring
```

---

## TOOL ROUTING

| Data Needed | Tool | Query |
|-------------|------|-------|
| Seasonal demand context | Perplexity | "Current HVAC demand in [city] [state] — is this peak season for AC or heating? Average wait times for installation appointments." |
| Local market competitiveness | Perplexity | "How competitive is the HVAC market in [city]? Average number of contractors, typical close rates, common pricing for [job type]." |
| Weather driving demand | Perplexity | "Current and 2-week weather forecast for [city] [state]. Any extreme heat or cold driving HVAC demand?" |

### Parallel Execution

**Batch 1 — Perplexity enrichment (if seasonal/market context needed):**
- One query for seasonal demand + weather context for the metro area

**Batch 2 — Score all jobs with available data**

**Batch 3 — Build ranked pipeline, flags, and weekly schedule**

---

## DECISION LOGIC

```
IF all jobs score under 6 →
  Pipeline is cold. Say it directly: "None of these are likely to close this week.
  Spend 80% of your time on lead generation — you need more at-bats."

IF 1-2 jobs score 16+ →
  These are the ONLY priority. Everything else can wait.

IF 3+ jobs score 11+ →
  Contractor needs to focus. Recommend top 3 only — the rest get scheduled follow-ups.

IF a job has been in pipeline 21+ days with no progress →
  Flag for one final re-engagement attempt or removal.

IF emergency lead has no response in 4+ hours →
  FLAG IMMEDIATELY. This lead is probably lost.

IF estimate sent with no follow-up →
  This is the #1 problem. Surface it prominently.

IF repair completed but no maintenance plan pitched →
  Lost recurring revenue. Flag it.

IF seasonal risk (heating estimate in spring, AC estimate in fall) →
  Note: "Customer may wait. Set a reminder for [season] to re-engage."

IF pipeline has fewer than 5 active jobs →
  "You need more leads. At a 40% close rate, 5 active estimates = 2 closed jobs.
  Below 5, you're gambling on every single one."

DEFAULT → Rank by HEAT score, present top 3, recommend one action per job.
```

---

## CONSTRAINTS

- [ ] Never rank more than 3 jobs as "top priority" — the whole point is focus
- [ ] Always include the ONE next action per job
- [ ] Flag jobs that should be dropped or moved to drip — contractors hold dead leads too long
- [ ] If a job is emergency (system down), it's always #1 regardless of score
- [ ] Present the full ranked list but make the top 3 visually obvious
- [ ] If data is missing, score it neutral (2-3) and note the gap
- [ ] Build the weekly schedule starting from TODAY — not a generic Monday
- [ ] Include total pipeline value and revenue at risk
- [ ] If pipeline has <5 jobs, lead gen warning must be prominent

---

## COMPLETE EXAMPLE

A full worked example of this skill's output is in `examples.md` in this skill's folder. The OUTPUT FORMAT section in this file is enough for a normal run. Read `examples.md` only if you are unsure how detailed a section should be or how it should look. Never copy its facts.

---

## OUTPUT FORMAT

Deliver pipeline analysis as:
1. **Ranked pipeline table** — all jobs with HEAT scores + bucket
2. **Top 3 deep dive** — numbers, close probability, and ONE action per job
3. **Other jobs** — brief status + action for non-priority jobs
4. **Pipeline health** — all applicable flags + metrics + revenue at risk
5. **Weekly schedule** — day-by-day action plan starting from TODAY

---

## WITH THE RANKGRID PLATFORM

> This skill works standalone — paste your pipeline and get a ranked action plan. But if you're running the RankGrid platform, your pipeline loads automatically. Just say "stack my jobs" and it reads live data — open estimates, lead sources, last contact dates, follow-up status — all without typing a thing. Pipeline health flags update in real time.
>
> Want this connected to a CRM with automated follow-up? That's what the RankGrid platform does: https://rankgrid.ai?utm_source=github&utm_medium=claude-skills&utm_content=hvac-job-stacker

---

## QUALITY CHECKLIST

Before delivering, verify:
- [ ] Are HEAT scores calculated correctly across all 4 dimensions?
- [ ] Are the top 3 clearly identified with specific next actions?
- [ ] Is each action specific enough to execute? (Not "follow up" — WHO, WHAT, HOW)
- [ ] Are stale/expiring/emergency flags prominently displayed?
- [ ] Is there a revenue at risk calculation?
- [ ] If pipeline has <5 jobs, is the lead gen warning prominent?
- [ ] Does the weekly schedule start from TODAY?
- [ ] Is the schedule realistic for the contractor's available hours?
- [ ] Are maintenance plan opportunities flagged?
- [ ] Are dead leads honestly identified?
- [ ] If previous skills were run on any job, is that data being used?
- [ ] Would a contractor open this and immediately know what to do today?

---

## KNOWN LIMITATIONS

| Limitation | Workaround |
|-----------|------------|
| Can't auto-pull pipeline from CRM | User provides jobs manually |
| Seasonal context requires Perplexity | Without it, use general seasonal knowledge (summer = AC peak, winter = heating peak) |
| Close probability is estimated | Based on customer type patterns, not individual prediction |
| Schedule assumes weekday work | Adjust if contractor says otherwise (many HVAC contractors work Saturdays) |
| Can't track if follow-ups were actually sent | Contractor needs to confirm what they've done. The RankGrid platform tracks this. |
