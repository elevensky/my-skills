---
name: yzhd-page-generator
description: This skill should be used when the user asks to "generate a yzhd page", "create a React page with yzhd components", "build a list page", "create a form page", or mentions "yzhd component library", "enterprise UI components", "CRUD page development".
version: 1.0.0
---

# YZHD Page Generator

Generate React pages using the yzhd enterprise component library.

## Core Workflow

1. Gather Requirements - page type, PRD, API, routing
2. Generate Development Plan - create development-plan.md
3. User Confirmation - wait for approval
4. Generate Code - only after confirmation

**Critical**: Never generate code before user confirms.

## Information Gathering

Ask: page type? PRD? API? Route path?

Follow-up: list pages need what operations?

## Progressive Disclosure

| Scenario | Reference |
|----------|-----------|
| List page | references/list-mode.md |
| Form page | references/form-mode.md |
| Table | references/components/table.md |
| Form | references/components/form.md |

## Tech Stack

React 18 + TypeScript + yzhd(Ant Design 5.x)

## Code Standards

- Components: PascalCase | Files: kebab-case | Variables: camelCase
- Import order: React → Third-party → yzhd → Local → Styles

## Additional Resources

See `references/` for detailed templates and patterns.

