
# 🚀 What is Promptolution?

Promptolution is a flexible and research-oriented framework designed specifically for prompt optimization.
Rather than abstracting away details like full-stack prompt-engineering libraries do, Promptolution concentrates on the optimization stage, giving users complete visibility and control.

It supports everything from optimizing a single prompt to running large-scale, repeatable benchmarking experiments.

## Key Features

A wide selection of state-of-the-art prompt optimization algorithms ready to use.

A unified LLM interface working across API-driven models, local deployments, and vLLM clusters.

Built-in caching to reduce API costs and parallel execution for efficiency.

Comprehensive logging, statistics, and token tracking for advanced analysis.

See the latest improvements in our Release Notes
.

### 📦 Installation

Standard installation:

pip install promptolution[api]


For running models locally (vLLM or transformers):

pip install promptolution[vllm,transformers]


Install from source:

cd promptolution
poetry install

### 🧠 Featured Optimizers

Task — Handles datasets, metrics, batching, and subsampling logic.

Predictor — Extracts labels or answers from model responses.

LLM — Unified interface for execution, token counting, and concurrency.

Optimizer — Core algorithms that generate and refine candidate prompts.

ExperimentConfig — Helps manage large experiment grids and scientific evaluations.