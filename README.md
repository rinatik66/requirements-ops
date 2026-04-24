# requirements-ops

A practical toolkit for converting messy requests into concise, versioned technical requirements.

## Why this exists

A large amount of delivery friction happens before implementation starts. Requirements arrive as rough messages, screenshots, meeting fragments, revisions, and partially conflicting expectations. Without a system, teams burn time aligning on basics instead of shipping.

This repository captures a repeatable workflow for turning raw input into technical requirements that engineering teams can actually build against.

## What it solves

- vague requests that are hard to implement
- frequent requirement drift after meetings and comments
- weak acceptance criteria
- poor traceability between versions of a spec
- review overhead caused by ambiguity

## What is inside

- templates for product and internal tooling specs
- prompts for requirement drafting
- versioning patterns for evolving requirements
- a review checklist for validating requirement quality
- example raw input for testing the workflow

## Target use cases

- product tasks
- internal tools
- integrations
- ops automation
- analyst-driven requirements
- feature refinements after stakeholder feedback

## Core principles

- one task, one spec
- specify outcomes, not implementation trivia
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

## Positioning

This toolkit is designed for environments where product, analytics, and engineering work closely together and requirements often emerge from operations rather than clean upfront discovery.

## License

MIT
