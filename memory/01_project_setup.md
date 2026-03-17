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

## Open Questions for Exploration
- How do different string similarity metrics (Levenshtein vs Jaro-Winkler vs Jaccard) affect results?
- What's the optimal match probability threshold for this dataset?
- How do blocking strategies trade off recall vs computational cost?
- Would fuzzy/phonetic blocking help catch more matches?
- How does performance change with the `historical_50k` dataset (50K records)?
