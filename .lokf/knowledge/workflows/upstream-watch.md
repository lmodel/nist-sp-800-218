---
type: Service
id: https://w3id.org/lmodel/nist-sp-800-218/knowledge/workflows/upstream-watch
genre: reference
title: Upstream watch (upstream-watch.yaml)
description: "The Upstream watch workflow, `.github/workflows/upstream-watch.yaml`: every Monday at 07:00 UTC and by hand, its ssdf-catalog job runs `scripts/check_upstream_release.py` against NIST's editions and usnistgov/oscal-content; on a finding it opens or updates the issue titled Upstream watch: NIST's SSDF has changed, closes that issue once the check passes again, and tolerates one week where a source does not answer before counting that as a finding."
resource: .github/workflows/upstream-watch.yaml
sources:
  - id: upstream-watch.yaml
    resource: .github/workflows/upstream-watch.yaml
    title: the header comment, the on key and the jobs
generated:
  by: process:ktl-librarian
  at: "2026-12-30T13:05:29Z"
status: draft
---

# Upstream watch (upstream-watch.yaml)

`.github/workflows/upstream-watch.yaml` is the workflow named "Upstream watch". It runs every Monday at 07:00 UTC and by hand, since nothing in a pull request can change what it checks.[^upstream-watch.yaml] Its one job, `ssdf-catalog`, reads the checkout, holds `issues: write` and `actions: read`, to read whether a source failed to answer last week, and stops after ten minutes. It runs `scripts/check_upstream_release.py` on the runner's Python. When nothing changed and every source answered, `.github/scripts/report-issue.sh` closes the issue titled "Upstream watch: NIST's SSDF has changed" if one is open. On a finding it opens that issue, or comments on the open one. When a source could not reach doi.org or the GitHub API, it warns and lets the run pass, unless the previous scheduled run met the same failure, in which case it opens or comments on the issue too. [Update the upstream pins](../playbooks/update-upstream-pins.md) says what each finding asks for.

[^upstream-watch.yaml]: .github/workflows/upstream-watch.yaml, the header comment, the on key and the jobs
