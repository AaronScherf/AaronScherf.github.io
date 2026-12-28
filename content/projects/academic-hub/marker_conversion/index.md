---
title: Marker PDF Conversion
date: 2026-08-19
lastmod: 2026-12-28
summary: "Convert mathematical textbooks into searchable study material, with chapter structure, figure descriptions, and references back to the book."
type: academic-hub-project
links:
  - type: site
    icon: brands/github
    label: GitHub
    url: https://github.com/AaronScherf/academic-workspace/tree/main/ai-sandbox/academic-rag-model/pipelines/convert_textbook
  - type: site
    icon: brands/github
    label: 'Status'
    url: https://github.com/AaronScherf/academic-workspace/blob/main/ai-sandbox/academic-rag-model/pipelines/convert_textbook/README.md#status
tags:
  - Python
  - Google Cloud Platform
  - LLM / RAG
image:
  caption: "Illustration: preserve the structure needed to find and check a passage."
  alt_text: "A textbook chapter, equation, and figure become searchable text with both PDF and printed-page references."
  focal_point: Center
params:
  subproject:
    id: convert_textbook
    package: pipelines/convert_textbook
    code_paths:
      - ai-sandbox/academic-rag-model/pipelines/convert_textbook
    readme_path: ai-sandbox/academic-rag-model/pipelines/convert_textbook/README.md
    status_docs:
      - path: ai-sandbox/academic-rag-model/docs/status/convert_textbook/2026-09-10-textbook-conversion-status.md
        role: current
        lifecycle_ids:
          - textbook-conversion
      - path: ai-sandbox/academic-rag-model/docs/status/convert_textbook/2026-08-22-chapter-aware-chunking-status.md
        role: current
        lifecycle_ids:
          - chapter-chunking
      - path: ai-sandbox/academic-rag-model/docs/status/convert_textbook/2026-08-23-image-description-status.md
        role: current
        lifecycle_ids:
          - image-description
    members: []
---

Finding a word in a textbook PDF does not necessarily find the argument around an equation or the information inside a diagram. Marker PDF Conversion prepares those books for the study tools in Academic Hub: searchable text, mathematical notation, extracted figures, and references back to the source pages. A separate description pass makes figures easier to find through text search too.

<!--more-->

Where a long book is divided matters. A fixed page limit can cut through a table or a proof, so the converter looks for chapter boundaries in the PDF outline or printed contents first. It also distinguishes the PDF's page position from the page number printed in the book. That lets a reference such as "see page 157" remain useful even when a preface has shifted the file's numbering.

The [Source Indexer](/projects/academic-hub/source_indexer/) makes the converted material available as referenced passages. A [study guide](/projects/academic-hub/study_guide_pipeline/) can then select a textbook section for an explanation, while a [concept map](/projects/academic-hub/concept_graph/) can cite evidence for the conditions linking two ideas. Preserving the book's structure gives those later tools something specific to read and cite.

## Rent the hardware for the batch

Marker is an open-source tool for recognizing text and page layout. Here it runs on a temporary graphics-processing machine in Google Cloud, which provides the computing capacity needed for dense books. The model loads once for a batch rather than starting again for every title. Converted files return locally before the temporary machine and disk are removed; keeping an idle disk would continue to cost money.

This is the heavier conversion route. Short documents and handwriting use [Notes Transcription](/projects/academic-hub/notes_transcription/) instead. The inputs are source PDFs I am authorized to process for my own study; the website does not distribute those books.

## Keep the source available for comparison

In the recorded four-book check, printed-page labels were recovered for roughly 96-98% of pages, with no duplicate internal anchors. That is encouraging coverage across those layouts, with gaps still requiring the PDF page reference. It does not establish that every formula or cross-reference was transcribed correctly.

The separate figure pass described 764 of 793 candidate images across five books, skipping 29 as decorative. Its derived text leaves the original conversion intact. Descriptions make a chart discoverable but cannot replace examining its axes, values, or visual argument in the source.

Recent work on the converter added fallbacks for damaged PDFs and a way to recover figures that the first pass missed. A reviewer can check proposed crops against the source page. The chapter splitter also accepts a verified heading inside a PDF page. That matters when a scan puts two printed pages in one image and a chapter begins partway through it.

A page can contain text and still have a missing paragraph, a scrambled table, or a wrong symbol. Comparing converted text against the PDF's text layer helps locate some of those errors. For scans and dense mathematics, checking the original page image is still part of the review.
Before spending GPU time, duplicate checks can reuse an existing conversion. Less certain matches remain subject to review. Recovery from memory failures also has a documented retry and escalation policy, tested separately from the content checks; those tests do not establish reliability across every cloud interruption.

The [conversion README](https://github.com/AaronScherf/academic-workspace/blob/main/ai-sandbox/academic-rag-model/pipelines/convert_textbook/README.md) covers operation and costs. The page's linked status records document the conversion, chapter, and figure trials.
