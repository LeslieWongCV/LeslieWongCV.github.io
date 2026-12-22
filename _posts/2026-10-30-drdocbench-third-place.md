---
title: '3rd Place in the Dr.DocBench Challenge'
date: 2026-10-30
permalink: /posts/2026/10/drdocbench-third-place/
categories:
  - Blog Posts
tags:
  - Competition
  - EMNLP
  - Document Parsing
  - VLM
location: "Singapore"
---
<div align = 'center'>
<img src='/images/emnlp2026/drdocbench-award.jpg' width = "315" >
</div>

Our team **OC** finished **3rd** in the [Dr.DocBench Challenge](https://drdocbench-challenge.abaka-pages.com/) at the EMNLP 2026 DocInsights workshop, with an **Overall score of 85.63**.

## The task

Dr.DocBench is a difficulty-aware benchmark for expert-level document parsing, developed by 2077AI and collaborators. The challenge, organized and sponsored by Abaka AI, asks participants to convert hard document images into structured Markdown. Each page gets one prediction (single-page setting, rather than the two-page window in the original benchmark), and the output has to preserve the original-language text, HTML tables, LaTeX formulas, reading order and document structure.

Scoring uses four component metrics: **Text Edit Distance** and **Reading Order** edit distance (lower is better), and **Table TEDS** and **Formula CDM** (higher is better). The **Overall** score averages the available component scores per page and then across scorable pages, and it decides the ranking.

## Final leaderboard

| Rank | Team | Overall |
|---|---|---|
| 1 | ohmyyuan | 87.28 |
| 2 | AIKHEMIST | 85.83 |
| 3 | **OC** | **85.63** |

The gap from 3rd to 1st is 1.65 points.
Timeline: the competition opened on August 10, the submission deadline was October 10, final evaluation ran October 11-23, and the winners were announced at the workshop on October 29.

## Our approach: image fidelity and a VLM ensemble

The shared-task paper is *Image Fidelity and VLM Ensemble for Expert-Level Single-Page Document Parsing on Dr.DocBench*.

The scans in Dr.DocBench are low-resolution: the median long edge is only **968 px**. Our working question was simple: given a strong hosted VLM, what actually moves the score? The answer turned out to be the image, not the model or the prompt.

### Pipeline

1. **Image upscaling.** Every page is upscaled to a 2000 px long edge and re-encoded as JPEG at quality 100, with no chroma subsampling.
2. **Layout routing.** DocLayout-YOLO flags pages that contain tables.
3. **Two engines, one prompt.** Qwen3.8-max (thinking disabled) parses every page. Gemini 3.7-Flash, which was consistently stronger on table TEDS, re-parses the table pages. Both use the same prompt.
4. **Guarded assembly.** Gemini's table replaces Qwen's only if it is a valid, non-truncated `<table>` of comparable length. Pages blocked by Qwen's content filter are filled from the Gemini run.

The shared prompt is tuned to the scorer: raw HTML tables with a `<td>` for every cell and the exact row × column grid; display math in `$$...$$` and inline math in `\(...\)`; chemistry in `\ce{...}` and drawn 2D structures as SMILES blocks; and column-by-column reading order for multi-column pages. The table instructions alone improved TEDS by about 5 points on our dev split.

### Why upscaling works

A VLM's patch-based encoder turns the image into visual tokens. On a 968 px scan, dense text gets too few tokens and neighbouring characters smear together. Upscaling the same page to 2000 px gives the same glyphs more tokens. We also measured where this stops: Qwen3.8-max's billed input tokens grow from 2,323 at 1400 px to 3,423 at 2000 px, and stay at 3,423 for 2500 and 3000 px, because larger inputs are silently downscaled. So 2000 px is the sweet spot.

### What each step was worth

On the 509-page Public Validation set (487 scorable pages), each row adds one change that was first validated on a held-out dev split:

| System | Overall | Δ |
|---|---|---|
| Qwen3.8-max + table prompt | 69.26 | |
| + Gemini table ensemble | 69.65 | +0.39 |
| + **image upscaling to 2000 px** | 70.68 | **+1.03** |
| + SMILES for drawn structures | 70.69 | +0.01 |
| + **JPEG quality 100 on low-res pages** | 71.33 | **+0.64** |

The two image-fidelity steps add **+1.67**, more than four times everything else combined. Upscaling mainly lifts Text (+1.94); JPEG q100 adds +0.74 Text and +0.78 Reading Order; the ensemble mainly moves Table TEDS (+0.84).

### Cost

A full 509-page pass costs **$6.22**, takes under 5 minutes of wall time with 6 workers, and bills 2.30M tokens. Qwen carries 94% of the bill (3.0 s per page); Gemini touches only the 15% of pages that have tables.

<div align = 'center'>
<img src='/images/emnlp2026/drdocbench-poster.jpg' width = "600" >
<br><em>Our poster at the DocInsights workshop.</em>
</div>

## Lessons

- **For low-resolution scans, the image is the bottleneck, not the model.** How much of the page the encoder can resolve matters more than parsing ability, until you hit the model's resolution ceiling.
- **Read the scorer.** The text metric penalizes missing content but not extra blocks, so "emit when unsure" (figure text, SMILES blocks) costs nothing.
- **Validate before you submit.** Every idea that failed was caught on a held-out dev split before it used up a leaderboard submission.
- **What did not work:** reading order resisted every fix we tried (a column-discipline prompt, XY-cut, LayoutReader, routing to Gemini); cropping pages into columns regressed by 2.35 because the detector split single-column pages; and few-shot examples by document class only looked good because of same-document leakage, with a neutral real effect.

## Links

- Challenge page: [drdocbench-challenge.abaka-pages.com](https://drdocbench-challenge.abaka-pages.com/)
- Workshop write-up: [DocInsights @ EMNLP 2026](/posts/2026/10/docinsights-emnlp-2026/)
