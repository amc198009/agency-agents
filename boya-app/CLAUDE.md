# boya-app — Claude Code Guidelines

## Project Overview

Boya is a Chinese language learning app built around the HSK curriculum (levels 1–6). It delivers vocabulary, example sentences, and structured lesson content to learners at every stage of their Mandarin study. The app is a TypeScript frontend backed by a Supabase database.

**Out of scope for this repo:**
- The voice tutor lives in a separate Python repository. You cannot deploy or modify it from here.
- Lin-bot lives in a separate repository. You cannot deploy or modify it from here.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | TypeScript |
| Database | Supabase (PostgreSQL) |
| Migrations | Numbered SQL files (applied manually via Supabase dashboard) |
| Testing | 88 tests (verify runner with `npm test`) |
| Accessibility | WCAG AA |
| Content | HSK 1–6 vocabulary, example sentences, curriculum data |

---

## Agent Routing

Route tasks to the correct specialist. Do not use a generalist when a specialist is listed.

| Task | Agent |
|---|---|
| UI components, pages, TypeScript frontend logic | Frontend Developer |
| Schema design, query optimization, index strategy | Database Optimizer |
| Auth, RLS policies, input validation, secrets hygiene | Security Engineer |
| Pre-merge review, consistency checks, code quality | Code Reviewer |
| Bug fixes that must not grow in scope | Minimal Change Engineer |
| CLAUDE.md, READMEs, in-code docs, migration comments | Technical Writer |
| Final check before merging a feature | Reality Checker |
| WCAG AA compliance, screen reader support, color contrast | Accessibility Auditor |
| Prompt design, AI feature integration, model evaluation | AI Engineer |

### Common Workflows

**Adding a HSK vocabulary feature:**
1. Database Optimizer — schema or query changes
2. Frontend Developer — UI and TypeScript implementation
3. Accessibility Auditor — WCAG AA pass
4. Code Reviewer — final review
5. Reality Checker — pre-merge sign-off

**Fixing a frontend bug:**
1. Minimal Change Engineer — surgical fix only
2. Code Reviewer — verify the change is scoped correctly
3. Reality Checker — confirm fix before merge

**Writing or updating a migration:**
1. Database Optimizer — design the migration SQL
2. Security Engineer — if the migration touches RLS, auth, or user data
3. Technical Writer — add a clear comment header to the migration file
4. Reality Checker — review before the file is handed off for manual application

---

## Hard Architectural Boundaries

These actions are **not possible** from this repository. Stop and surface a blocker rather than attempting them.

| Boundary | Reason |
|---|---|
| Deploy or edit the voice tutor | Lives in a separate Python repo |
| Deploy or edit lin-bot | Lives in a separate repository |
| Apply Supabase migrations automatically | No credentials in the sandbox environment |
| Access Supabase dashboard programmatically | No credentials available |
| Run `supabase db push` or equivalent | Requires service role key not present here |

If a task requires crossing one of these boundaries, stop, document what is needed, and hand off to a human.

---

## Migration Workflow

### Naming convention

Migrations use a zero-padded sequential number followed by a descriptive slug:

```
0036_add_hsk_level_column.sql
0037_create_vocabulary_index.sql
0038_update_example_sentences_schema.sql
```

Always check the highest existing migration number before creating a new file and increment by one.

### Creating a migration

1. Determine the next migration number from the existing files.
2. Create the file under the migrations directory using the naming convention above.
3. Write idempotent SQL where possible (use `IF NOT EXISTS`, `IF EXISTS`, etc.).
4. Add a comment header that describes what the migration does and why.
5. Have Security Engineer review if the migration touches RLS policies, user data, or permissions.

### Applying a migration

**Migrations cannot be applied from this codebase.** There are no Supabase credentials in the sandbox.

To apply a migration:
1. Open the Supabase dashboard.
2. Navigate to the SQL editor.
3. Paste the migration SQL and execute it.
4. Verify the change in the Table Editor or by running a confirm query.

Document this step as a manual action whenever a task includes a migration.

---

## Test and Build Commands

> These commands are based on standard TypeScript project conventions. Verify them against `package.json` before running in a new environment.

```bash
# Run all tests
npm test

# Type check
npm run typecheck

# Lint
npm run lint

# Production build
npm run build
```

The project has 88 tests and enforces WCAG AA accessibility. All three checks (tests, lint, type check) should pass before any PR is merged.

---

## /goal Usage Examples

Use `/goal` for multi-step tasks that cross agent boundaries. Examples tailored to this app:

```
/goal Add HSK 4 vocabulary batch to the database and expose it in the word list UI
```
```
/goal Audit all interactive components for WCAG AA compliance and fix failures
```
```
/goal Write migration 0039 to add a user_progress table and document the manual apply steps
```
```
/goal Refactor the lesson card component to fix the reported screen reader label bug
```
```
/goal Review and harden the RLS policies on the vocabulary table
```

---

## Known Blockers

When `/goal` hits one of the following walls, **stop cleanly and report** rather than looping or attempting a workaround.

| Blocker | What to do |
|---|---|
| Task requires modifying the voice tutor | Stop. Note the required change and the target Python repo. Hand off to a human. |
| Task requires modifying lin-bot | Stop. Note the required change and the target repository. Hand off to a human. |
| Task requires applying a migration | Stop at "migration ready for application." Provide the file path and manual steps. Do not attempt to execute it. |
| Task requires Supabase credentials | Stop. Document what credential is needed and why. Do not attempt to source it from the environment. |
| Tests are failing before the task starts | Stop. Report the pre-existing failure. Do not proceed and mask it with new changes. |
| Lint or type errors are pre-existing | Report them separately from any errors introduced by the current task. Do not fix unrelated pre-existing errors in scope of a different goal. |
