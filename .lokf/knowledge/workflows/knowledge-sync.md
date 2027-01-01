---
type: Service
id: https://w3id.org/lmodel/nist-sp-800-218/knowledge/workflows/knowledge-sync
genre: reference
title: Knowledge sync (knowledge-sync.yaml)
description: "The Knowledge sync workflow, `.github/workflows/knowledge-sync.yaml`: each day at 04:10 UTC and by hand, it moves the sidecar's copies and the skills pin to the newest Knowledge Trust Ladder release through one pull request, opened with the `KNOWLEDGE_SYNC_TOKEN` secret, and holds any change to a workflow file as an artifact for a person to apply by hand."
resource: .github/workflows/knowledge-sync.yaml
sources:
  - id: knowledge-sync.yaml
    resource: .github/workflows/knowledge-sync.yaml
    title: the header comment, the on key and the jobs
generated:
  by: process:ktl-librarian
  at: "2026-12-30T13:05:29Z"
status: draft
---

# Knowledge sync (knowledge-sync.yaml)

`.github/workflows/knowledge-sync.yaml` is the workflow named "Knowledge sync". It runs each day at 04:10 UTC and by hand, optionally for a named `tag`, so a release reaches this host within a day.[^knowledge-sync.yaml]

Four jobs. `earlier` reads the pin in `.lokf/pyproject.toml`, the newest release, and the state of this workflow's own branch and last pull request, under a token that reads the repository and its pull requests. `sync` runs the sync script with a read-only token and no git credentials on disk, and hands its change on as a patch artifact with its SHA-256. `lock` checks that patch again with the default branch's own copy of the script and has uv resolve its lock from the index, under a token that still cannot write. `publish` takes the patch by its digest, applies it with the default branch's script, which keeps every workflow file as it is here, and opens or refreshes one pull request with the `KNOWLEDGE_SYNC_TOKEN` secret; without that secret the run still attaches the patch and writes the summary, but opens nothing. A change a release brings to a workflow file is never pushed: `publish` attaches it as the artifact `knowledge-sync-workflows` for a person to read and apply by hand, since a token that can push to a branch a workflow runs on could read every repository secret.

One pull request at a time, refreshed until it is merged: a later run that finds a newer release replaces the branch's commits with a sync to that release. What a person closed without merging is not proposed again by the schedule until the release or the pin changes.

[^knowledge-sync.yaml]: .github/workflows/knowledge-sync.yaml, the header comment, the on key and the jobs
