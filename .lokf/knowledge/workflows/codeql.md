---
type: Service
id: https://w3id.org/lmodel/nist-sp-800-218/knowledge/workflows/codeql
genre: reference
title: CodeQL (codeql.yml)
description: "The CodeQL workflow, `.github/workflows/codeql.yml`: on a push to main, every pull request, every Wednesday at 03:41 UTC and by hand, its one job scans the Python, the JavaScript and TypeScript, and the workflows themselves with GitHub's CodeQL, one matrix run per language, and adds each finding to code scanning."
resource: .github/workflows/codeql.yml
sources:
  - id: codeql.yml
    resource: .github/workflows/codeql.yml
    title: the header comment, the on key and the job
generated:
  by: process:ktl-librarian
  at: "2026-12-30T13:05:29Z"
status: draft
---

# CodeQL (codeql.yml)

`.github/workflows/codeql.yml` is the workflow named "CodeQL". It runs on a push to `main`, on every pull request, every Wednesday at 03:41 UTC and by hand.[^codeql.yml] Its one job, `analyze`, holds `contents: read` and `security-events: write`, and runs once for each of three languages in its matrix: `actions`, `javascript-typescript` and `python`. Each run reads the code without building or running it, `build-mode: none`, and adds its findings to GitHub's code scanning alerts, under the category `/language:<language>`.

[^codeql.yml]: .github/workflows/codeql.yml, the header comment, the on key and the job
