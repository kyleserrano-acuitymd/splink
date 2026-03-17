# Splink Entity Resolution Tutorial

A hands-on learning environment for exploring [Splink](https://moj-analytical-services.github.io/splink/), entity resolution, blocking strategies, and clustering techniques.

## Setup

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

### macOS SSL fix (required for downloading Splink datasets)

Python on macOS doesn't ship with SSL certificates. Splink's built-in datasets (e.g., `fake_1000`) are downloaded from GitHub and will fail without them:

```bash
# Run the certificate installer that ships with Python
/Applications/Python\ 3.13/Install\ Certificates.command
```

Adjust the version number (`3.13`) to match your Python installation.

## Notebooks

| Notebook | Topics |
|----------|--------|
| `01_getting_started.ipynb` | Full pipeline: data prep, model config, blocking, training, prediction, clustering, evaluation |

## Key Concepts

- **Entity Resolution** — Identifying records that refer to the same real-world entity across or within datasets
- **Blocking** — Reducing the comparison space from O(n^2) by only comparing records that share certain attributes
- **Fellegi-Sunter Model** — Probabilistic framework using m/u probabilities to score record pairs
- **Clustering** — Grouping pairwise match predictions into resolved entities via connected components

## Stack

- **Splink 4** — Entity resolution library
- **DuckDB** — In-process SQL engine (Splink backend)
- **Pandas** — Data manipulation
- **Jupyter** — Interactive notebooks

## Project Structure

```
.
├── CLAUDE.md              # Instructions for Claude Code agents
├── AGENTS.md              # Detailed agent guidance and domain context
├── memory/                # Learnings, context, and notes accumulated over time
├── 01_getting_started.ipynb
├── requirements.txt
└── README.md
```
