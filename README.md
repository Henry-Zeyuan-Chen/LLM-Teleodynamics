# LLM Decoding Dynamics / Hallucination Perturbation Notes

## Overview
This repository collects my current work, code references, reading notes, and semester progress summary for a research direction on **LLM decoding dynamics, perturbation analysis, and hallucination-related failure modes**.

The working theme is:

- how perturbations to embeddings, hidden states, or transformer internals affect **next-token prediction**
- whether **trajectory divergence**, **surprisal/entropy shifts**, and **representation-space changes** can serve as diagnostics for uncertainty or hallucination-prone decoding
- whether **layer/head-specific key manipulation** can localize or recover hallucinated predictions

This repo is meant as a semester handoff / progress snapshot rather than a finalized paper implementation.

## Current materials

### Existing notebooks
- `birdy-llms.ipynb`
- `js-divergence.ipynb`
- `Gemma_per.ipynb`

### Supporting notes
- `notes/semester_summary.md`
- `notes/reading_notes.md`
- `notes/project_ideas.md`
- `refs/paper_list.md`

## Research motivation
Large language models often produce fluent but incorrect outputs. We're interested in not just *whether* models hallucinate, but **how local perturbations propagate through decoding** and whether those perturbations can be localized to specific representations, especially transformer **keys / heads / layers**.

This research direction sits at the intersection of:
- LLM uncertainty and hallucination
- decoding dynamics
- interpretability / mechanistic localization
- intervention on internal representations

## Current status
At the end of the semester, the project is in an **exploratory / infrastructure-building phase**.

### What is already available
- runnable notebooks for decoding perturbation experiments
- temperature-based perturbation and divergence analysis
- code for extracting transformer **Q/K/V** states from Gemma
- basic attention visualization hooks
- initial framing of the next step: moving from **embedding perturbation** to **key perturbation**

### What is not yet complete
- a clean, finalized script for layer/head-specific key replacement
- a systematic reverse-analysis pipeline for identifying the head/layer most responsible for hallucinated next-token predictions
- interpolation experiments over key matrices showing recovery of intended predictions

## Planned next steps

### Step 1: Reproduce perturbation-to-next-token baseline
Start from the existing code path that perturbs an embedding or hidden representation and measure how the top-k next-token distribution changes.

### Step 2: Reverse analysis over layer / head
For a fixed prompt and target token, identify which attention head and layer most strongly affect the hallucinated next-token prediction.

### Step 3: Construct interpolated key matrices
Create key matrices that move from a “bad” / hallucination-prone key toward an “intended” key over multiple discrete steps.

### Step 4: Inject keys and analyze recovery
Inject these modified keys back into the model and measure:
- top-1 token changes
- top-k rank changes
- target-token logit increase
- wrong-token suppression
- whether the intended prediction can be recovered

## Intended deliverables for the next phase
- one minimal notebook / script showing **single-head key replacement**
- one layer-head sweep with a **rescue score heatmap**
- one interpolation plot showing **target-token recovery as a function of key distance**

## Notes
This repository is currently a research work log / progress archive. Some materials are preliminary, partially exploratory, and may still require cleanup before being converted into a fully reproducible codebase.
