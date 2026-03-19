# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

skill-creator is an AI-powered tool for creating, improving, testing, and evaluating Claude Code skills. It provides a complete iterative workflow: draft a skill → write test cases → run evaluations → review results → improve → optimize description → package for distribution.

The main skill definition lives in `SKILL.md` (~33KB). This is not a traditional software project — there's no package manager, no test framework, and zero external dependencies (pure Python stdlib).

## Running Scripts

All scripts are run as Python modules from the `skill-creator/` directory:

```bash
# Validate a skill's SKILL.md structure and frontmatter
python -m scripts.quick_validate <skill_directory>

# Package a skill into a distributable .skill file (ZIP format)
python -m scripts.package_skill <path/to/skill-folder> [output-directory]

# Run trigger evaluation (tests if a skill's description triggers for queries)
python -m scripts.run_eval \
  --eval-set <eval-queries.json> \
  --skill-path <path-to-skill> \
  --model <model-id> \
  --runs-per-query 3

# Run optimization loop (iteratively improves description based on trigger evals)
python -m scripts.run_loop \
  --eval-set <trigger-eval.json> \
  --skill-path <path-to-skill> \
  --model <model-id> \
  --max-iterations 5

# Aggregate grading results into benchmark statistics
python -m scripts.aggregate_benchmark <workspace>/iteration-N --skill-name <name>

# Generate interactive HTML eval viewer
python eval-viewer/generate_review.py <workspace> --skill-name "my-skill" --benchmark <workspace>/benchmark.json
```

## Architecture

### Core Workflow (orchestrated by SKILL.md instructions)

1. **Capture intent** → interview user about what the skill should do
2. **Draft skill** → write SKILL.md with frontmatter (name, description) and body instructions
3. **Write test cases** → create eval prompts as JSON (`evals.json`)
4. **Run tests** → execute with-skill and without-skill baselines via parallel subagents
5. **Evaluate** → review outputs in the HTML viewer, grade with grader subagent
6. **Iterate** → improve skill based on metrics and feedback
7. **Optimize description** → refine triggering accuracy with train/test split
8. **Package** → create `.skill` file for distribution

### Key Directories

- `scripts/` — Python utilities for validation, evaluation, optimization, benchmarking, and packaging
- `agents/` — Markdown instructions for specialized subagents (grader, comparator, analyzer)
- `eval-viewer/` — Web-based HTML UI for reviewing evaluation results and benchmarks
- `references/schemas.md` — JSON schema definitions for all data formats (evals, grading, benchmark, etc.)
- `assets/` — Static HTML templates

### Script Roles

- `utils.py` — Parses SKILL.md frontmatter (name, description) with YAML multiline scalar support
- `quick_validate.py` — Validates SKILL.md structure: required fields, kebab-case naming, length limits (name ≤64, description ≤1024)
- `run_eval.py` — Tests skill triggering via `claude -p` subprocess with `ProcessPoolExecutor` parallelism
- `improve_description.py` — Uses `claude -p` to refine descriptions based on failed/false triggers
- `run_loop.py` — Orchestrates eval→improve iterations with 60/40 train/test split to prevent overfitting
- `aggregate_benchmark.py` — Computes pass rates, mean/stddev/min/max across grading runs
- `generate_report.py` — Produces HTML reports of optimization progress
- `package_skill.py` — Creates `.skill` ZIP files, excluding `evals/`, `__pycache__`, build artifacts

### Design Decisions

- **No external dependencies**: All scripts use Python stdlib only, minimizing installation friction
- **Subprocess-based evaluation**: Uses `claude -p` CLI rather than API calls directly — no API key needed
- **Train/test split**: Description optimization uses 60/40 split to avoid overfitting to eval set
- **Blind comparison**: Optional A/B testing via comparator agent that doesn't know which skill version is which
- **Progressive disclosure in skills**: Metadata (always loaded) → SKILL.md body (on trigger) → bundled resources (on demand)
