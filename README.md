# requirements-ops

A practical toolkit for converting messy requests into concise, versioned technical requirements.

## Why

In many teams, the hardest part of delivery is not coding. It is turning vague requests, meeting fragments, comments, screenshots, and revisions into a requirement set that engineering can actually build against.

This repository documents a repeatable workflow for that step.

## What is inside

- requirement templates for product and internal tooling tasks
- prompt systems for turning raw input into technical requirements
- a versioning approach for evolving specs over time
- a review checklist for validating requirement quality
- example inputs and outputs

## Target use cases

- product tasks
- internal tools
- integrations
- ops automation
- analyst-driven requirements
- feature refinements after stakeholder feedback

## Core principles

- one task, one spec
- specify what must happen, not implementation trivia
- make acceptance criteria testable
- track requirement changes explicitly
- mark uncertainty instead of hiding it

## Repository structure

```text
.
├── templates/
│   ├── technical_spec.md
│   ├── change_log.md
│   └── review_report.md
├── prompts/
│   └── requirement_writer.md
└── examples/
    └── sample_feature_request.md
```

## Why this is useful

This toolkit is designed for environments where product, analytics, and engineering work close together and requirements often emerge from operations rather than clean upfront discovery.

## License

MIT
