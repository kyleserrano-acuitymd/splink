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
2. **Check pair counts** — use the public blocking analysis module:
   ```python
   from splink.blocking_analysis import (
       cumulative_comparisons_to_be_scored_from_blocking_rules_data,
       count_comparisons_from_blocking_rule,
       n_largest_blocks,
   )
   # All functions require keyword arguments (table_or_tables=, blocking_rules=, db_api=, link_type=)
   # The returned DataFrame uses 'cumulative_rows' (not 'cumulative_comparisons')
   ```
3. **Derived/custom blocking rules** — three approaches, all public API:
   ```python
   # SQL expressions in block_on()
   block_on("substr(surname, 1, 3)")

   # ColumnExpression for dialect-agnostic transforms
   from splink import ColumnExpression
   block_on(ColumnExpression("dob").substr(1, 4))

   # CustomRule for full SQL join conditions
   from splink.blocking_rule_library import CustomRule
   CustomRule("split_part(l.email, '@', 1) = split_part(r.email, '@', 1)")
   ```
4. **Diminishing returns** — each additional rule adds fewer new pairs; stop when marginal gain is small
5. **Never block on columns you're comparing fuzzily** as your only blocking rule — you'll miss the very matches fuzzy comparison is meant to catch

### Additional Comparisons Available
```python
cl.EmailComparison("email")                      # Compares username and domain separately
cl.NameComparison("first_name")                   # Jaro-Winkler + dmeta phonetic
cl.DamerauLevenshteinAtThresholds("col", [1, 2])  # Handles transpositions
cl.JaccardAtThresholds("col", [0.9, 0.7])         # Token overlap for longer text
cl.DistanceInKMAtThresholds("lat", "lng", [1, 5]) # Geographic distance
```

### Built-in Datasets
```python
from splink import splink_datasets
splink_datasets.fake_1000      # 1,000 records, ~250 entities (good for learning)
splink_datasets.historical_50k # 50,000 records, ~5,000 entities (realistic scale)
splink_datasets.febrl3          # 5,000 records, 2,000 entities (addresses)
```
Note: These are downloaded from GitHub. macOS requires SSL certificates installed — see README.

### Visualisations
```python
linker.visualisations.match_weights_chart()              # Column importance
linker.visualisations.m_u_parameters_chart()              # Raw m/u probabilities
linker.visualisations.match_weights_histogram(results)    # Score distribution
linker.visualisations.waterfall_chart(records)            # Per-pair score breakdown
linker.visualisations.comparison_viewer_dashboard(results) # Interactive pair inspector
linker.visualisations.cluster_studio_dashboard(...)        # Interactive cluster viewer
```
The waterfall chart requires `retain_intermediate_calculation_columns=True` and `retain_matching_columns=True` in `SettingsCreator`.

### Common Pitfalls
- Forgetting to set `input_is_string=True` on date comparisons when dates are strings
- Using too-aggressive blocking that drops true matches (low recall)
- Using too-loose blocking that creates millions of pairs (slow, OOM)
- Not training with multiple blocking rules — each EM pass only estimates parameters for non-blocked columns
- Setting match probability threshold too low for clustering (creates mega-clusters)
- Waterfall chart fails without `retain_intermediate_calculation_columns=True` in settings
- `splink_datasets` downloads fail on macOS without SSL certificates installed
- **Always use public API imports** — `splink.blocking_analysis`, `splink.blocking_rule_library`, not `splink.internals.*`. Internal APIs can break between minor versions and won't appear in docs.
- **Altair/Decimal bug**: Splink's `match_weights_histogram` puts `Decimal` values from DuckDB into the chart spec, which Altair's JSON serializer can't handle. Use the `fix_chart_decimals()` helper defined in `02_comparison_functions.ipynb` to convert them. Pinned to altair 5.x (6.x has the same issue).

## Working Conventions

- **Notebook naming**: Prefix with a number for ordering (`01_`, `02_`, etc.)
- **Memory directory**: Store learnings, experimental results, and context notes in `memory/` as markdown files. These persist across sessions to build cumulative knowledge.
- **requirements.txt**: Update via `pip freeze > requirements.txt` after installing new packages
- **Data**: For small datasets, generate inline in notebooks. For larger ones, save to a `data/` directory.

### Evaluation Pattern
When evaluating clustering results against ground truth, Splink's clustering output passes through all original columns — including the `cluster` ground truth column. Use rename, not merge:
```python
# CORRECT — rename columns already present in clustering output
eval_df = clusters_df.rename(columns={'cluster': 'true_entity', 'cluster_id': 'predicted_cluster'})

# WRONG — merging creates cluster_x / cluster_y duplicates
eval_df = clusters_df.merge(df[['unique_id', 'cluster']], on='unique_id')
```

### Training Tips
- Use `fix_u_probabilities=False` in EM for more accurate estimates when the dataset is large enough
- Use `max_pairs=1e8` for u estimation on larger datasets for better coverage
- For custom SQL-based blocking: use `block_on("sql_expr")`, `CustomRule`, or `ColumnExpression` (see Blocking Strategy Guidelines above)

## Notebook Inventory

| Notebook | Focus | Dataset |
|----------|-------|---------|
| `01_getting_started` | Full pipeline overview: ER concepts, Fellegi-Sunter, blocking, training, prediction, clustering, evaluation | `fake_1000` |
| `02_comparison_functions` | String distance functions, specialized comparisons, impact on accuracy | `fake_1000` |
| `03_blocking_strategies` | Blocking rule types, measuring recall, derived column blocking, accuracy comparison | `fake_1000` |
| `04_scaling_up` | Working at realistic scale, blocking importance, performance tips | `historical_50k` |
| `05_linking_datasets` | `link_only` vs `link_and_dedupe` vs `dedupe_only` modes | `fake_1000` (split) |

## When Adding New Notebooks

- Start with a markdown cell explaining what the notebook covers and why
- Include inline comments explaining Splink-specific concepts
- Show visualizations (match weights chart, waterfall chart, m/u chart) whenever training a model
- End with a "Next Steps" section pointing to further exploration
