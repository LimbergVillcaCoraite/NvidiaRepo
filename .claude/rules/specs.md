---
description: "How to write and maintain Spec-Driven Development artifacts"
paths:
  - "specs/**"
  - ".specify/**"
---
# Specs (Spec-Driven Development)

- Create and evolve specs with the Spec Kit commands (`/speckit-specify`, `/speckit-clarify`, `/speckit-plan`, `/speckit-tasks`, `/speckit-analyze`, `/speckit-implement`), not by hand-copying templates.
- One folder per feature: `specs/NNN-kebab-name/`. `NNN` is assigned by `/speckit-specify`.
- Keep the template headings from `.specify/templates/`; delete sections that do not apply instead of leaving them empty.
- Do not hand-edit `.specify/scripts/`, `.specify/templates/` or `.claude/skills/speckit-*`; update them by re-running `specify init --here --integration claude --script sh`.
- `spec.md` is the what and why: user stories, acceptance criteria, non-goals. No technology, libraries or file names.
- `plan.md` is the how: architecture, files touched, data/API contract changes, risks, and a Constitution Check.
- `tasks.md` is an ordered checklist small enough for one PR each or grouped by user story; mark `[P]` for tasks that can run in parallel.
- Mark open questions as `[NEEDS CLARIFICATION: …]`. A spec with open markers is not ready for planning.
- When requirements change, update `spec.md` first, then regenerate `plan.md` and `tasks.md`. Never let code drift from the spec silently.
- `.specify/memory/constitution.md` changes need a version bump and their own PR.
