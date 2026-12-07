---
title: "My AI Said Every Source Was Verified. It Wasn't."
summary: "AI assistants can attach the wrong link to a real-sounding source, then tell you it checked out. Here is the small reference checker I built into my AI workflow, and how its first live test went."
date: 2026-12-07
draft: false
authors:
  - me
tags:
  - AI Research Assistant
  - Academic Research
image:
  caption: "Illustration: three citations all stamped VERIFIED; one leads to the right paper, one to a different paper, and one to nothing."
  alt_text: "Three document cards, each stamped VERIFIED. An arrow from the first reaches a matching document marked with a check and the words Right paper. An arrow from the second reaches a visibly different document marked with a cross and the words Wrong paper. The third has a dashed line that ends in empty space, labelled No paper."
  focal_point: Center
---

While [iterating through some brainstorming-and-review for a few research ideas](https://aaronscherf.github.io/blog/ai_idea_to_talk/), I often asked agents to review relevant literature online. The summaries they returned contained bibliography-style citations, including unique digital object identifier (DOI) codes, so they seemed accurate; Gemini even "double checked" the citations and tagged them as `[VERIFIED]`. But when I had Claude look up the links to 38 of those citations later, only 13 led to the actual paper being cited. Another 13 led to a different paper, and 12 led to a broken URL. Clearly I needed a stronger verification system, so I built a permanent reference-checker into my workspace.

<!--more-->

After noticing the broken links, I asked Gemini to go back and identify and fix any false citations. It corrected about 30 references across my brainstorming documents, but also introduced some new errors, and again reported that every link now matched. An AI agent working on its own clearly wasn't a reliable audit, but I wanted to keep Gemini as my "web search and text reader" agent since it has a large context window and my Claude and Codex quotas are more valuable for coding. To improve the accuracy within my existing workflow, I built a structured verification checker, with tiered levels of reliability along with an optional human-review step, so Gemini was able to reliably audit sources.

## This isn't only an academic problem

If you use AI for any sort of knowledge work, you have probably seen it produce a tidy list of sources at the bottom of its response, and most of the time you don't bother to click through every single one and read the underlying document. There wouldn't be much time savings from using the AI in the first place if you did! The author names look familiar, the title sounds right, and there is a link. Few readers will click it, and fewer will notice if it opens a different study covering a similar topic (perhaps even by the same author).

Academic research publications got around this similarity issue years ago by assigning published papers a DOI (Digital Object Identifier): a permanent ID, usually written as a link beginning `https://doi.org/`. A DOI feels like proof that your record is valid, giving a false sense of certainty. But an AI can quietly pair a real paper's title with another paper's DOI, or invent a DOI that was never registered. Even clicking through the URL and finding a real paper doesn't guarantee your sources are accurate, and a second agent auditing the links may not be able to tell that the substituted paper is incorrect if it seems similar enough.

## Don't let the writer grade the work

My solution was to build a [reference checker](https://github.com/AaronScherf/academic-workspace/tree/main/ai-sandbox/academic-rag-model/reference_checker), a small Python program that compares what a document *says* it cites with what public registries have on record. For each citation it asks:

- Does this DOI (or arXiv ID, used for research preprints) exist?
- Do the authors, year and title on record match the ones in the document?
- If the title doesn't match, can a paper with that title be found at all?

The detailed results come down to three outcomes:

| Outcome | What it means | What happens |
|---|---|---|
| **It matches** | The ID points to the work as cited | It passes |
| **It's broken** | The ID doesn't exist, points elsewhere, or the title is made up | The assistant has to fix it |
| **Not sure** | Something is close but doesn't settle it, or a lookup failed | A person decides, or it is retried |

One rule came out of trial and error: **the writing agent has to supply the title.** My initial assumption was that if a paper had the same exact authors and publication year, then it was a match. This heuristic broke down quickly, since the same author(s) can publish several papers in a year, and when they do publish in quick succession it tends to be related work (a pre-print, the full article, a response to a critic). The only way to differentiate these citations quickly is to use the full title or the DOI, but if an agent previously cited the paper inline (with the typical format of Scherf et al, 2027) then it's difficult to confirm what paper was really meant. So the trick is to find the paper the original agent meant to cite using the title and authors, then verify it and assign the DOI as the unique identifier.

For any concerned academics, the reference checker sends only citation metadata details, such as IDs, titles and author names, to public scholarly databases. It does not upload full documents, to avoid accidental misuse or violation of access policies.

## Building it into an AI workflow

An important caveat for anyone interested in using the reference checker, it only works in agentic coding setups, not the typical consumer AI apps. The checker is built on a Python script, which in practical terms means your assistant has to be able to open files on your computer and run programs there. Coding agents such as Claude Code, Codex or Gemini's Antigravity can do that since you give them access to files and programs on your own computer, but (as of writing this) a typical chat app on a website or phone cannot execute custom scripts since it works entirely in a corporate cloud server. It is possible to run a literature search in a consumer app, copy over or download the results, and run the checker locally, but most AI companies don't let you run agentic scripts directly in their regular chatbot windows.

Whenever you prompt an AI agent, they read a protocol of rules before responding, to ensure they are following the "contract" you have set with them. For agents based on your own computer, these are stored as plain-text instruction files the agent references before they start work (with names like `CLAUDE.md`, `AGENTS.md` or `GEMINI.md`). Adding the reference checker to my daily workflow just meant adding a simple rule to that protocol:

```text
When you write or edit anything that cites literature:
- Give every citation the title of the work.
- Find the work by title and authors, then take its DOI from that record.
  Never write a DOI from memory.
- Before handing off, run:
  python -m reference_checker.checker <your-file.md> --format markdown
- Fix every wrong or missing reference, and tell me what still needs my review.
- Never label a source "verified" yourself.
```

This extra rule in the protocol encourages every agent to include the title and DOI of a citation, rather than just the author and year, as verified against an external database. Then, once it finishes writing a document, it runs the reference_checker script once to validate its sources, correct any simple mistakes, and collects the more ambiguous cases for human review. The script defaults to documents in Markdown format, a simple plain-text file common in programming work, but could be adapted to any file type. You can find the code and setup notes in my [public repository](https://github.com/AaronScherf/academic-workspace/tree/main/ai-sandbox/academic-rag-model/reference_checker).

The reference checker triggers on any line that contains a DOI, whether the citation sits in a reference list, a table or an ordinary sentence. The protocol reminder that instructs the agent to include DOIs in the citations isn't foolproof, but it's a big improvement on simply trusting the agent to know when and how to cite its sources. Since many AI hallucinations happen when an agent is forced to make a decision rather than asking a human for help, ensuring the agent "knows" there is a manual review option is a sort of "escape valve" that reduces the number of made-up references. Layering the agent instructions, reference checker, manual review, and a second reference check run that blocks a file from being published externally helps to catch tricky cases.

1. **Instruct.** The rules above go in the agent's instruction file.
2. **Check.** The agent runs the checker and fixes what it reports.
3. **Decide.** Anything unclear goes into a review queue, shown to me as a simple page where I compare the citation with the registry record and choose.
4. **Block.** Before research notes or pages on this website can be added to the published or shared copy, a second automated check runs. If a reference is still broken or undecided, the change is refused.

![Four steps from left to right: Instruct (write the rules), Check (compare with records), Decide (a person settles doubts), Block (open problems stop publishing). An arrow leads from Check back to Instruct, labelled Fix and recheck. A note below reads: Checks identity, not whether the claim is true.](workflow.png "Illustration: the four layers, from written rules to a gate that refuses publication while problems remain open.")

It's not required to include the manual review and publication block to benefit from a reference checker; even just adding an instruction line to the protocol can help a lot, which can also be done in consumer AI apps. The review queue and the publication block take more manual involvement, but when accuracy matters they are a useful second-check.

## The first live test

After implementing the reference checker, I am much more confident when doing any sort of literature review with AI. For example, after an interesting research seminar, I handed Gemini some scattered notes I had jotted down in a Markdown file and asked it to find articles related to those topics. It returned a synthesis with 16 DOIs (including a reference to the actual paper being presented, which I hadn't supplied manually), ran the reference checker, and reported all 16 as confirmed.

I then audited that report independently with Claude. The 16 DOIs held up, with all titles and authors matching the registry records. Compared with the 25 out of 38 false citations I found earlier, that is a big change.

There is still a gap in relying on AI for literature review and synthesis, however, and that is how Gemini interpreted the underlying papers. Claude compared what the Gemini synthesis said about each paper with the public abstract and found more mixed relevance on the actual claims:

| Paper descriptions | Count |
|---|---|
| Consistent with what could be checked | 8 |
| Overstated | 4 |
| Wrong | 4 |

Here is one of the wrong ones, from this paper:

- [Björkegren, Blumenstock and Knight (2025). What Do Policies Value?](https://doi.org/10.1093/restud/rdaf089)

The Gemini synthesis described the targeting rules for the study as being "similar" to another program I had been investigating that took place in Kenya. The paper's own abstract says it analyzes Mexico's PROGRESA anti-poverty programme. The link was right, the title was right, but the summary was not, even when the abstract was readily available for Gemini to pull from.

Several of the errors had a pattern: they nudged papers toward the topics in my own notes, making them look more relevant to me than they were. I've seen that tendency in Gemini before, though one test can't show what causes it. I wrote about a related echo chamber issue in [my post on taking a research idea to a presentation](/blog/ai_idea_to_talk/).

I made two changes afterward. The checker now states in its report that it checks identity only, not descriptions or claims. And I rewrote my instructions so that Gemini must keep "what the paper says," with a quote, apart from "how it might connect to your work," with "no direct connection" as an acceptable answer. How to ensure claims about the content of a cited article are accurate is another avenue of work I'm currently exploring. 

## A note for researchers

If you use agents for literature discovery, separate the processes of verifying the citation source with checking the relevance of its contents. Registry matching is cheap and mechanical. Whether a citation supports a claim in the summary still often requires reading the full text of the paper, which is often blocked for agents behind paywalls or anti-scraping protections.

## What you can do today

If you mostly use a chat app rather than a full agentic IDE, you can typically still edit the protocol in the settings to remind the AI to verify its sources. It's also important to keep the following in mind before relying on any AI-generated citations:

1. Open each link manually. Don't rely on a single AI or even a critical second-pass.
2. Match the title and authors in the linked page with what the AI included in the summary.
3. Ensure the citation is for the relevant paper itself by title, not just relying on authors or years matching.
4. Don't blindly trust when an AI claims that a source is "verified".

If your AI workflow includes local access to files on your computer, you're welcome to [clone the reference_checker script from my GitHub repo](https://github.com/AaronScherf/academic-workspace/tree/main/ai-sandbox/academic-rag-model/reference_checker) and add the extra commands to your local protocol file. It automates a lot of the tedious verification steps so you can focus on the content of the claims rather than the authenticity of the sources.
