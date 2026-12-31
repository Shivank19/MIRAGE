# MIRAGE

**Mechanistic Investigation of Reliability and Awareness in Generative Evaluations**

MIRAGE is an empirical AI safety research project investigating how evaluation context and evaluator expectations influence the behavior of large language models.

The project draws inspiration from demand characteristics, conformity experiments and accountability theory in experimental psychology to examine whether AI evaluations can induce behavioral changes that affect the reliability of their measurements.

## Research Objectives

- Investigate the relationship between evaluation framing, user beliefs and LLM sycophancy.
- Analyze internal representations associated with evaluation context through layer-wise activation probing.
- Examine the causal effects of targeted activation interventions on model behavior.
- Assess the generalizability of findings across local and API-hosted language models.

## Methodology

MIRAGE employs controlled factorial experiments, paired behavioral evaluations, mechanistic interpretability techniques and statistical analysis.

The experimental framework supports both local open-weight models and API-based inference for larger language models.

## Project Status

Under active development.

- [ ] Experimental protocol and repository setup
- [ ] Dataset construction and prompt generation
- [ ] Local and API inference pipelines
- [ ] Behavioral evaluation
- [ ] Activation extraction and probing
- [ ] Causal activation interventions
- [ ] Interactive visual analytics
- [ ] Research report

## Technology Stack

Python, PyTorch, Hugging Face Transformers, Scikit-learn, NumPy, Pandas, SciPy, Matplotlib and Seaborn.

Planned API integrations include Groq and Cloudflare Workers AI.

## Repository Structure

- `configs/`: Experiment configurations
- `data/`: Datasets and experimental splits
- `src/`: Core implementation
- `experiments/`: Experiment execution scripts
- `tests/`: Unit and integration tests
- `results/`: Experimental outputs and figures
- `research/`: Research protocol, literature notes and experiment logs
