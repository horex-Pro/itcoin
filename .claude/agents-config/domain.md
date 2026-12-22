# Domain Docs

How the engineering skills should consume this repo's domain documentation. Single-context repo.

## Before exploring, read these

- **Glossary:** `docs/00-project-overview.md` §7. Use its terms in issue titles, test names and proposals; don't drift to synonyms.
- **Decisions (ADR equivalent):** `docs/16-decisions-and-open-questions.md`. Grep for the D-xxx IDs that touch your area. docs/16 wins over every other doc.

## Never create GLOSSARY.md or docs/adr/

`docs/` is spec-only and must never be edited (see `CLAUDE.md`). If a term is missing from the glossary or a decision is missing from docs/16, stop and ask the owner. Don't create files to record it.

## Flag decision conflicts

If your output contradicts a docs/16 decision, say so explicitly rather than silently overriding, e.g.:

> _Contradicts D-042 (…), but worth reopening because…_
