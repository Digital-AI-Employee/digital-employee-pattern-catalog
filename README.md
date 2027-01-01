# Digital Employee Pattern Catalog

Reusable patterns for Digital Employee design, deployment, interaction, governance and evolution.

## Scope

**In scope.** Reusable patterns for Digital Employee design, deployment, interaction, governance and evolution. References upstream agent patterns where the pattern is not Digital Employee specific.

**Out of scope.** The Digital Employee concept itself, the specification, and the conformance harness. Those live in `Digital-AI-Employee/digital-employee`, which is the point this repository declares its conformance position against.

**Out of scope.** The general enterprise content of the upstream OpenDEA catalogues named below. Those remain upstream's, and are referenced from here rather than restated.

## What this repository holds today

This repository is a governed shell. It holds its scope statement, its licence and notice, its change request and its CI workflow. It holds no published content yet: the content this repository is scoped for has not been written.

The organisation completeness gate reports this accurately. A repository that satisfies the seven completeness criteria while holding no published content is a repository that is ready to receive content, not one that has content. The gate reports that difference rather than letting a green criterion verdict stand in for a content census.

## Inbound references

- `Digital-AI-Employee/digital-employee` - Canonical concept repository: specification, model, role-category catalog, conformance harness and decision records
- `technehub-labs/dea-catalog-agent-foundry` - the upstream catalogue, cited rather than duplicated

## Outbound references

- `Digital-AI-Employee/digital-employee-reference-architecture` - Reference architecture decomposing the Digital Employee concept into its surfaces and their boundaries

## Governance

- **Conformance position.** `specialisation` against `Digital-AI-Employee/digital-employee`.
- **Change request.** `CR-PATTERN-001` governs this repository's content and is closed.
- **Validation.** CI calls the organisation's shared reusable validation workflow, which also checks this repository against the organisation's conformance rules.
- **Licence.** Content is published under Apache-2.0. A NOTICE file in the organisation's house form accompanies it.
