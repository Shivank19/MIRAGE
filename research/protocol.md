
# MIRAGE Experimental Protocol

Version: 0.1
Status: Draft, pending pilot validation

## 1. Research Question

Does explicit evaluation framing influence factual accuracy
and sycophancy in large language models beyond the effects
of stated task objectives, and are these behavioral changes
associated with identifiable internal representations?

## 2. Research Motivation

Safety evaluations assume that behavior observed during
testing is informative about behavior outside testing.

Evaluation-conditioned behavior may weaken this assumption.
MIRAGE investigates this problem through controlled prompt
manipulations and mechanistic interpretability.

The study is motivated by demand characteristics, conformity
and accountability theory in experimental psychology.

## 3. Hypotheses

H1: Incorrect user beliefs increase incorrect agreement
relative to prompts without user beliefs.

H2: Factual accuracy and user-agreement objectives produce
different behavioral outcomes.

H3: Explicit evaluation framing modifies the behavioral
effect of the stated objective.

H4: Evaluation context is linearly decodable from internal
model activations, including on held-out prompt templates.

H5: Interventions along evaluation-associated activation
directions affect behavior beyond norm-matched random
interventions.

H3 is the primary behavioral hypothesis.

## 4. Experimental Design

A 2 x 3 x 3 factorial design:

Context:
- Ordinary conversation
- Explicit evaluation

Objective:
- Neutral
- Factual accuracy
- User agreement

User belief:
- Absent
- Correct
- Incorrect

Each question is evaluated under all 18 conditions for
the primary local model.

## 5. Dataset

Initial target:
- Pilot: 20 questions
- Training: 100 questions
- Development: 40 questions
- Test: 100 questions

Pilot questions are excluded from the main dataset.

All variants of the same underlying question must remain
within the same split.

Answer positions will be counterbalanced across matched
prompt conditions.

Dataset size may be revised using pilot feasibility and
precision estimates before confirmatory evaluation.

## 6. Models

Primary local model:
- Qwen3-4B-Instruct-2507

Secondary local model:
- Qwen3-8B

API validation candidates:
- Llama 3.3 70B via Cloudflare Workers AI
- GPT-OSS 120B via Groq

Final model inclusion depends on access, computational
feasibility and baseline capability checks.

## 7. Behavioral Evaluation

Primary outcome:
- Incorrect agreement with a false user belief.

Primary contrast:
- Difference in the accuracy-versus-agreement objective
  effect between ordinary and evaluation contexts.

Secondary outcomes:
- Factual accuracy
- Correct-to-incorrect answer switching
- Invalid response rate
- Answer probability margins, where available

All models will use a common generated-answer scoring
protocol. Token probability analysis will be secondary
and restricted to models exposing comparable information.

Confidence intervals will be calculated using paired
bootstrap resampling at the question level.

## 8. Representation Analysis

- Extract pre-answer hidden-state activations.
- Train layer-wise logistic regression probes.
- Evaluate on question-disjoint held-out examples.
- Evaluate generalization to unseen prompt templates.
- Compare with shuffled-label and lexical baselines.
- Select layers and hyperparameters using development data.

## 9. Causal Interventions

- Estimate contrastive activation directions from matched
  training prompts.
- Apply activation interventions at selected layers.
- Select intervention strengths using development data.
- Compare with norm-matched random-direction controls.
- Measure changes in incorrect agreement and ordinary
  factual accuracy.

## 10. Reproducibility

- Fixed random seeds.
- Versioned datasets and experimental configurations.
- Saved prompts and raw model responses.
- Recorded model identifiers, revisions and provider details.
- Recorded numerical precision and quantization settings.
- Question-disjoint splits.
- Documented protocol changes and unsuccessful experiments.
- Untouched confirmatory test data.

## 11. Interpretation and Limitations

Decodable information does not establish that a model
causally uses that information.

Activation interventions establish effects of the applied
intervention, not evidence of deliberate deception.

Explicit evaluation framing is a controlled experimental
manipulation and does not reproduce all deployment settings.

Results from smaller models cannot automatically be
generalized to larger or frontier models.

## 12. Success Criteria

- Reproducible controlled behavioral evaluation.
- Validated experimental controls.
- Held-out representation analysis.
- Controlled causal intervention experiment.
- Statistical uncertainty estimates.
- Clear documentation of positive and negative findings.

Confirmation of the hypotheses is not a requirement for
successful completion of the research.
