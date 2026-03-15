# Project Setup Context

**Date**: 2026-03-15

## Initial Setup
- Python 3.13.7, Splink 4.0.16, DuckDB 1.5.0, Pandas 3.0.1
- Virtual environment at `.venv/`
- First notebook (`01_getting_started.ipynb`) covers the full Splink pipeline end-to-end

## Sample Data Design
- 10 "clean" records in dataset A, 15 records in dataset B with intentional errors
- Error types included: typos (Jon/John, Garcea/Garcia), nicknames (Mike/Michael, Jenny/Jennifer), missing values, abbreviations (NYC/New York, LA/Los Angeles), transposed digits in dates
- 3 records in dataset B are completely new people (no match in A)
- 2 records in dataset B are second duplicates of existing A records (John Smith, Sarah Jones, Robert Johnson)

## Model Configuration Choices
- Jaro-Winkler for name fields (good for typos/character-level edits)
- DateOfBirthComparison for DOB (handles date-specific patterns)
- ExactMatch for city and email (simple starting point — could upgrade to fuzzy later)
- Four blocking rules for prediction: first_name, surname, dob, email

## Open Questions for Exploration
- How do different string similarity metrics (Levenshtein vs Jaro-Winkler vs Jaccard) affect results?
- What's the optimal match probability threshold for clustering with this data?
- How do blocking strategies trade off recall vs computational cost?
- Would fuzzy blocking (e.g., phonetic codes, first-N-characters) help catch more matches?
