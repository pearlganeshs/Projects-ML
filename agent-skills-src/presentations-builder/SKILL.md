---
name: presentations-builder
description: Create structured pitch decks, technical proposals, and course presentations from codebases, docs, or prompts.
---

# Presentations Builder

## Objective
Generate clear, persuasive, visually structured presentations tailored to the target audience and delivery format.

## Execution Steps
1. **Define Deck Outline:** Structure the narrative arc before generating slides:
   - **Title & Hook** (Problem / Opportunity)
   - **Core Solution / Architecture**
   - **Key Features / Workflow Walkthrough**
   - **Proof / Metrics / Demo Highlights**
   - **Next Steps / Call to Action**
2. **Enforce Slide Clarity:** Limit each slide to **1 core takeaway**, max **3–5 concise bullets** (under 12 words each), and clear speaker notes.
3. **Generate Output:**
   - For `.pptx` deliverables: Write and run a `python-pptx` script using clean typography, consistent margins, and structured layouts (tables, diagrams, callout boxes).
   - For web/code presentations: Generate an interactive Slidev or Reveal.js deck.
4. **Inspect & Deliver:** Verify no text overflows or overlapping elements exist and provide the file path to the generated deck.
