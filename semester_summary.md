# Semester Summary

## Overview
This semester I worked on exploratory research related to **LLM decoding dynamics, perturbation analysis, and hallucination / uncertainty diagnostics**. The work focused primarily on understanding existing codebases, reading related literature, and identifying a concrete next-step experiment that could become a more targeted research contribution.

The project evolved from broad decoding-dynamics notebooks into a more specific direction:

**can perturbations to transformer internals, especially attention keys, explain or recover hallucination-prone next-token predictions?**

## What I worked on

### 1. Set up and inspected existing decoding-dynamics code
I received and organized multiple notebooks related to LLM perturbation analysis, including:
- temperature-perturbation decoding experiments
- hidden-state and logit divergence analysis
- Gemma-based Q/K/V extraction and attention analysis

The immediate goal was not to build a new method from scratch, but to understand:
- what the current code can already perturb
- what signals it already logs
- what components can be reused for the next phase of experiments

### 2. Reviewed notebooks for decoding instability analysis
From the existing notebooks, I identified several recurring analysis themes:
- reference vs. perturbed decoding trajectories
- token-level surprisal / entropy logging
- first-deviation analysis
- Jensen–Shannon divergence across decoding paths
- cosine dissimilarity in hidden-state / logit space
- attention visualization and Q/K/V extraction

This helped clarify that the current codebase already supports the first half of the intended research path:
**perturb a representation -> inspect next-token changes -> analyze resulting divergence**

### 3. Read papers on hallucination, uncertainty, probing, and decoding-time intervention
I spent a substantial part of the semester reading papers related to:
- semantic uncertainty / semantic entropy
- induced hallucination / contrastive decoding
- internal-state risk estimation
- probing for truthfulness / latent knowledge
- hidden-state signatures of hallucination
- decoding-time factuality interventions

The main purpose was to situate the current project within existing literature and identify where it differs:
- not purely a hidden-state probe project
- not purely a black-box uncertainty project
- not purely a decoding benchmark project

Instead, the emerging niche is:
**representation-level perturbation and recovery analysis for next-token behavior**

### 4. Clarified the next research direction with my mentor Sanjeev
Based on Sanjeev’s guidance, the project direction became more concrete. The proposed next steps are:

1. get / reproduce code for perturbing an embedding vector and analyzing the next-token effect  
2. reverse-analyze which head and layer contribute most to a hallucinated prediction  
3. construct a sequence of key matrices moving from a bad key toward an intended key  
4. inject those keys and study whether the intended token prediction can be recovered

This provides a clear transition from broad exploratory analysis into a more mechanistic experiment.

## What I learned

### A. Local perturbations can be studied through next-token behavior
A practical entry point for analyzing LLM internal behavior is the next-token distribution. Rather than starting with very large or open-ended outputs, one can:
- choose a prompt
- compare clean vs. perturbed next-token predictions
- track how logits / ranks / top-k candidates change

This creates a manageable measurement target.

### B. Output divergence and internal divergence are both useful
The current notebooks suggest that decoding perturbations can be examined at multiple levels:
- output text divergence
- token-level surprisal / entropy
- logit-space divergence
- hidden-state cosine dissimilarity

This is useful because “hallucination” is not always directly visible from a single scalar metric.


### C. A promising framing is “recovery”
The most compelling future experiment is likely not just:
- “does perturbation change the next token?”

but rather:
- “can carefully chosen key interventions recover the intended prediction from a hallucination-prone state?”

That framing is more specific and more interesting.

## Current status of implementation

### Working / available
- temperature-based decoding perturbation notebooks
- divergence analysis notebooks
- Gemma notebook with Q/K/V extraction
- attention visualization utilities
- a clear conceptual plan for key perturbation experiments

### Not yet complete
- finalized single-head key replacement implementation
- clean layer/head sweep with ranking metric
- interpolation over key matrices
- quantitative “recovery” experiment for intended token prediction

## Most immediate next experiment
The cleanest next experiment would be:

1. pick a fixed prompt with a clear intended next token  
2. record clean next-token logits  
3. perturb or replace a single layer/head key  
4. measure:
   - target-token logit change
   - hallucinated-token logit change
   - top-1 / top-k rank shift
5. repeat across heads and layers to build a rescue-score map

This would directly implement the reverse-analysis step suggested by Sanjeev.

## Short summary
This semester’s work established the conceptual and technical basis for the project on **LLM decoding perturbations and mechanistic localization of hallucination-prone next-token predictions**. The core next step is to turn the existing embedding / temperature perturbation analyses into a **layer-head-specific key intervention experiment** with clear recovery metrics.
