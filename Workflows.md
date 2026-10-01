# Workflows

Kristal v6 workflows preserve canonical state while allowing validation, recognition, projection and operational routing to evolve independently.

A common lifecycle is:

```text
source / observation / rule / human or AI work
        ↓
Kristal State
        ↓
validation / recognition / correction / supersession
        ↓
updated or successor Kristal State
        ↓
reader/query/projection
        ↓
optional actionability routing
        ↓
explicit operational owner contract
```

## Key rule

Compilation, validation, recognition, visibility, actionability and execution are different transitions.

A state can exist before validation. A validated assertion may still require human decision. An automatically actionable item still requires the target system's admission/authority.

## Main workflows

- [[Workflow-Build-and-Validate]]
- [[Workflow-Publish-and-Distribute]]
- [[Workflow-Activate-Rollback-Downgrade]]
- [[Workflow-Subsets-Recipes]]
- [[Workflow-Federation-and-Curation]]
