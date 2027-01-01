---
type: Dataset
id: https://w3id.org/lmodel/nist-sp-800-218/knowledge/datasets/generated-artefacts
genre: reference
title: Generated artefacts
description: "What the LinkML generators and `lokf adapt` write from the schema: `project/` (JSON Schema, OWL, SHACL, ShEx, JSON-LD, GraphQL, protobuf, SQL, TypeScript, Excel and Java from `gen-project`, plus a merged LinkML YAML and RDF Turtle from `project.justfile`'s own recipes), the Python dataclasses and Pydantic models in `src/nist_sp_800_218/datamodel/`, `docs/schema/` and `docs/elements/`, and `.lokf/schema/nist-sp-800-218.yaml`. None is edited by hand."
resource: project
isPartOf:
  - https://w3id.org/lmodel/nist-sp-800-218/knowledge/datasets/nist-sp-800-218-linkml-schema
sources:
  - id: justfile
    resource: justfile
    title: the gen-project, gen-doc and test recipes
  - id: generators.yaml
    resource: .linkml/generators.yaml
    title: the generators' settings
  - id: project
    resource: project
    title: the generated folders
  - resource: src/nist_sp_800_218/datamodel
    title: the Python models
  - resource: docs/schema
    title: the YAML gen-doc writes
  - id: pre-commit-config.yaml
    resource: .pre-commit-config.yaml
    title: the exclude pattern
  - id: project.justfile
    resource: project.justfile
    title: the gen-merged-schema and gen-rdf recipes
generated:
  by: process:ktl-librarian
  at: "2026-12-30T13:05:29Z"
status: draft
verified:
  - by: process:ktl-librarian
    at: "2026-10-30T09:20:58Z"
---

# Generated artefacts

Every file here is generated from `src/nist_sp_800_218/schema/nist_sp_800_218.yaml`, so a change starts in the schema and the recipes rewrite the rest.

`just gen-project` runs `gen-project` with `.linkml/generators.yaml` into `project/`, moves the Python dataclasses into `src/nist_sp_800_218/datamodel/`, and writes the Pydantic models beside them. It then runs `gen-java`, `gen-typescript` and `gen-owl` on their own, because, as its comment says, some generators ignore the configuration or cannot create their folders.[^justfile] `.linkml/generators.yaml` leaves out the Markdown generator and merges imports for the others.[^generators.yaml] `project/` holds a folder each for Excel, GraphQL, Java, JSON-LD, JSON Schema, OWL, the prefix map, protobuf, SHACL, ShEx, SQL and TypeScript, written by `just gen-project`.[^project] `project.justfile` writes two more on its own: `linkml`, one LinkML YAML file with every import merged, by `gen-merged-schema`, and `rdf`, the schema as Turtle, by `gen-rdf`, since `gen-project`'s own RDF generator is switched off in LinkML.[^project.justfile] The Java folder holds one class per schema class, six in all.

`just gen-doc` writes `docs/schema/nist_sp_800_218.yaml` and the element pages under `docs/elements/`, which git ignores and the website builds. `just lokf-adapt` writes `.lokf/schema/nist-sp-800-218.yaml`. `just test` regenerates the dataclasses too, and the only change it then leaves is the generation date in their header.

The pre-commit hooks leave these folders alone, with NIST's catalog copy, the neighbours' copies and the sidecar's scripts, because no hook may rewrite a file the repository does not write by hand.[^pre-commit-config.yaml]

[^justfile]: justfile, the gen-project and gen-doc recipes
[^generators.yaml]: .linkml/generators.yaml, excludes and generator_args
[^project]: project, its folders
[^pre-commit-config.yaml]: .pre-commit-config.yaml, the exclude pattern and its comment

[^project.justfile]: project.justfile, the gen-merged-schema and gen-rdf recipes
