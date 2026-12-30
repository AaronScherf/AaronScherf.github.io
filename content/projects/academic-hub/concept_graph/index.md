---
title: "Concept Graph"
summary: "Explore two interactive maps that show how course ideas connect, what those connections depend on, and where to check them in the source material."
date: 2026-10-11
lastmod: 2026-12-30
draft: false
type: academic-hub-project
links:
  - type: site
    icon: hero/globe-alt
    label: Try the microeconomics graph
    url: https://aaronscherf.github.io/microecon-concept-graph/
  - type: site
    icon: hero/globe-alt
    label: Try the econometrics graph
    url: https://aaronscherf.github.io/econometrics-concept-graph-site/
  - type: site
    icon: brands/github
    label: Concept graph pipeline code
    url: https://github.com/AaronScherf/academic-workspace/tree/main/ai-sandbox/academic-rag-model/agent/concept_graph
tags:
  - Learning Tools
image:
  link: https://aaronscherf.github.io/microecon-concept-graph/
  link_label: Open the live microeconomics concept graph
  caption: "The interactive microeconomics concept graph, with a selected idea and its connections."
  alt_text: "An interactive map of microeconomics concepts connected by lines, with details for a selected concept."
  focal_point: Center
params:
  subproject:
    id: concept_graph
    package: agent/concept_graph
    code_paths:
      - ai-sandbox/academic-rag-model/agent/concept_graph
    readme_path: ai-sandbox/academic-rag-model/agent/concept_graph/README.md
    status_docs:
      - path: ai-sandbox/academic-rag-model/docs/status/agent/concept_graph/2026-10-09-concept-graph-core-status.md
        role: historical
        lifecycle_ids:
          - concept-graph-core
      - path: ai-sandbox/academic-rag-model/docs/status/agent/concept_graph/2026-10-10-concept-graph-pipeline-status.md
        role: historical
        lifecycle_ids:
          - concept-graph-pipeline
      - path: ai-sandbox/academic-rag-model/docs/status/agent/concept_graph/2026-10-14-concept-graph-proposals-status.md
        role: historical
        lifecycle_ids:
          - concept-graph-proposals
          - concept-graph-viewer
      - path: ai-sandbox/academic-rag-model/docs/status/agent/concept_graph/2026-10-15-concept-graph-status.md
        role: historical
        lifecycle_ids:
          - concept-graph-proposals
          - concept-graph-viewer
      - path: ai-sandbox/academic-rag-model/docs/status/agent/concept_graph/2026-10-21-econometrics-second-course-status.md
        role: current
        lifecycle_ids:
          - concept-graph-proposals
          - concept-graph-viewer
    members: []
---

When learning a new subject, we often focus more on the individual concepts rather than how they fit together. To help connect the dots, I built an interactive concept map based on my course notes. It lets me explore the relationships between topics in a spatial way, rather than just reviewing lecture slides or long-form notes. Each topic box is an idea from a course, while each connection explains how one idea relates to another. Some connections also spell out a condition that must be true before the relationship holds, to understand dependency relationships. The topic nodes and connections all reference directly the source material used to build it, to validate the information and in case I want to investigate further.

**Try the live maps:**

- [Explore the microeconomics concept graph](https://aaronscherf.github.io/microecon-concept-graph/) — follow 187 concepts and 360 connections across 16 sections of graduate microeconomic theory. Part B is now live, from the Edgeworth box and welfare theorems through public goods, externalities, and social choice.
- [Explore the econometrics concept graph](https://aaronscherf.github.io/econometrics-concept-graph-site/) — see how concepts, methods, and assumptions connect in a graduate econometrics course.

In the microeconomics map, choose **Part 2** in the **Part** filter to explore Part B. Directly connected ideas from Part 1 stay visible for context. Select a section heading to read its summary. Try starting with a welfare theorem and following its connections back to the definitions and assumptions it needs. Select a connection to see what it claims, the condition that makes it hold when one is needed, and where to check it in the course material.

I started building these as a study tool, but quickly found that the format is useful for breaking down any large body of information into related themes. I built out an interactive web app using Claude to host the graphs on Github, so that my fellow students could explore them and suggest revisions to the maps or propose new concepts. I hope to expand these to not just other academic courses, but as a broader tool for mapping out complex domains of knowledge.

<!--more-->

## A map for studying, not just browsing

The graph is useful when a new topic or theorem is introduced but it isn't immediately clear how it connects to the rest of the course. I can trace any concept back through the definitions and assumptions it needs, then follow those ideas to see what else they support. In econometrics, for instance, an estimate can depend on assumptions about the data. Seeing those assumptions as distinct ideas makes it easier to ask what might change if one does not hold.

The connections matter as much as the concepts. Two terms placed near each other might look related, but proximity does not tell me *how* they are related. A line that says “this result follows when this condition holds” gives me something I can examine, question, and check against the source. These connector arrows are not only useful for visually "connecting the dots", when clicked they pull up a longer description explaining exactly how the concepts are related.

## Beyond a single course

The same approach could help organize any collection of ideas where relationships matter: a research topic, a set of policy arguments, or a systems map. As long as there are machine readable source documents, this open-source pipeline can produce a concept map using the same infrastructure. So far, I have built live examples for two courses; I hope to keep expanding them as these courses progress, build out examples for new academic disciplines, and see if the approach can be useful for other knowledge domains outside of the classroom.

If you have an interesting idea for how to apply a concept map to a collection of documents or data, please reach out to me via [LinkedIn](https://www.linkedin.com/in/aaron-scherf) or [by email](mailto:theaaronscherf@gmail.com)!

## How I built it, and what surprised me

The maps grow out of my [Academic Hub](https://aaronscherf.github.io/projects/academic-hub-overview/), where I bring together lecture notes, slides, assignments, and textbooks. [Notes Transcription](https://aaronscherf.github.io/projects/academic-hub/notes_transcription/) and [Textbook Conversion](https://aaronscherf.github.io/projects/academic-hub/marker_conversion/) make those materials searchable; the [Source Indexer](https://aaronscherf.github.io/projects/academic-hub/source_indexer/) helps find the passages behind a proposed connection. The same collection also supports my [Study Guide Pipeline](https://aaronscherf.github.io/projects/academic-hub/study_guide_pipeline/), which generates longer form explanations for a specific set of topics.

I used several AI tools and coding pipelines to help read that collection, suggest the ideas and connections worth mapping, and build the interactive web interface. By leveraging my existing corpus of course materials, I was able to ground the initial AI drafts for concepts and connections in the terminology and notation of my own class. I compared draft material with the linked course sources in targeted human checks and used a separate AI critic to examine proposed connections. For microeconomics Part B, the critic supported all 201 published connections involving Part B. Those connections are still proposals awaiting human review, and my check for syllabus gaps is still open.

Building a second map taught me that a plausible looking draft can still miss important material. The first econometrics pass omitted an entire topic from the syllabus. Comparing the map with the assigned readings revealed the gap and led to more concepts. It also showed me that different subjects need different kinds of connections: a condition required for an estimate is not quite the same as a premise in a mathematical proof.

Another lesson was to make the map inspectable. A source reference helps me check a claim, but it does not guarantee the claim is right; an AI tool can misunderstand a passage. I built a review tool into the viewer so classmates can flag claims that need a closer look and suggest what to add.

Anyone viewing the concept graph website can suggest a missing concept, propose a new connection, or comment on something already in the map. The **Submit review** button opens a prepared GitHub issue, which works like an online suggestion form; making the system easier for those without a GitHub account is a work in progress. Then, I can review the submissions (or have another agent go through them first), resolve any conflicting suggestions, and update the published map after deciding which changes to accept. The concept map becomes a living knowledge web that a whole class or team can add to over time!
