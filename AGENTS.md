# NoteWise — HW3 Engineering Rules

## Scope and references
Independent HW3 copy of Dyllike3/notewise-p2. Never modify the submitted P2 repository. Read docs/PRD.md, docs/UI-FLOWS.md, docs/ARCHITECTURE.md and the assigned Issue before implementation.

## Stack and structure
Use the pinned lockfile: Node 24, Next.js 16.4.6, React 19.3.1, TypeScript 5.9.3, Tailwind 4.3.5, Supabase JS 2.119.0, Vitest 4.1.12, Playwright 1.65.0.
app/ holds routes and pages; src/components/ holds client UI; src/types/api.ts defines contracts; src/auth/, projects/, captures/, records/ hold server domain/data access; src/ai/ holds the server-only provider adapter; supabase/migrations/ holds additive schema changes; tests/ holds unit, database and browser checks. Keep UI, authorization, persistence and AI separate.

## Naming and code standards
Use kebab-case files, PascalCase components/types, camelCase variables/functions and UPPER_SNAKE_CASE environment names. TypeScript strict; explicit types; avoid any, state mutation, raw HTML and unnecessary dependencies. Follow existing double quotes and semicolons.

## Product and design behavior
A Project contains immutable original Captures and accepted editable Records. Save Capture before AI. AI failure preserves the original. Types: idea, question, decision, task, reference, unsorted. Topic is independent of Type; default maximum four approved Topics plus Unassigned. AI suggests; the owner approves. Never automatically change accepted Records or merge them destructively.
Follow the Capture and start, Persistent Review and Accessible recovery sections in docs/UI-FLOWS.md. Quick Capture uses a labeled textarea, Auto/Preferred/Locked controls, conditional Type selector, submit button and inline feedback. The imported UI reference is src/components/quick-capture.tsx; actual prototype screenshots should be linked separately when supplied.

## Quick Capture contract — Issue #1
Reject whitespace-only input and more than 5,000 Unicode code points. Preserve exact original text when saving. Auto sends null Type; Preferred and Locked require a Type. Call the existing typed workspace client rather than inventing endpoints or using localStorage. Save first; never generate automatically. Disable duplicate submissions synchronously, show pending state, retain draft on failure and reuse retry identity for the same payload. Clear only after confirmed success. Associate errors with invalid fields, focus the field, use role=alert for errors and role=status for success.
Locked Type cannot be overridden. Maybe use PostgreSQL is an Idea; explicit decisions still need human confirmation. Empty AI results are valid; never invent tasks to fill categories. Reopen saved reviews without paid calls.

## Scrum and Git workflow
Branch: `feature/issue-42-capture`. Commit: type(scope): imperative description (#number), with feat/fix/test/docs/refactor/chore. PR body links Closes #number, summarizes behavior and actual checks. Request genuine review; do not invent reviews, standups or historical completion. Add issue references in comments only when they explain a non-obvious decision. Move Backlog to Sprint Todo, In Progress, In Review and Done as evidence supports. Sprint dates retain original P2 planning dates; HW3 board was reconstructed after submission.

## Testing
Use Vitest and Testing Library for component/domain behavior, PostgreSQL tests for isolation, Playwright for browser flows. Test every changed acceptance behavior; collect and report actual coverage rather than claiming an unmeasured target. Aim for full branch coverage of new validation helpers and normal/error/pending UI paths. Test empty, whitespace, 5,000 boundary, over-limit Unicode, missing Type, duplicate submission, rejection, retry and success. Run lint, typecheck, relevant unit tests and build; run DB/E2E for affected boundaries. Record commands and exit codes; disclose unrun checks. Prefer deterministic provider mocks.

## Security and accessibility
Verify authenticated identity and ownership server-side and through RLS; test two-user isolation including AI context. Never commit .env or expose AI/service-role keys through NEXT_PUBLIC_. Do not log private notes. Validate input/output schemas and enforce size, rate and token limits. Render text safely. Use semantic labels, visible focus, keyboard controls, responsive layouts and clear loading/errors.

## HW3 experiment and iteration
Use the same Sprint 1 feature and baseline in two fresh chats. Control: brief description only, no rules/design context. Treatment: rules plus PRD/flow references. Preserve exact prompts, tool/model identity, raw outputs, generated tests and actual execution logs. Compare acceptance checks, architecture, naming, design behavior and tests. Never label a constructed example as an observed experiment. Revise rules based on observed failures and document the reason.


## Design reference
Read `docs/HW3-Quick-Capture-Prototype.html` before implementing Quick Capture. This interactive HW3 reference was built from the existing PRD and UI flows after P2 submission. It shows the textarea, character count, hint controls, conditional Type selector, inline feedback and save-before-organize flow.

## Revision after the file-based experiment
The first rules-enabled output followed hint and retry behavior but guessed the API payload. Do not infer a request from an `unknown` stub or invent a new shared request type. Read the production `src/types/api.ts` and use this shape:
```ts
await client.createCapture({
  path: { projectId },
  headers: { "Idempotency-Key": idempotencyKey },
  body: { rawText, hintMode, typeHint: hintMode === "auto" ? null : selectedType },
});
```
`rawText` is the exact original string. No top-level `text`, `hintType` or `projectId` payload. Verify the request at the adapter boundary, not only against a permissive mock. Keep textarea and hint controls disabled or read-only during a pending save, or explicitly preserve edits made after submission. Include a production-contract test in addition to the component's own tests.
