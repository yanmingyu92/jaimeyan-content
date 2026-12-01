---
title: "HARMONi-3 vs the Trial FDA Rejected: What Changed, What Didn't"
date: 2026-11-30
description: "Two weeks after an FDA complete response letter, ivonescimab beat pembrolizumab in HARMONi-3. Three design changes answer the letter. Overall survival is still open."
tags: ["biotech", "oncology", "clinical-trials", "fda", "trial-design"]
kind: market
canonicalPath: /blog/ivonescimab-harmoni-3-fda-bar-2026.html
draft: false
---

On November 15, Summit announced that the FDA had issued a complete response letter (CRL) for ivonescimab, the PD-1/VEGF bispecific antibody it licenses from Akeso. Fifteen days later the same drug beat pembrolizumab (Keytruda) head-to-head. In the squamous cohort of HARMONi-3, ivonescimab plus chemotherapy improved median progression-free survival by 4.0 months over pembrolizumab plus chemotherapy, with a hazard ratio of 0.70, in first-line metastatic non-small cell lung cancer, per [Summit's November 30 release](https://www.sec.gov/Archives/edgar/data/1599298/000159929826000097/a2026_prx1130xharmoni-3s.htm).

The headline is the win. The more useful reading is the diff: what separates this trial from the one the FDA turned down, and what stayed the same.

> **TL;DR** — HARMONi-3 changes three things about the rejected HARMONi trial: the comparator (standard of care instead of placebo), the population (multiregional instead of 93% of PFS events from patients enrolled in China), and the setting (first line instead of post-TKI). It does not change the fourth: overall survival is not statistically significant on anything reported so far. Serious treatment-related adverse events are also higher on the ivonescimab arm, 30.6% vs 23.1%.

This post is a trial-design reading, written from the statistics side of the table. It is not a forecast of what the FDA will do, and it is not investment advice. Ivonescimab is not approved in the United States. For the earlier chapter of this program, see our [September post on ivonescimab's overall survival readout](/blog/summit-ivonescimab-os-2026.html).

## The two trials, side by side

Every number in the table below comes from a primary source: the FDA's published letter, Summit's releases filed with the SEC, or the trial registry. Where a figure was not found in those sources, the cell says so rather than borrowing one from elsewhere.

| Design element | HARMONi (rejected) | HARMONi-3 (squamous cohort) |
|---|---|---|
| Comparator | Placebo + chemotherapy | Pembrolizumab + chemotherapy |
| Population and regional mix | 93% of PFS events (257 of 275) from patients enrolled in China | Multiregional: North America, Europe, Asia |
| N | 438 | About 1,600 overall; 603 in the squamous cohort |
| Line of therapy | After a third-generation EGFR-TKI (later line) | First-line metastatic NSCLC |
| PFS result | Statistically significant; the FDA called the median gain "modest" | Median +4.0 months; HR 0.70; statistically significant |
| OS result | HR 0.79; p=0.057; not significant | No number given; "favorable trend" at interim |
| Serious TRAE rate | not reported | 30.6% vs 23.1% |

*Table 1: HARMONi vs HARMONi-3 on the seven design and result elements that matter for a US filing. Sources: the [FDA complete response letter](https://download.open.fda.gov/crl/CRL_BLA761524_20261113.pdf), Summit's [July 22](https://www.sec.gov/Archives/edgar/data/1599298/000159929826000058/a2026_prx0722xharmonidat.htm) and [November 30](https://www.sec.gov/Archives/edgar/data/1599298/000159929826000097/a2026_prx1130xharmoni-3s.htm) releases, and [NCT05899608](https://clinicaltrials.gov/study/NCT05899608). "not reported" means the figure was not found in these sources, not that it does not exist. The serious TRAE rates are listed ivonescimab arm first.*

Three rows changed in the direction the letter points. One row did not move. One row is a cost that travels with the drug.

## Change 1: the comparator

HARMONi compared ivonescimab plus chemotherapy with placebo plus chemotherapy. A win against placebo answers one question: does the drug do anything. It says nothing about whether the drug should displace what physicians already use. The FDA's letter makes the same point in its own terms, describing the PFS gain as modest "in the context of an add-on to chemotherapy".

HARMONi-3 compares against pembrolizumab plus chemotherapy, which Summit's release calls the current standard of care. That is a different class of claim. A win there says the regimen can take the incumbent's place, at least on the endpoint tested.

For a programmer or statistician, this is the difference between an add-on design and an active-control superiority design. The second is harder to win, needs more patients, and is far more persuasive when it does win. Summit describes HARMONi-3 as the first successful global Phase III study of a PD-1 x VEGF bispecific antibody against a standard-of-care PD-1-based regimen in any tumor type. That is the company's claim, not an independent one.

## Change 2: who was in the trial

HARMONi enrolled 438 patients. The first numbered deficiency in the [FDA's letter](https://download.open.fda.gov/crl/CRL_BLA761524_20261113.pdf) is that the applicability of the PFS endpoint to the US population "cannot be established as 93% of events (257 of 275 PFS events) occurred in patients enrolled in China". The letter adds that the trial was originally designed as a single-country trial and later modified to add North American and European sites.

The concern is not about data quality from any one country. It is about applicability: whether an effect estimated almost entirely in one region carries over to the US patient population and US medical practice.

HARMONi-3 is multiregional across North America, Europe and Asia, with about 1,600 patients in total and 603 in the squamous cohort. Summit reports that the PFS results were consistent between patients enrolled in Asia and in western countries. In a trial where one region supplies 93% of the events, the remaining subgroup is too small to say anything in either direction.

## Change 3: the setting

HARMONi was run in patients with EGFR-mutated disease previously treated with a third-generation EGFR-TKI, a later-line setting. HARMONi-3 is first-line metastatic NSCLC. That is where PD-1 inhibitors are used most, so it is where a head-to-head result against pembrolizumab carries the most weight. It is also a different indication from the one the letter covers.

The letter's recommendation was to submit results from "a new adequate and well-controlled multiregional clinical trial" showing a statistically significant and clinically meaningful improvement in OS, PFS or another endpoint that measures clinical benefit, "sufficient to outweigh the observed toxicity profile". It does not ask for a standard-of-care comparator in those words. HARMONi-3 was not designed in response to the letter; a study of this size was enrolling long before it. But on region and comparator it reads as an answer to it.

One statistical footnote on the PFS result. Summit ran an early interim PFS analysis in this cohort in the second quarter of 2026, and the independent data monitoring committee recommended that the study continue as planned, per the [Q3 2026 10-Q](https://www.sec.gov/Archives/edgar/data/1599298/000159929826000090/smmt-20260930.htm). The same filing says the interim carried "a meaningfully higher bar" because minimal alpha was spent on it. Continuing past an interim and then winning at the primary analysis is ordinary in a group-sequential design. It is not by itself a warning sign.

## What did not change: overall survival

This is the part of the diff with no lines in it.

```text
Trial        OS evidence reported                      Reading
HARMONi      HR 0.79 (95% CI 0.62-1.01), p = 0.057     not statistically significant
HARMONi-3    "favorable trend" at interim, no HR       not yet testable from what is public
```

*Listing 1: the overall survival evidence for each trial, as reported by Summit.*

In HARMONi, the primary OS analysis gave a hazard ratio of 0.79 with p=0.057. It missed narrowly, and the FDA treated a narrow miss as a miss. The letter's opening finding is that "substantial evidence of effectiveness is not established". Summit's own summary of the letter is that effectiveness was not established "in the absence of a statistically significant overall survival (OS) improvement".

HARMONi-3 has not yet given an OS number. OS is a dual primary endpoint alongside PFS, and the only public statement is this one, from [Summit's November 30 release](https://www.sec.gov/Archives/edgar/data/1599298/000159929826000097/a2026_prx1130xharmoni-3s.htm):

> "At the prespecified interim analysis of OS, ivonescimab plus chemotherapy showed a favorable trend compared to pembrolizumab plus chemotherapy. OS will continue to be followed for additional prespecified analysis."

A trend with no hazard ratio and no confidence interval cannot be evaluated, and readers should resist filling in the blank.

Two honest caveats cut the other way. This was an interim look, and OS takes longer to mature than PFS, especially in a first-line trial. And a trend that is favorable is better than one that is not. Neither caveat turns a trend into a result.

## Safety: the same cost as before

Serious treatment-related adverse events occurred in 30.6% of patients on the ivonescimab arm versus 23.1% on the pembrolizumab arm. That is a gap of 7.5 percentage points against a comparator that is itself an active immunotherapy regimen, not a placebo. Summit reported no new safety signals.

Toxicity was part of the rejection too. The FDA's letter says the modest PFS gain in HARMONi did not outweigh "additional toxicities, including serious immune-related toxicities and toxicities related to VEGF inhibition". When the benefit is a PFS gain and survival is unresolved, the extra serious toxicity is weighed against a benefit that is real but not yet complete.

## The bar, stated plainly

The letter does not set a three-part checklist, and it does not say OS is mandatory. Its recommendation names OS, PFS or another clinical-benefit endpoint. What it rejected was a specific combination: PFS events concentrated in one country, a modest PFS gain as an add-on, no significant OS, and added toxicity. Read against that, two same-day data points look like this.

| What the letter weighed | Ivonescimab (HARMONi-3 squamous) | Savolitinib + osimertinib (SAFFRON) |
|---|---|---|
| Multiregional trial | Yes: North America, Europe, Asia | Yes: 29 countries |
| Comparator | Pembrolizumab + chemotherapy | Platinum-based doublet chemotherapy |
| PFS | HR 0.70; median +4.0 months | HR 0.55; p<0.001 |
| OS | "Favorable trend" at interim; no number | HR 0.68; 95% CI 0.50-0.91; p=0.010 |

*Table 2: the letter's criteria against two data points announced on November 30, 2026. SAFFRON figures are from the [HUTCHMED release](https://www.hutch-med.com/saffron-us-fda-priority-review/); OS was a key secondary endpoint in that trial.*

On the same day as the HARMONi-3 readout, HUTCHMED announced that the FDA had accepted the application for savolitinib plus osimertinib and granted it Priority Review, based on the global Phase III SAFFRON trial. It is a different drug class and a different setting, but it shows the same bar from the other side: a multiregional trial with an OS hazard ratio of 0.68 moved quickly.

For China-originated drugs, the inference is direct. The route of filing in the US on data drawn mostly from one country looks closed. What replaces it is not a higher bar for Chinese sponsors. It is the same bar every sponsor faces, applied without a regional discount.

So the question for ivonescimab has shifted. HARMONi-3 answers the regional objection and the add-on objection. What it has not yet shown is a survival result, and Summit says only that it plans to discuss the data with regulators. Whether a 4.0-month PFS gain over an active comparator is enough without one is the open question.

## Key takeaways

- HARMONi-3's squamous cohort (603 patients) showed a median PFS gain of 4.0 months and HR 0.70 for ivonescimab plus chemotherapy over pembrolizumab plus chemotherapy in first-line metastatic NSCLC.
- Against the rejected HARMONi trial, three design elements changed: placebo comparator to standard of care, 93% of PFS events from one country to a three-continent trial, and later-line to first-line.
- Overall survival did not change category: HARMONi reported HR 0.79 with p=0.057, and HARMONi-3 has reported only a "favorable trend" at an interim analysis, with no number.
- Serious treatment-related adverse events were 30.6% vs 23.1%, a 7.5-point gap against an active comparator.
- The FDA's letter asked for a multiregional trial with a significant, clinically meaningful benefit that outweighs toxicity. It named OS, PFS or another clinical-benefit endpoint, so OS is not formally required, but it is the piece still missing.

## FAQ

### Did ivonescimab beat Keytruda in HARMONi-3?

On progression-free survival in the squamous cohort, yes: median PFS improved by 4.0 months with a hazard ratio of 0.70, statistically significant, for ivonescimab plus chemotherapy versus pembrolizumab plus chemotherapy. On overall survival, no number has been reported, only a "favorable trend" at a prespecified interim analysis.

### Why did the FDA reject ivonescimab the first time?

The complete response letter concerned the HARMONi trial in previously treated EGFR-mutated NSCLC. It cited four things: 93% of PFS events came from patients enrolled in China, the PFS gain was modest with no statistically significant OS improvement, the longer-follow-up analyses were post hoc and exploratory, and the gain did not outweigh the added toxicity.

### Is ivonescimab approved in the United States?

No. Summit announced the complete response letter on November 15, 2026, fifteen days before the HARMONi-3 readout. A positive trial result is evidence for a future review, not an approval.

### What should readers watch next?

Whether HARMONi-3's OS follow-up turns "favorable trend" into a statistically significant result with a reported hazard ratio and confidence interval. Summit says OS will be followed for an additional prespecified analysis.

## Sources

- [FDA complete response letter, BLA 761524 (signed November 13, 2026)](https://download.open.fda.gov/crl/CRL_BLA761524_20261113.pdf) — openFDA. The 93% figure, the four deficiencies and the recommendation.
- [Summit press release, November 15, 2026: update on the ivonescimab BLA](https://www.sec.gov/Archives/edgar/data/1599298/000159929826000092/ivonescimabcrlscenariopr.htm) — SEC EDGAR, 8-K exhibit. Announcement of the letter and HARMONi design.
- [Summit press release, November 30, 2026: HARMONi-3 squamous cohort topline](https://www.sec.gov/Archives/edgar/data/1599298/000159929826000097/a2026_prx1130xharmoni-3s.htm) — SEC EDGAR, 8-K exhibit. Design, about 1,600 patients, n=603, PFS, OS wording and safety rates.
- [Summit press release, July 22, 2026: updated HARMONi OS analysis](https://www.sec.gov/Archives/edgar/data/1599298/000159929826000058/a2026_prx0722xharmonidat.htm) — SEC EDGAR, 8-K exhibit. Primary OS HR 0.79 (95% CI 0.62-1.01; p=0.057) and arm sizes of 219 each.
- [Summit 10-Q, Q3 2026](https://www.sec.gov/Archives/edgar/data/1599298/000159929826000090/smmt-20260930.htm) — SEC EDGAR. The second-quarter interim PFS analysis in the HARMONi-3 squamous cohort.
- [NCT05899608](https://clinicaltrials.gov/study/NCT05899608) — ClinicalTrials.gov. HARMONi-3 registry record.
- [HUTCHMED release, November 30, 2026: Priority Review for savolitinib plus osimertinib](https://www.hutch-med.com/saffron-us-fda-priority-review/) — HUTCHMED. SAFFRON design and results.
- [Ivonescimab Clears OS vs Keytruda; the Hazard Ratio Waits for WCLC](/blog/summit-ivonescimab-os-2026.html) — earlier coverage of this program on this site.
