# `/sync-docs`

## Purpose

Detect and reconcile drift between feature specs, flows, story packs, and decision logs.

## Inputs

- target feature or document set

## Checks

- missing related docs
- stale scope
- missing acceptance coverage
- missing failure paths
- blocking open questions

## Outputs

- safe doc updates
- sync summary

## Guardrails

- prefer precise updates over broad rewrites
- preserve approved decisions
- surface remaining review items clearly
