---
type: Service
id: https://w3id.org/lmodel/nist-sp-800-218/knowledge/workflows/knowledge-librarian
genre: reference
title: Knowledge Librarian (knowledge-librarian.yaml)
description: "The Knowledge Librarian workflow, `.github/workflows/knowledge-librarian.yaml`: once `KNOWLEDGE_LIBRARIAN_ENABLED` is true, a scheduled run goes ahead on this repository's own weekday (`KNOWLEDGE_LIBRARIAN_DAY`, or the day its numeric ID picks) and by hand on any day; it runs an agent with the ktl-librarian skill, installed from the `ktl` package `.lokf/pyproject.toml` pins, in a read-only job, applies the patch it writes on a clean runner, and opens a review pull request from a job that runs no agent."
resource: .github/workflows/knowledge-librarian.yaml
sources:
  - id: knowledge-librarian.yaml
    resource: .github/workflows/knowledge-librarian.yaml
    title: the header comment, the on key and the jobs
generated:
  by: process:ktl-librarian
  at: "2026-12-30T13:05:29Z"
status: draft
---

# Knowledge Librarian (knowledge-librarian.yaml)

`.github/workflows/knowledge-librarian.yaml` is the workflow named "Knowledge Librarian". It is inert until the repository variable `KNOWLEDGE_LIBRARIAN_ENABLED` is `true`.[^knowledge-librarian.yaml] Its schedule fires daily at 05:17 UTC, one cron line for each weekday, but a scheduled run only goes ahead on this repository's own day: the day `KNOWLEDGE_LIBRARIAN_DAY` names, or else the day the repository's numeric ID picks, so repositories that share one agent account spread their runs across the week. A run started by hand goes ahead on any day.

Six jobs, for least privilege. `earlier` reads what became of the pull requests this workflow opened before: whether one is still open, and which it proposed that a person closed without merging, so a scheduled run proposes none of that again until it changes. `refresh` runs the agent in the `knowledge-librarian` Environment, under a read-only token with no git credentials on disk. It installs the ktl-librarian skill from the `ktl` package `.lokf/pyproject.toml` pins, skips the agent when `knowledge-report.sh quiet` finds nothing waiting, and enforces the agent's write scope before handing its patch file on. `apply`, on a clean runner the agent never shared, applies that patch with the default branch's own pen, validates the bundle and runs the conventions script. `publish`, which runs no agent, checks the patch again, refuses a `human:` claim or a touch outside the bundle, and pushes the branch and opens the review pull request; the workflow never pushes to the default branch and never merges. `record` writes a run record of what happened, and `keep` commits it to the branch `knowledge-run-records` under `.lokf/runs/`.

[^knowledge-librarian.yaml]: .github/workflows/knowledge-librarian.yaml, the header comment, the on key and the jobs
