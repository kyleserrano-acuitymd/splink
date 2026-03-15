# Agents Guide — Splink Entity Resolution Project

## Project Purpose

This is a **learning/tutorial repository** for exploring Splink and entity resolution. The user is building up knowledge iteratively. Prioritize clarity, explanation, and experimentation over production-hardening.

## Environment

- Python 3.13.7 with virtualenv at `.venv/`
- Always activate with `source .venv/bin/activate` before running Python/pip commands
- Splink 4.x (DuckDB backend) — do NOT use Spark or Athena backends unless asked
- Notebooks are the primary artifact — prefer `.ipynb` over `.py` scripts

## Domain Context: Entity Resolution

### Core Vocabulary
- **Record linkage / deduplication**: Matching records referring to the same entity
- **Blocking**: Pre-filtering step that limits which record pairs are compared (critical for performance)
- **Fellegi-Sunter model**: Probabilistic model that assigns match weights based on field agreement
- **m probability**: P(field agrees | true match) — higher means the field is reliable when it matches
- **u probability**: P(field agrees | non-match) — lower means agreement is more informative
- **Match weight**: log2(m/u) — positive means evidence FOR a match, negative means AGAINST
- **Connected components**: Graph algorithm used to cluster pairwise predictions into entities

### Splink 4 API Patterns
```python
from splink import Linker, SettingsCreator, DuckDBAPI, block_on
import splink.comparison_library as cl

# Common comparisons
cl.JaroWinklerAtThresholds("col", [0.92, 0.8])
cl.LevenshteinAtThresholds("col", [1, 2])
cl.ExactMatch("col")
cl.DateOfBirthComparison("dob", input_is_string=True)

# Blocking
block_on("col1", "col2")  # Records must match on both columns

# Linker lifecycle
linker = Linker(df, settings, db_api=DuckDBAPI())
linker.training.estimate_probability_two_random_records_match(...)
linker.training.estimate_u_using_random_sampling(max_pairs=5e5)
linker.training.estimate_parameters_using_expectation_maximisation(block_on(...))
results = linker.inference.predict(threshold_match_probability=0.2)
clusters = linker.clustering.cluster_pairwise_predictions_at_threshold(results, threshold_match_probability=0.5)
```

### Blocking Strategy Guidelines
1. **Multiple rules > one perfect rule** — use several blocking rules to compensate for typos in any single field
2. **Check pair counts** — use `linker.cumulative_comparisons_from_blocking_rules_records()` before committing to a strategy
3. **Diminishing returns** — each additional rule adds fewer new pairs; stop when marginal gain is small
4. **Never block on columns you're comparing fuzzily** as your only blocking rule — you'll miss the very matches fuzzy comparison is meant to catch

### Common Pitfalls
- Forgetting to set `input_is_string=True` on date comparisons when dates are strings
- Using too-aggressive blocking that drops true matches (low recall)
- Using too-loose blocking that creates millions of pairs (slow, OOM)
- Not training with multiple blocking rules — each EM pass only estimates parameters for non-blocked columns
- Setting match probability threshold too low for clustering (creates mega-clusters)

## Working Conventions

- **Notebook naming**: Prefix with a number for ordering (`01_`, `02_`, etc.)
- **Memory directory**: Store learnings, experimental results, and context notes in `memory/` as markdown files. These persist across sessions to build cumulative knowledge.
- **requirements.txt**: Update via `pip freeze > requirements.txt` after installing new packages
- **Data**: For small datasets, generate inline in notebooks. For larger ones, save to a `data/` directory.

## When Adding New Notebooks

- Start with a markdown cell explaining what the notebook covers and why
- Include inline comments explaining Splink-specific concepts
- Show visualizations (match weights chart, waterfall chart, m/u chart) whenever training a model
- End with a "Next Steps" section pointing to further exploration
