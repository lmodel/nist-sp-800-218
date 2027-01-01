# Change Log

## 2026-12-30

* **Changed**: `project/` also holds `linkml/` and `rdf/`, a merged schema and Turtle that `project.justfile`'s own recipes write; `just gen-project` writes neither.
* **Changed**: `tests/test_watch.py` gained a seventh test, `test_which_failures_mean_no_answer`, that checks which exceptions the watch treats as a source not answering.
* **Changed**: the map now counts eleven workflow files and concepts, since Scorecard and CodeQL joined the nine already named, and names `project.justfile` beside `justfile` as a source of Generated artefacts.
* **Changed**: the website's build tools are pinned by a uv lock, not an npm one, since the site moved to Hugo; `.github/dependabot.yml` now holds five update entries, not four, with the website's own uv entry among them.
* **Changed**: the schedule reads 06:17 UTC, the time the workflow's own cron line gives, not 06:00.
* **Changed**: Knowledge Release also attaches an evidence table of each concept's provenance, and, on a public repository, a signed build-provenance file.
* **Changed**: `validate-markdown` now checks links twice, sixty seconds apart, and treats a persistent 503 from raw.githubusercontent.com as a warning, not a failure; `lychee.toml` paces requests to github.com and raw.githubusercontent.com and excludes badge services that time out for a CI runner.
* **Changed**: the watch now closes its issue once the check passes again, and tolerates one week where a source does not answer before it counts that as a finding.
* **Rewrite**: the workflow now runs daily, on each repository's own weekday, with six jobs (earlier, refresh, apply, publish, record, keep), and installs the librarian skill from the `ktl` package's own pin instead of a `TRUST_LADDER_SKILLS_REF` tag at v0.59.0.
* **Rewrite**: the workflow now runs daily, not weekly, with four jobs (earlier, sync, lock, publish); a workflow-file change is held as an artifact for a person to apply, since the review and push-workflows jobs it used to have are gone.
* **Added**: Scorecard (scorecard.yml), from `.github/workflows/scorecard.yml`, which this bundle had not yet named among the workflows.
* **Added**: CodeQL (codeql.yml), from `.github/workflows/codeql.yml`, which this bundle had not yet named among the workflows.

## 2026-11-15

* **Changed**: sources and text follow the move of `.github/release` to `.release`.
* **Changed**: The concepts that state the project's Python floor or its test matrix say 3.11, since the project no longer supports Python 3.10.
* **Changed**: The documentation site describes the Hugo build that replaced the Astro one, and the values and redirects `website/site.toml` holds.
* **Changed**: The concepts that cite the knowledge website describe the Hugo site that replaced the Astro one, set by `website/site.toml`.

## 2026-11-06

* **Changed**: `lokf.yaml` and `nist-sp-800-218.yaml` moved into `.lokf/schema/`, where KTL v0.62.0 keeps a sidecar's schema files, and the concepts that name them follow.

## 2026-10-30

* **Changed**: Semantic release says that the release job installs its tools from `.github/release/package-lock.json`.
* **Changed**: Security policy counts the release tools' npm lock among what Dependabot keeps current.
* **Changed**: License and attribution names the knowledge bundle's CC BY 4.0 licence, as the README now does.
* **Changed**: Knowledge sources maps `.github/release/` to the Semantic release concept.
* **Changed**: Test data and tests now says each counter-example names where it fails, and covers the stubbed watch tests and the oscal mapping check.
* **Changed**: Update the upstream pins now covers the watch's new findings: a dropped folder or file, a moved tag, a file NIST adds, and a check that could not finish.
* **Changed**: Upstream watch now says the job stops after ten minutes and reports a check that could not finish.
* **Changed**: Security policy now says that a ruleset on `main` blocks deletion and force-pushes, as `SECURITY.md` does, and counts four Dependabot entries.
* **Changed**: Documentation site now says the old class pages redirect to their successors' pages.
* **Changed**: Element names and the shared namespace now says the schema rules test checks the oscal mappings.

## 2026-10-29

* **Changed**: the generators' settings moved from `config.yaml` to `.linkml/generators.yaml`.
* **Added**: nist-sp-800-218 LinkML schema, from `src/nist_sp_800_218/schema/nist_sp_800_218.yaml`, its adapt copy and the lokf-adapt recipes.
* **Added**: NIST's SSDF catalog copy, from `src/nist_sp_800_218/schema/oscal-content/`, NOTICE and the watch's pins.
* **Added**: Generated artefacts, from the justfile's recipes, `config.yaml` and `project/`.
* **Added**: Test data and tests, from `tests/`.
* **Added**: NIST SP 800-218, SSDF version 1.1, from NIST's publication pages.
* **Added**: NIST's SSDF project page, from <https://csrc.nist.gov/projects/ssdf>.
* **Added**: Scope, influences and mappings, from the README, the changelog and `docs/about.md`.
* **Added**: Element names and the shared namespace, from `docs/about.md`, the README, `.linkmllint.yaml` and the schema rules test.
* **Added**: Practice group, from NIST's SSDF project page and the class `SsdfPracticeGroup`.
* **Added**: Practice, from NIST's SSDF project page and the class `SsdfPractice`.
* **Added**: Task, from NIST's SSDF project page and the class `SsdfTask`.
* **Added**: Notional implementation example, from NIST's SSDF project page and the class `SsdfImplementationExample`.
* **Added**: Reference (SSDF), from NIST's SSDF project page and the class `SsdfReference`.
* **Added**: Prepare the Organization, the practice group PO, from NIST's catalog copy.
* **Added**: Protect Software, the practice group PS, from NIST's catalog copy.
* **Added**: Produce Well-Secured Software, the practice group PW, from NIST's catalog copy.
* **Added**: Respond to Vulnerabilities, the practice group RV, from NIST's catalog copy.
* **Added**: Regenerate and test after a schema change, from CONTRIBUTING.md and the recipes.
* **Added**: Validate data against the schema, from `docs/index.md`.
* **Added**: Update the upstream pins, from `scripts/check_upstream_release.py` and its tests.
* **Added**: Cut a release, from `.releaserc.json`, the changelog and CONTRIBUTING.md.
* **Added**: AI covenant, from `AI_COVENANT.md`.
* **Added**: License and attribution, from NOTICE, LICENSE and the README.
* **Added**: Security policy, from `SECURITY.md` and the Dependabot settings.
* **Added**: Documentation site, from `website/site.config.mjs` and `website/README.md`.
* **Added**: Build and test (main.yaml), from `.github/workflows/main.yaml`.
* **Added**: Lint & docs (lint-and-docs.yaml), from `.github/workflows/lint-and-docs.yaml`.
* **Added**: Upstream watch (upstream-watch.yaml), from `.github/workflows/upstream-watch.yaml`.
* **Added**: Semantic release (semantic-release.yml), from `.github/workflows/semantic-release.yml`.
* **Added**: Knowledge Registrar (knowledge-registrar.yaml), from `.github/workflows/knowledge-registrar.yaml`.
* **Added**: Knowledge Librarian (knowledge-librarian.yaml), from `.github/workflows/knowledge-librarian.yaml`.
* **Added**: Knowledge Release (knowledge-release.yaml), from `.github/workflows/knowledge-release.yaml`.
* **Added**: Knowledge sync (knowledge-sync.yaml), from `.github/workflows/knowledge-sync.yaml`.
* **Added**: Knowledge website (knowledge-website.yaml), from `.github/workflows/knowledge-website.yaml`.
* **Added**: Knowledge sources map, the bootstrap's map of what each source yields and how to re-check it, with the paths left out on purpose.
* **Removal**: the sidecar's two example services, which the bootstrap's concepts replace.
* **Initialization**: Scaffolded the LOKF bundle for nist-sp-800-218 with placeholder
  services. Real concepts to follow.
