# AGENTS.md

Read `docs/PROJECT_STANDARDS.md`, `docs/formats.md`, and `docs/placeholder-conventions.md` before changing templates.

- This repository contains starter templates and explanatory examples; it is not a package builder.
- Preserve native ecosystem syntax and distinguish formats that have different semantics.
- Do not invent package names, versions, checksums, URLs, dependencies, maintainer details, or licenses.
- Label placeholders and provisional examples clearly.
- Document the native validation/build command and exactly what it proves.
- Do not claim a template is release-ready merely because it exists.
- Preserve unrelated template content and history.
- For documentation-only changes, update the changelog without changing package implementation or inventing a version bump.
- Perform a read-only audit first and report unverified behavior explicitly.

## Atomic Commit Discipline

Create atomic, fine-grained commits. Every commit MUST contain the smallest logically independent, coherent, and defensible unit of change. Determine commit boundaries by logical changes, NOT file count, line count, directory, or development session. Multiple independent changes in one file MUST be separate commits; one logical change spanning multiple files MAY share a commit. Implement, validate, and commit each independent change before proceeding to the next. Use selective staging, including individual hunks when necessary. Never bundle unrelated changes or accumulate massive diffs into convenience commits. Preserve valid intermediate states wherever practical. Optimize for rollback precision, regression isolation, traceability, and effective `git bisect`, NOT minimizing commit count. When changes cannot reasonably be separated, explain why. When in doubt, separate independent changes.
