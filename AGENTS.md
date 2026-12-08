# Docs Accessibility Checker: agent guidance

A free, open-source (MIT) Google Workspace add-on that finds and fixes accessibility problems in
Google Docs. TypeScript in `src/`, built into the Apps Script project. `README.md` covers what it
checks, privacy and architecture.

**This repository is public.** Everything written here, including this file, issues and pull
requests, is public.

## Commands

- `npm run build`: build the Apps Script project into `dist/`.
- `npm test`: Vitest.
- `npm run lint`: ESLint and Prettier (`npm run format` to fix).

## Rules

- **WCAG 2.2 AA** for every piece of add-on UI (sidebar, dialogs): semantic HTML first, ARIA only to
  fill gaps, keyboard and screen-reader usable.
- **No real document content, personal data or secrets** in code, tests, fixtures, logs or issues.
  Tests use synthetic documents.
- `.clasp.json` stays untracked.

Maintainers at rsc-media also follow the org-wide agent rules in the private `rsc-media/docs` repo
(`../docs/AGENTS.md`). Outside contributors can ignore that link.
