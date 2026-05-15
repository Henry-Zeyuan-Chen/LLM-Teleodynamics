# Project Ideas / Next-Step Plan

## Main question
Can local perturbations to transformer **keys** explain or recover hallucination-prone next-token predictions?

### Experiment A: Single-prompt next-token baseline
Choose a prompt with a clear intended next token, for example:
- "The capital of France is "
- "2 + 2 = "
- "The largest planet in the solar system is "

Measure:
- clean top-10 tokens
- target-token logit
- competitor-token logits

### Experiment B: Single-head key replacement
For one layer and one head:
- run a clean forward pass
- run a perturbed or alternate pass
- replace the key tensor for that head/layer
- recompute next-token distribution

Measure:
- change in target-token logit
- change in wrong-token logit
- top-1 shift
- rank change of intended token

### Experiment C: Layer-head sweep
For each layer/head pair:
- perform the replacement above
- compute a rescue score such as:
  - target-token logit increase
  - wrong-token logit decrease
  - rank improvement of intended token

Output:
- heatmap of rescue score by layer/head

### Experiment D: Key interpolation
For the most important layer/head:
- define bad key `K_bad`
- define good / intended key `K_good`
- interpolate:
  `K_lambda = (1-lambda) * K_bad + lambda * K_good`

Use 10 interpolation steps.

Measure:
- target-token logit over lambda
- wrong-token logit over lambda
- top-1 token change point
- whether recovery is smooth or abrupt

## Minimal success criteria
A realistic first success would be any one of the following:
- one head/layer replacement measurably changes the next-token ranking
- a layer-head heatmap reveals concentrated rather than diffuse effects
- key interpolation recovers the intended token or significantly boosts its rank

## Practical caution
The first experiments should stay small:
- one model
- one or a few prompts
- one next-token position
- one controlled replacement mechanism
