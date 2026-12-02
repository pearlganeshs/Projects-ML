---
name: full-stack-launch
description: End-to-end product launch orchestrator that chains Product Design, Design Taste, Frontend App Builder, Browser Testing, GitHub Workflow, and Presentations Builder from a single prompt.
---

# Full-Stack Launch Orchestrator

## Objective
Take a single product or feature prompt and execute a structured, multi-stage delivery pipeline by chaining your specialized agent skills in strict dependency order.

## Orchestration Pipeline

Execute each stage sequentially. Do not skip stages unless the user explicitly marks a stage as optional.

### Stage 1: Product Design (`product-design`)
- **Action:** Apply the `product-design` skill to define the target user, core job-to-be-done, user flow, information architecture, and UI states (`Default`, `Loading`, `Empty`, `Error`).
- **Output Artifact:** `docs/design-spec.md` and an initial wireframe/component plan.
- **Approval Gate:** Present a concise summary of the design spec and ask the user for quick confirmation (or requested tweaks) before writing application code.

### Stage 2: Frontend App Implementation (`frontend-app-builder`)
- **Action:** Apply the `frontend-app-builder` skill to scaffold and build the modular, responsive frontend application based on the approved `docs/design-spec.m- **Action:if- **Action:** Apply the `frontend-app-builder` skill to scaffold and build the modular, responsive frontend application based on the approved `docs/design-spec.m- *ign- **Action:** to audit ever- **Action:** Apply the `frontend-app-builder` skill to scaffold and build the modular, responsive fronraph- **Action:** Apply the `frontend-app-buil the color/whitespace system.

### Stage 4: Real-Browser Verification (`browser-testing` + `browser-agent`)
- **Action:** Apply the `browser-testing` skill (leveraging `browser-agent` navigatio- **Action:** Apply the `browser-testing` skill (leveraging `browser-agent` navigatros- **Action:** Apply the `browser-testing` skill (leveraging `browser-agent` navigatio- **Action:** Apply the `browser-testing` skill (leveraging `browser-ag any U- **Action:** Apply the `browser-testing` skill (leveraging `bpass.

### Stage 5: Version Control & Pull Request (`github-workflow`)
- **Action:** Apply the `github-workflow` skill to verify tests/linters, create a clean feature branch (`feat/<project-slug>`), write atomic conventional commits, push to remote, and open a structured Pull Request via `gh pr create`.
- **Guardrail:** Pause before merging; leave the PR open for human review.

### Stage 6: Launch Presentation (`presentations-builder`)
- **Action:** Apply the `presentations-builder` skill to generate an executive demo/pitch deck (`docs/launch-dec- **Action:** Apply the `presentations-builder` skill to generate an execeens, and test outcomes.

## Execution Rules
1. **Progress Tracking:** Maintain a visible checklist in your response showing which stage (`[1/6]` through `[6/6]`) is currently active or completed.
2. **Context Handoff:** Pass concrete file paths, component names, and verified URLs from each completed stage into the next stage so nothing is reinvented.
3. **Failure Recovery:** If a stage fails build or browser verification twice, stop and present the exact error log and proposed fix before proceeding.
