# Project Setup Context

**Date**: 2026-03-18 (updated)

## Environment
- Python 3.13.7, Splink 4.0.16, DuckDB 1.5.0, Pandas 3.0.1
- altair 5.5.0 (pinned — Decimal bug affects both v5 and v6)
- scikit-learn, matplotlib installed for evaluation/visualization
- Virtual environment at `.venv/`
- macOS requires SSL certificate install for Splink dataset downloads (`/Applications/Python\ 3.13/Install\ Certificates.command`)

## Dataset
- Using Splink's built-in `fake_1000`: 1,000 records, ~250 unique entities
- Has ground truth `cluster` column for evaluation
- Records include realistic typos, missing values, nicknames, abbreviations

## Notebooks Created
- **01**: Full pipeline (fake_1000) — ER concepts, Fellegi-Sunter, blocking, training, prediction, clustering, evaluation
- **02**: Comparison functions — JaroWinkler vs Levenshtein vs Damerau, specialized comparisons, accuracy impact
- **03**: Blocking strategies — rule types, recall measurement, derived column blocking (using public API: `block_on()`, `CustomRule`, `ColumnExpression`), strategy comparison with homogeneity/completeness/V-measure
- **04**: Scaling up — historical_50k (50K records), blocking at scale, performance tips
- **05**: Linking datasets — link_only vs link_and_dedupe vs dedupe_only

## Key Learnings
- `retain_intermediate_calculation_columns=True` required in SettingsCreator for waterfall charts
- Blocking analysis uses public module `splink.blocking_analysis` (NOT `splink.internals.blocking_analysis`)
- The analysis function requires keyword-only args: `table_or_tables=`, `blocking_rules=`, `db_api=`, `link_type=`
- The returned DataFrame column is `cumulative_rows` (not `cumulative_comparisons`)
- Custom SQL blocking: use `block_on("sql_expr")`, `CustomRule` from `splink.blocking_rule_library`, or `ColumnExpression` — never raw SQL strings or `BlockingRule` from internals
- `link_type="dedupe_only"` for single-dataset deduplication
- `EmailComparison` available for email fields (better than `ExactMatch`)
- Clustering output passes through all original columns — use `rename` not `merge` for evaluation
- `fix_u_probabilities=False` in EM for more accurate estimates on larger datasets
- Altair Decimal bug: Splink puts `Decimal` values from DuckDB into chart specs; use `fix_chart_decimals()` helper
- `applymap` removed in newer pandas — use `map` instead
- Always prefer Splink's public API over internals for stability and docs alignment

## Open Questions for Further Exploration
- How does `NameComparison` (phonetic matching) compare to `JaroWinklerAtThresholds` for historical names?
- What's the impact of term frequency adjustments on common vs rare values?
- How do graph metrics (`linker.clustering.compute_graph_metrics()`) help diagnose clustering quality?
- Could deterministic linking (`linker.inference.deterministic_link()`) be useful as a pre-pass?
