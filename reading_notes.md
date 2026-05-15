# Reading Notes

These notes focus on papers most relevant to the current project direction: hallucination, uncertainty, internal-state analysis, and decoding-time intervention.

## 1) Detecting Hallucinations in Large Language Models Using Semantic Entropy
- Main idea: estimate uncertainty over *meanings* rather than raw token sequences by clustering semantically equivalent sampled generations and computing entropy over semantic clusters.
- Why it matters here: reframes hallucination detection as **output-level uncertainty** rather than just token-level entropy.
- Useful takeaway: multiple generations plus semantic comparison can reveal instability that token-level metrics miss.
- Relation to our project: suggests a downstream evaluation angle for perturbation experiments—does a perturbation increase semantic uncertainty?

## 2) Alleviating Hallucinations of Large Language Models through Induced Hallucinations (ICD)
- Main idea: construct a factually weak model by inducing hallucinations, then subtract its next-token preferences during decoding.
- Why it matters here: suggests hallucination-prone behavior can have a structured signature in token distributions.
- Useful takeaway: hallucination is not necessarily random noise; there may be manipulable subspaces or tendencies in output behavior.
- Relation to our project: conceptually similar in spirit to key perturbation and recovery.

## 3) LLM Internal States Reveal Hallucination Risk Faced With a Query
- Main idea: use query-side internal states to estimate whether a query is likely to cause hallucination before generation.
- Why it matters here: suggests hallucination risk may already be encoded before output begins.
- Relation to our project: key perturbations may alter the kinds of pre-generation signals these papers try to detect.

## 4) Internal-state truthfulness / latent knowledge papers
- The Internal State of an LLM Knows When It’s Lying
- Eliciting Latent Knowledge from “Quirky” Language Models
- LLMs Know More Than They Show
- Do LLMs Know About Hallucination?

Common takeaway:
- internal representations can differ systematically between truthful and hallucinated continuations
- output behavior and internal knowledge may come apart
- interventions on the right representation may recover intended predictions

## 5) Broad synthesis
Across these papers:
- hallucination is often tied to **uncertainty / instability**
- internal states can contain useful signals about truthfulness
- output-level sampling and divergence can diagnose unreliability
- decoding-time intervention can improve factuality
- not all hallucinations are the same; confabulation, systematic error, and misleading alignment failures should be conceptually separated

## Most relevant synthesis for our project
The most relevant synthesis for the current project is:

1. **Output behavior matters** (semantic entropy / uncertainty)
2. **Internal representation matters** (probing / latent knowledge / hidden-state work)
3. **Decoding-time changes matter** (ICD / contrastive decoding)
4. **Mechanistic localization may be possible** (head/layer-specific perturbation)
