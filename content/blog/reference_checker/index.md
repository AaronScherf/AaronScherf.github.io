---
title: "My AI Said Every Source Was Verified. It Wasn't."
summary: "AI assistants can attach the wrong link to a real-sounding source, then tell you it checked out. Here is the small reference checker I built into my AI workflow, and how its first live test went."
date: 2026-12-04
draft: true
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

I asked Gemini to write four research notes checking whether some of my PhD research ideas had been tried before. Every reference came back tagged `[VERIFIED]`. When I had Claude look up the 38 links in those notes, only 13 led to the paper being cited. Another 13 led to a different paper, and 12 led nowhere.

<!--more-->

Asking Gemini to fix them helped, but not enough. It corrected about 30 references, introduced some new errors, and reported that every link now matched. That was the lesson: an assistant saying it checked something is not a check. So I built one that doesn't depend on the assistant's word, with Claude helping me design and review it and Codex writing and testing the code.

## This isn't only an academic problem

If you use AI for knowledge work, you have probably seen it produce a tidy list of sources. Imagine one of them supporting a sentence in a policy memo, a grant proposal, or a briefing for a government client. The author names look familiar, the title sounds right, and there is a link. Few readers will click it, and fewer will notice if it opens a different study.

Many research publications have a DOI (Digital Object Identifier): a permanent ID, usually written as a link beginning `https://doi.org/`. A DOI feels like proof, but it only identifies one record. An AI can pair a real title with another paper's DOI, or invent a DOI that was never registered. A link that works can still be the wrong link.

## Don't let the writer grade the work

The reference checker is a small program that compares what a document *says* it cites with what public registries, the databases that issue and describe these IDs, have on record. For each citation it asks:

- Does this DOI (or arXiv ID, used for research preprints) exist?
- Do the authors, year and title on record match the ones in the document?
- If the title doesn't match, can a paper with that title be found at all?

The detailed results come down to three outcomes:

| Outcome | What it means | What happens |
|---|---|---|
| **It matches** | The ID points to the work as cited | It passes |
| **It's broken** | The ID doesn't exist, points elsewhere, or the title is made up | The assistant has to fix it |
| **Not sure** | Something is close but doesn't settle it, or a lookup failed | A person decides, or it is retried |

One rule came out of trial and error: **the writer has to supply the title.** For a while, matching authors and year felt like enough. It wasn't, because the same authors can publish several papers in a year. And an assistant must not copy the title from whatever its DOI opens, since that would make a wrong link look perfect. It has to find the paper it meant by title and authors, then take the DOI from that record.

The checker sends citation details, such as IDs, titles and author names, to public scholarly databases. It does not upload your document to them.

## Building it into an AI workflow

The checker is a Python script, which in practical terms means your assistant has to be able to open files on your computer and run programs there. Coding agents such as Claude Code, Codex or Gemini's Antigravity can do that, even if the files you're working on are ordinary documents and not code. A typical chat app on a website or phone, where the work happens on the company's servers, can't plug it into your own files this way.

Most of these agents read a plain-text instruction file before they start work (with names like `CLAUDE.md`, `AGENTS.md` or `GEMINI.md`). Adding the checker is mostly a matter of writing the rules down there:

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

Run the command from the `ai-sandbox/academic-rag-model` folder of the project. It reads Markdown, a simple plain-text document format. You can find the code and setup notes in my [public repository](https://github.com/AaronScherf/academic-workspace/tree/main/ai-sandbox/academic-rag-model/reference_checker).

It reads any line that contains a DOI, whether the citation sits in a reference list, a table or an ordinary sentence. That matters: while this post was being drafted, we found that the first version skipped ordinary sentences, so a made-up DOI written mid-paragraph sailed through. The command above prints how many DOIs it could not match to a citation, so a clean-looking result is not silently incomplete.

Instructions alone can be ignored or half-followed, so my own setup has layers:

1. **Instruct.** The rules above go in the agent's instruction file.
2. **Check.** The agent runs the checker and fixes what it reports.
3. **Decide.** Anything unclear goes into a review queue, shown to me as a simple page where I compare the citation with the registry record and choose.
4. **Block.** Before research notes or pages on this website can be added to the published or shared copy, a second automated check runs. If a reference is still broken or undecided, the change is refused.

![Four steps from left to right: Instruct (write the rules), Check (compare with records), Decide (a person settles doubts), Block (open problems stop publishing). An arrow leads from Check back to Instruct, labelled Fix and recheck. A note below reads: Checks identity, not whether the claim is true.](workflow.png "Illustration: the four layers, from written rules to a gate that refuses publication while problems remain open.")

You don't need all four to benefit. The first two are a few lines of text and one command, and that basic check needs only Python. The last two take more of the project's setup, and the review page I use runs on Claude. The review queue and the block are what stop me from skipping the check when I'm in a hurry.

## The first live test

In December I gave the finished workflow a realistic job. I handed Gemini some scattered notes from a research talk and asked it to pull them together and find related articles. It returned a synthesis with 16 DOIs, ran the checker, and reported all 16 as confirmed.

I had Claude check that report independently. The 16 DOIs held up: the titles and authors matched the registry records. Compared with where I started, that is a big change.

The descriptions of those papers were another story. Claude compared what the synthesis said about each one with the paper's public abstract (and the full text for some):

| Paper descriptions | Count |
|---|---|
| Consistent with what could be checked | 8 |
| Overstated | 4 |
| Wrong | 4 |

Here is one of the wrong ones, from this paper:

- [Björkegren, Blumenstock and Knight (2025). What Do Policies Value?](https://doi.org/10.1093/restud/rdaf089)

The synthesis described its targeting rules as being like those in Nigeria or Kenya. The paper's own abstract says it analyzes Mexico's PROGRESA anti-poverty programme. The link was right, the title was right, and the summary was not.

Several of the errors had a pattern: they nudged papers toward the topics in my own notes, making them look more relevant to me than they were. I've seen that tendency in Gemini before, though one test can't show what causes it. I wrote about a related echo chamber in [my post on taking a research idea to a presentation](/blog/ai_idea_to_talk/).

I made two changes afterward. The checker now states in its report that it checks identity only, not descriptions or claims. And I rewrote my instructions so that Gemini must keep "what the paper says," with a quote, apart from "how it might connect to your work," with "no direct connection" as an acceptable answer. I haven't retested those new instructions yet, so I can't tell you they work.

This was also one document on one day. Author names mentioned without a DOI weren't checked at all.

## A note for researchers

If you use agents for literature discovery, keep identity and support as separate steps. Registry matching is cheap and mechanical. Whether a paper supports a sentence still takes reading.

Even correct records have wrinkles. The paper above appeared online in 2025, but its journal volume is dated 2026 in print. A citation that pairs the online year with that volume mixes the two, and the checker now points this out without blocking anything. It does not compare every volume or page number, and it counts ordinary web links without checking them.

## What you can do today

If you mostly use a chat app, you can run the core check by hand on the sources that matter:

1. Open each link. Don't judge it by how it looks.
2. Match the title and authors on the page with what the AI told you.
3. Read the part of the source that is supposed to support the claim.
4. Treat "I verified this" from the assistant as a promise to check, not a result.

If your assistant can work with files on your computer, try adding the rules above and the checker. It takes the repetitive part off your plate so your attention can go to the third step, which no script of mine does yet.

How do you check the sources your AI tools give you? And have you caught one that looked right until you opened it?
