# Project Setup Context

**Date**: 2026-03-16 (updated)

## Environment
- Python 3.13.7, Splink 4.0.16, DuckDB 1.5.0, Pandas 3.0.1
- Virtual environment at `.venv/`
- macOS requires SSL certificate install for Splink dataset downloads (`/Applications/Python\ 3.13/Install\ Certificates.command`)

## Dataset
- Using Splink's built-in `fake_1000`: 1,000 records, ~250 unique entities
- Has ground truth `cluster` column for evaluation
- Records include realistic typos, missing values, nicknames, abbreviations

## Notebook 01: Entity Resolution with Splink
Covers the full pipeline with explanatory markdown between each step:
1. What entity resolution is and why it's hard
2. Fellegi-Sunter model (m/u probabilities, match weights)
3. Data exploration
4. Blocking — strategy comparison with pair counts
5. Comparisons — configuring similarity functions
6. Training — prior, u estimation, EM
7. Model inspection (match weights, m/u charts)
8. Prediction with waterfall charts
9. Clustering — connected components, threshold tradeoffs
10. Evaluation against ground truth (purity, splits, merges)

## Key Learnings
- `retain_intermediate_calculation_columns=True` required in SettingsCreator for waterfall charts
- Blocking analysis is a standalone function in Splink 4, not a Linker method
- `link_type="dedupe_only"` for single-dataset deduplication
- `EmailComparison` available for email fields (better than `ExactMatch`)

## Notebooks Created
- **01**: Full pipeline (fake_1000) — ER concepts, Fellegi-Sunter, blocking, training, prediction, clustering, evaluation
- **02**: Comparison functions — JaroWinkler vs Levenshtein vs Damerau, specialized comparisons, accuracy impact
- **03**: Blocking strategies — rule types, recall measurement, derived SQL blocking, strategy comparison
- **04**: Scaling up — historical_50k (50K records), blocking at scale, performance tips
- **05**: Linking datasets — link_only vs link_and_dedupe vs dedupe_only

## Key Learnings
- `retain_intermediate_calculation_columns=True` required in SettingsCreator for waterfall charts
- Blocking analysis is a standalone function in Splink 4, not a Linker method
- `link_type="dedupe_only"` for single-dataset deduplication
- `EmailComparison` available for email fields (better than `ExactMatch`)
- Clustering output passes through all original columns — use `rename` not `merge` for evaluation
- `fix_u_probabilities=False` in EM for more accurate estimates on larger datasets
- macOS Python 3.13 requires SSL certificate install for dataset downloads

## Open Questions for Further Exploration
- How does `NameComparison` (phonetic matching) compare to `JaroWinklerAtThresholds` for historical names?
- What's the impact of term frequency adjustments on common vs rare values?
- How do graph metrics (`linker.clustering.compute_graph_metrics()`) help diagnose clustering quality?
- Could deterministic linking (`linker.inference.deterministic_link()`) be useful as a pre-pass?
