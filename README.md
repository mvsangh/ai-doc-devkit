# AI Doc DevKit

AI Doc DevKit is a reusable development kit for conversational requirement intake and structured documentation generation.

It helps teams use AI providers such as Codex, Claude, and others to collect feature requirements, refine ambiguous ideas, and generate consistent product documentation before implementation starts.

## What It Includes

- reusable command contracts
- structured JSON schemas for requirement intake and document sync
- markdown templates for feature specs, user flows, story packs, and decision logs
- shared prompt rules with provider-specific wrappers
- example project setup using TrophoSense Mobile

## Primary Goal

Turn unstructured product discussion into controlled documentation updates.

The kit is designed to support:

- new feature intake
- feature refinement
- flow generation
- story generation
- document sync and drift detection

## Design Principles

- provider-agnostic core
- thin provider adapters
- structured data before markdown generation
- deterministic document targets
- low-friction clarification rounds

## Repository Structure

- `docs/` architecture and operating model
- `commands/` command contracts
- `schemas/` machine-readable contracts
- `templates/` reusable markdown templates
- `prompts/` shared and provider-specific prompt assets
- `examples/` example project integrations

## Recommended Workflow

1. Choose a command such as `/new-feature` or `/refine-feature`.
2. Load relevant existing project docs.
3. Ask only the missing high-impact questions.
4. Normalize the answers into a schema object.
5. Render or update the target markdown files.
6. Summarize changes, assumptions, and unresolved gaps.

## Initial Scope

This repo currently defines the contracts and documentation needed to build the toolkit.

The next implementation layer can add:

- a CLI
- schema validation
- markdown rendering
- file patching
- provider-specific runners

## Example Integration

See `examples/trophosense-mobile/` for a concrete example of how a product team can use this dev kit.
