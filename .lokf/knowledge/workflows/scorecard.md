---
type: Service
id: https://w3id.org/lmodel/nist-sp-800-218/knowledge/workflows/scorecard
genre: reference
title: Scorecard (scorecard.yml)
description: "The Scorecard workflow, `.github/workflows/scorecard.yml`: on a push to main, every Tuesday at 05:17 UTC, and by hand on the default branch, its one job runs the OpenSSF Scorecard and publishes the result the README's badge shows, and adds each finding to code scanning."
resource: .github/workflows/scorecard.yml
sources:
  - id: scorecard.yml
    resource: .github/workflows/scorecard.yml
    title: the header comment, the on key and the job
generated:
  by: process:ktl-librarian
  at: "2026-12-30T13:05:29Z"
status: draft
---

# Scorecard (scorecard.yml)

`.github/workflows/scorecard.yml` is the workflow named "Scorecard". It runs on a push to `main`, every Tuesday at 05:17 UTC, and by hand; a manual run goes ahead only on the default branch, since Scorecard's own action accepts a published result from nowhere else.[^scorecard.yml] Its one job, `analysis`, holds `security-events: write` and `id-token: write`, and runs no step but harden-runner, the checkout, Scorecard's own action and the upload of its findings. It publishes the result the README's OpenSSF Scorecard badge shows, and adds each finding to GitHub's code scanning alerts too.

[^scorecard.yml]: .github/workflows/scorecard.yml, the header comment, the on key and the job
