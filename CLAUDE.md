# CLAUDE.md

## Project Overview

Splink entity resolution tutorial/learning repository. See `AGENTS.md` for detailed agent guidance, domain context, API patterns, and working conventions.

## Quick Reference

- Activate venv: `source .venv/bin/activate`
- Run notebooks: `jupyter notebook`
- After installing packages: `pip freeze > requirements.txt`

## Key Rules

- This is a learning project — favor explanation and experimentation over production patterns
- Always read `AGENTS.md` for domain context and Splink API patterns before making changes
- Store accumulated learnings and context in `memory/` as markdown files
- Notebooks are the primary artifact; name them with numeric prefixes (`01_`, `02_`, etc.)
- Use DuckDB backend unless explicitly told otherwise
