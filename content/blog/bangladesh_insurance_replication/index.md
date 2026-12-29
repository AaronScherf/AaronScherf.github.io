---
title: "Can ChatGPT Reconstruct the Results of a Crop Insurance Study?"
summary: "I asked ChatGPT to reconstruct selected results from a Bangladesh crop insurance study using the published article, its public supplement, and the deposited CSV."
date: 2026-12-13
draft: false
authors:
  - me
tags:
  - Academic Research
  - AI Research Assistant
image:
  caption: "Workflow and selected findings from a partial reconstruction using an OpenAI Codex agent. The dry-season rice yield comparison shows the adjusted effect of an insurance offer. Percentages use the published control-group mean, and ≈12% compares the two estimated effects."
  alt_text: "Workflow diagram showing Codex mapping fields in the deposited data to the published analysis, writing Python code, and comparing estimates. Human review addresses season labels and how to approximate baseline yield. Missing incentive amounts block estimates of how the size of the incentive mattered. The published and reconstructed dry-season rice yield effects are 113 and 127 kg per acre, or 5.5% and 6.1% above the control mean. The reconstructed effect is approximately 12% larger, with the same direction and significance category. Unadjusted production and insurance take-up estimates agree closely, and adjusted production estimates match in direction and significance category."
  focal_point: Center
---

How much of a crop insurance study could ChatGPT piece together from the published methods and the deposited data? For a study of index insurance in Bangladesh, I gave a Codex agent only the published article, its public supplement, and the deposited CSV. The authors’ Stata commands and a dictionary defining the CSV fields were unavailable. The agent wrote its own analysis code.

Several estimates agreed closely with the published results. The main treatment effects had the same direction and significance categories, though the magnitudes sometimes differed. The CSV showed who was offered insurance and who bought it, but it lacked the incentive amounts needed to estimate how the size of the offer mattered.

[Results in brief](https://github.com/AaronScherf/bangladesh-replication-public/blob/381f372dbcaa9a0cf3260605c60885395b5c22f4/results-in-brief.md)
---
<!--more-->

I use **reconstruction** to mean building the analysis from the paper, its supplement, and the original study data alone. **Reproduction** means running the authors’ code on their data. **Replication** means applying the same method to new data.

That distinction matters when a result differs. The World Bank’s DIME team documented problems that can arise when reviewers run authors’ code, including different software environments, unset random seeds, and published tables that differ from the code’s outputs. In the Bangladesh exercise, the uncertainty started with which fields and sample rules to use to implement the published methods. [How to Make Sure Your Research Paper is Reproducible? Evidence from 55 Papers](https://blogs.worldbank.org/en/impactevaluations/how-make-sure-your-research-paper-reproducible-evidence-55-papers-guest-blog-post)

Writing for the Center for Effective Global Action, Jo Weech describes how AI might help automate checks when researchers share their data and code. I wanted to see how much a coding agent could check when it had to build the analysis itself. [Research-grade AI: Move Fast, Break Science](https://cega.berkeley.edu/article/research-grade-ai-move-fast-break-science/)

The paper I used was [Ex ante and ex post effects of hybrid index insurance in Bangladesh](https://doi.org/10.1016/j.jdeveco.2018.09.003) by Ruth Vargas Hill and colleagues, a study of crop insurance for smallholder farmers. The study used randomized offers to examine insurance take-up and how agricultural decisions change when farmers can insure against risk. I focused on selected descriptive statistics and agricultural outcomes in the monsoon and dry seasons, along with supplementary estimates of how the offer affected insurance purchases.

I asked Codex, running GPT-6 Sol, to plan the reconstruction. Once I approved the plan, it wrote Python scripts to read the data, fit the models, and compare estimates with the published tables. The final adjusted models were run using GPT-6.2 Sol. I left the criteria for a successful reconstruction open to see how the agent would approach the work. It handled the computations well and came back to me frequently for decisions about how to interpret the source material.

## From the published table to the analysis file

The published tables tell a reader what was measured, but a label like “Dry Season Yield” does not tell you which CSV columns to use or how to combine them. With the Stata commands and field dictionary unavailable, I had to match the article and supplement to the available fields. Even the season required a judgment call in one supplementary table, where the heading and the table it referred to pointed to different seasons. Choosing whichever column gave the closest estimate would have made that agreement circular.

The published analysis first estimated how much an insurance offer changed the likelihood that a household would buy insurance. It then used the variation in purchases driven by the randomized offers to estimate how buying insurance affected outcomes such as rice yield. I also estimated the effect of the offer itself on those outcomes, with and without controls for conditions measured before the offers. I used the supplement to identify those controls and followed the paper in clustering standard errors by village to account for the fact that households in the same village can have related outcomes. The agent also tested the estimation code on made-up data.

## Which estimates came closest?

The unadjusted yield estimates and their clustered standard errors were close to the published results. Estimates of how the insurance offer affected purchases also generally agreed closely. The adjusted production estimates had the same directions and significance categories, with some differences in magnitude. The median coefficient discrepancy was about 1%, but the largest discrepancy was roughly 12%, occurring in dry-season rice yield. The paper estimated that being offered insurance increased rice yield by 113 kg per acre, a 5.5% increase relative to the group without an offer. The reconstructed estimate was 127 kg per acre, a 6.1% increase relative to the same published control group mean of 2,069 kg per acre.

The paper’s estimate was smaller, but both analyses pointed to the same conclusion about the direction of the effect. The 12% gap tells me how closely my reconstruction matched this estimate. A computational reproduction would answer a separate question about whether the authors’ code generates the published figure.

The CSV had harvest and cultivated area, which the agent used to approximate yield before the insurance offers. Some of the larger gaps appeared in models that used this approximation. The CSV also contained fewer households than the published agricultural samples, and some field definitions and estimation details remained uncertain. The comparison could show where the estimates differed, but it could not tell me how much each of these differences contributed.

For the incentive analysis, the available fields could take me only so far. The study’s insurance demand regressions in Table 3 and its estimates of how outcomes changed with incentive size require the amount assigned to each treated village. The CSV lacked those amounts. Inferring them from the published results would use the estimates being checked to invent an input, so the agent left those comparisons open. The lack of village names or coordinates also limited my ability to check local yield figures against an outside source.

The agent suggested asking the authors for the village-level incentive assignments. I stopped at what I could check with the materials in hand. If future agents are reconstructing hundreds or thousands of analyses, knowing which comparisons require a follow-up with the authors will matter as much as getting the scripts to run.

## Where I would give the agent more room

Codex came back to me for decisions far too often to call the reconstruction automated. Resolving inconsistent season labels and deciding whether the baseline yield approximation was defensible were worth the time because both choices could change what an estimate represented. Some questions about reading tables were more routine and could have been handled with clearer instructions. In another instance, a data check flagged a discrepancy in one season and delayed a model for the other. Next time I would have the agent pause only the models whose inputs the check calls into question.

For a more automated process, I would tell the agent which differences warrant investigation, when to stop, and which routine decisions it can make. I would also record the evidence for each variable mapping and model specification before looking at how closely the estimates match. When an input is uncertain, I would want the agent to show which results depend on it and what work can proceed. In a separate comparison of reconstruction workflows, I would track how often a human needs to intervene, how long it takes to get to an audited result, and whether an independent reviewer agrees about which discrepancies matter.

## What this changes for me

This was one exploratory reconstruction. It made me more cautious about reading a headline number as a verdict on the original research. A coefficient that differs in the last printed digit, an estimate that changes the interpretation, and a comparison blocked by a missing input tell me different things. I want to be able to trace each comparison from the published method to the available fields and see where the agent or I made a judgment call.

A field dictionary would have made those decisions easier to check. The authors’ code and the inputs it used would make a reproduction possible. For this exercise, the most useful thing Codex could give me was an account of what we could recover from the available materials, how we got there, and which questions were still open.

## Further details

The public reports describe the reconstruction and its limits.

- [Project overview](https://github.com/AaronScherf/bangladesh-replication-public/blob/381f372dbcaa9a0cf3260605c60885395b5c22f4/README.md)
- [Results in brief](https://github.com/AaronScherf/bangladesh-replication-public/blob/381f372dbcaa9a0cf3260605c60885395b5c22f4/results-in-brief.md)
- [Technical report](https://github.com/AaronScherf/bangladesh-replication-public/blob/381f372dbcaa9a0cf3260605c60885395b5c22f4/technical-report.md)
- [Process review](https://github.com/AaronScherf/bangladesh-replication-public/blob/381f372dbcaa9a0cf3260605c60885395b5c22f4/process-review.md)
