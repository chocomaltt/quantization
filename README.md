 # LLM Quantization Playground

This repository is a small **learning project** for experimenting with quantization techniques on Large Language Models (LLMs). The goal is to better understand how different quantization methods affect:

- **Model size**
- **Inference speed**
- **Memory usage**
- **Model quality / accuracy**

> Note: This is not a production-ready library. It is a sandbox for study, prototyping, and running small experiments.

## Features

- **Simple experiments** to compare different quantization levels (e.g., 8-bit, 4-bit, etc.).
- **Focus on clarity over complexity**, so it is easier to read and modify the code.
- **Reproducible experiments** with scripts that you can run and tweak.

Depending on how you extend this project, it may include:

- Basic scripts for loading an LLM.
- Utilities for applying different quantization schemes.
- Evaluation scripts to measure performance and quality.

## Project Structure

The exact structure may evolve, but a typical layout could look like:

- `scripts/` – Example scripts to run quantization and evaluation experiments.
- `models/` – Downloaded or cached model files (often excluded from version control).
- `notebooks/` – Jupyter notebooks for interactive experiments and notes.
- `results/` – Logs, metrics, and plots from experiments.

Adjust this section to match your actual directory layout as the project grows.

## Requirements

This project is intended to be lightweight and focused on learning. A typical setup might include:

- Python 3.10+ (or any version you actually use)
- Common machine learning libraries (for example):
  - `torch`
  - `transformers`
  - `accelerate`
  - `bitsandbytes` or other quantization-related libraries

If you have a `requirements.txt` or `environment.yml`, add it to this repository and mention it here.

## Getting Started

1. **Clone the repository**

```bash
git clone https://github.com/<your-username>/quantization.git
cd quantization
```

2. **Create and activate a virtual environment** (optional but recommended)

```bash
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate
```

3. **Install dependencies**

```bash
pip install -r requirements.txt
```

4. **Run an example experiment**

Once you add your own scripts, you can document them here. For example:

```bash
python scripts/quantize_example.py
```

## How to Use This Project

- Start by reading through the main scripts or notebooks.
- Modify hyperparameters, quantization settings, and model choices.
- Compare:
  - Model size before vs. after quantization.
  - Inference latency.
  - Simple quality metrics (perplexity, accuracy on a small test set, or qualitative outputs).

This project is meant to be a **playground**, so feel free to break things and experiment.

## Roadmap / Ideas

Some potential directions for extending this project:

- Add support for multiple quantization methods and libraries.
- Add simple benchmarking utilities (timing, memory profiling).
- Compare different models (e.g., small vs. larger LLMs).
- Create notebooks that explain theory and show experiments step by step.

## Contributing

This is primarily a personal learning project, but contributions, issues, and suggestions are welcome. If you want to contribute:

- Open an issue to discuss ideas or problems.
- Open a pull request with clear descriptions and minimal changes.

## License

Choose and specify a license, for example:

- MIT License
- Apache 2.0

Until a specific license is added, assume this code is for personal and educational use only.

