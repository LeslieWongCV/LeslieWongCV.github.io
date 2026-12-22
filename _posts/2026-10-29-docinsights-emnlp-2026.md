---
title: 'DocInsights @ EMNLP 2026: Two Papers in Budapest'
date: 2026-10-29
permalink: /posts/2026/10/docinsights-emnlp-2026/
categories:
  - Blog Posts
tags:
  - EMNLP
  - Workshop
  - Document AI
  - VLM
location: "Budapest, Hungary"
---
<div align = 'center'>
<img src='/images/emnlp2026/cover.jpg' width = "315" >
<br><em>EMNLP 2026 at HUNGEXPO, Budapest.</em>
</div>

The **DocInsights 2026** workshop (Workshop on Document Intelligence and Understanding), co-located with EMNLP 2026, was held on **October 29, 2026 in Budapest**, Hungary. We had two papers there.

## 1. Calibrated confidence for straight-through processing

**Perception, Layout, and Validation: Calibrated Confidence for Reliable Straight-Through Processing of Financial Documents.** [ACL Anthology](https://aclanthology.org/2026.docinsights-1.17/), pp. 232-243.

Straight-through processing (STP) means key-value fields extracted from financial documents are accepted without human review. That requires a calibrated probability for each field and a bounded error rate among the auto-approved ones. VLMs can extract the fields, but their *verbalized* confidence is unreliable.

We build a **decomposed confidence score from three channels: perception, layout and validation**, and combine it with **conformal risk control**. On three public datasets (real invoices, synthetic invoices and ad-buy forms), with two VLM families (Qwen3.6-27B and Gemini-3.1-Flash-Lite):

- AUROC rises from **0.54-0.74** for the VLMs' native confidence signals to **0.90-0.99**.
- At a target error of 10% or less, native VLM confidence auto-approved only **0.1%-7.0%** of fields, while our method auto-approved **49-72%** and kept the error of accepted fields at or below the target.

<div align = 'center'>
<img src='/images/emnlp2026/docinsights-poster.jpg' width = "600" >
<br><em>The poster.</em>
</div>

## 2. Dr.DocBench shared task paper

**Image Fidelity and VLM Ensemble for Expert-Level Single-Page Document Parsing on Dr.DocBench.** This is the system description for our entry in the Dr.DocBench Challenge, which ended up in third place. The technical write-up is in a [separate post](/posts/2026/10/drdocbench-third-place/).

## At the workshop

The workshop ran in Room F3. We presented both papers, with a talk in the workshop session and at the poster session, and the Dr.DocBench winners, including our third place, were announced at the same workshop.

<div align = 'center'>
<img src='/images/emnlp2026/talk.jpg' width = "330" >
<img src='/images/emnlp2026/poster-session.jpg' width = "330" >
</div>

<div align = 'center'>
<img src='/images/emnlp2026/badge.jpg' width = "330" >
</div>

One evening we took a boat along the Danube, past the Budapest University of Technology and under a floodlit Buda Castle.

<div align = 'center'>
<img src='/images/emnlp2026/team.jpg' width = "330" >
<img src='/images/emnlp2026/danube-night.jpg' width = "330" >
</div>

<div align = 'center'>
<img src='/images/emnlp2026/budapest.jpg' width = "330" >
<br><em>Matthias Church and the Danube, from above.</em>
</div>

Proceedings are on the ACL Anthology as [2026.docinsights-1](https://aclanthology.org/volumes/2026.docinsights-1/). Around the conference I also travelled a little; see [The Wolfgangsee, Vienna and Budapest](/posts/2026/11/vienna-budapest/).
