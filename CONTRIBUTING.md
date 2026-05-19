# Contributing to GitHEE-UMCU

This guide covers how to keep our shared documentation site up to date. Every repository in this organization contributes to the central docs site at [GitHEE-UMCU.github.io](https://GitHEE-UMCU.github.io).

---

## When you create a new repository

1. **Use the `repo-template`** when creating the repo — it includes all the required files and workflows.
2. **Fill out `repo-manifest.yml`** in the root of your repo (see below).
3. **Write a short `docs/index.md`** describing what the repo does. If you skip this, the `README.md` is used as a fallback.

---

## repo-manifest.yml

This file tells the docs site how to categorize your repository. It lives in the root of every repo.

```yaml
name: "Human-readable name"
description: "One sentence: what this repo does and why."

analysis_type:
  - cost-effectiveness     # Economic evaluation comparing costs and outcomes
  - budget-impact          # Estimating financial impact of a policy or intervention
  - burden-of-disease      # Quantifying disease prevalence, incidence, or impact
  - epidemiology           # Studying disease distribution and determinants
  - literature-review      # Systematic or narrative review of existing evidence
  - data-pipeline          # Cleaning, linking, or transforming data
  - utility                # Reusable functions, tools, or templates

methods:
  - markov                 # State-transition Markov model
  - decision-tree          # Decision tree / decision analytic model
  - survival               # Survival or time-to-event analysis
  - regression             # Regression modelling (any type)
  - descriptive            # Descriptive statistics or reporting
  - other

language:
  - R
  - Python
  - Stata
  - Excel
  - mixed

contact: "Your name or email"
status: active             # active | archived | prototype
```

**Rules:**
- Use only the values listed above — unknown values are silently ignored by the site generator.
- A repo can have multiple values per field (e.g. both `cost-effectiveness` and `markov`).
- Set `status: archived` when a project is no longer maintained.
- Set `status: prototype` for exploratory or unfinished work.

---

## Keeping docs up to date

The docs site updates automatically whenever you push changes to `main` in any of these files:

- `README.md`
- `docs/**`
- `repo-manifest.yml`

You do not need to do anything manually — just push to `main` as normal.

---

## docs/ folder structure

```
docs/
  index.md        ← main landing page for your repo on the docs site
  architecture.md ← how the code is structured (template provided)
  changelog.md    ← history of changes (template provided)
```

You can add any additional Markdown files under `docs/` and they will appear on the site.

---

## Questions?

Check the `repo-template` repository for the full file templates, or contact the organization admin.
