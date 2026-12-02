---
name: frontend-app-builder
description: Build a complete, modular, responsive frontend application from approved designs or specifications.
---

# Frontend App Builder

## Objective
Translate UI designs and product specs into a clean, type-safe, responsive frontend application ready for testing.

## Execution Steps
1. **Inspect Workspace:** Detect existing framework, package manager, styling library (e.g., Tailwind CSS), and directory conventions before scaffolding.
2. **Architect Structure:** Organize code cleanly into `components/`, `pages/` (or `app/`), `hooks/`, `lib/`, and `types/`.
3. **Implement Core Flows:** Build reusable, accessible UI components with proper TypeScript interfaces, responsive breakpoints (mobile, tablet, desktop), and realistic mock/API data wiring.
4. **Handle Edge Cases:** Ensure forms include validation, async actions show loading feedback, and empty/error states render gracefully.
5. **Verify Build:** Run the project's type-checker, linter, and production build command (`npm run build` or equivalent) and fix all errors before finishing.

## Guardrails
- Keep components small and single-purpose; avoid monolithic files over 250 lines.
- Ensure keyboard navigation and semantic HTML (`button`, `nav`, `main`, `label`) are used throughout.
