# Operating Model

## When To Use This Kit

Use AI Doc DevKit when:

- a feature idea is still raw
- an existing feature spec is incomplete
- a flow needs to be derived from a feature
- a story pack needs to be generated from approved scope
- documentation drift is blocking development

## When Not To Use It

Do not use the kit to:

- replace product strategy
- invent unsupported technical constraints
- generate implementation tasks from unstable scope
- make clinical or regulated claims without explicit product input

## Documentation Lifecycle

1. Capture or refine the feature spec.
2. Create one or more user flows.
3. Generate a story pack.
4. Record major decisions if needed.
5. Run sync checks before implementation begins.

## Quality Gates

### Feature Ready Gate

The feature should have:

- a clear problem
- a target user
- goals
- scope boundaries
- functional requirements

### Flow Ready Gate

The flow should have:

- a single user goal
- a trigger
- a success state
- failure or fallback paths

### Story Ready Gate

Stories should only be created when:

- scope is stable enough to implement
- key edge cases are known
- acceptance criteria can be written concretely

## Update Policy

- create new docs when no matching file exists
- update only impacted sections when a file already exists
- preserve approved content by default
- keep unresolved items visible as open questions
