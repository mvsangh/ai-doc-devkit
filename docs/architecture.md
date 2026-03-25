# Architecture

## Objective

AI Doc DevKit provides a standard workflow for using conversational AI to produce reliable product documentation.

## Core Layers

1. Command layer
2. Interview layer
3. Structured data layer
4. Template rendering layer
5. Document sync layer

## Command Layer

The command layer defines intent.

Supported commands:

- `/new-feature`
- `/refine-feature`
- `/create-flow`
- `/create-stories`
- `/sync-docs`

Each command should define:

- required context
- missing-information rules
- output targets
- update guardrails

## Interview Layer

This layer manages clarification.

Rules:

- inspect repo docs first
- ask only missing questions
- keep each question round small
- make assumptions only for non-blocking details
- stop when missing information changes scope or system behavior materially

## Structured Data Layer

Before writing markdown, convert conversation into structured objects.

Primary objects:

- feature intake
- flow generation request
- story generation request
- sync report

This improves:

- consistency across providers
- validation before writing
- compatibility with future automation

## Template Rendering Layer

This layer maps structured data into project docs.

Expected target types:

- feature specs
- user flows
- story packs
- decision logs

Generation rules:

- preserve section order
- keep requirements testable
- surface uncertainty as open questions
- avoid rewriting unrelated sections

## Document Sync Layer

The sync process checks for drift between related docs.

Typical issues:

- feature requirements missing from story packs
- flows missing failure or recovery paths
- stories based on stale scope
- blocking open questions still unresolved

## Provider Adapters

Provider adapters should remain thin.

They may customize:

- prompt framing
- interaction style
- context packaging
- output formatting preferences

They should not customize:

- command meaning
- schema shape
- template structure
- document routing logic

## Evolution Path

### Phase 1

Documentation-only toolkit

### Phase 2

Local CLI that validates JSON and renders files

### Phase 3

Provider runners and automated patch workflows
