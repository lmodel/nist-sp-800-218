---
type: Service
id: https://w3id.org/lmodel/nist-sp-800-218/knowledge/workflows/lint-and-docs
genre: reference
title: Lint & docs (lint-and-docs.yaml)
description: "The Lint & docs workflow, `.github/workflows/lint-and-docs.yaml`: on a push to main, every pull request, a Monday 06:00 UTC schedule and by hand, four jobs run ShellCheck, actionlint, the word budgets of CONTRIBUTING.md (1000) and SECURITY.md (900), and markdownlint, lychee and codespell over the Markdown."
resource: .github/workflows/lint-and-docs.yaml
sources:
  - id: lint-and-docs.yaml
    resource: .github/workflows/lint-and-docs.yaml
    title: the header comment, the on key and the jobs
  - id: lychee.toml
    resource: lychee.toml
    title: the hosts pacing and the exclude list
generated:
  by: process:ktl-librarian
  at: "2026-12-30T13:05:29Z"
status: draft
verified:
  - by: process:ktl-librarian
    at: "2026-10-30T09:17:17Z"
---

# Lint & docs (lint-and-docs.yaml)

`.github/workflows/lint-and-docs.yaml` is the workflow named "Lint & docs". It runs on a push to `main`, on every pull request, every Monday at 06:00 UTC and by hand.[^lint-and-docs.yaml] Each of its four jobs reads the checkout only. `lint-scripts` runs ShellCheck, and `lint-workflows` runs actionlint. `word-budgets` holds CONTRIBUTING.md to 1000 words and SECURITY.md to 900. `validate-markdown` runs markdownlint against `.markdownlint-cli2.jsonc` and codespell over every tracked Markdown file. It runs lychee against `lychee.toml`, with this repository's own links on `main` checked against the checkout; when the first pass finds a broken link it waits sixty seconds and checks every link again, and only the second pass can fail the job. A link that still answers 503 from `raw.githubusercontent.com` after both passes is a warning on the run's summary, not a failure, and `lychee.toml` paces requests to `github.com` and `raw.githubusercontent.com` and excludes the badge services that time out for a CI runner.[^lychee.toml]

[^lint-and-docs.yaml]: .github/workflows/lint-and-docs.yaml, the header comment, the on key and the jobs

[^lychee.toml]: lychee.toml, the hosts pacing and the exclude list
