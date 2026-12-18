# Final file-based experiment

# Rules revision

The final comparison used two fresh Claude Code desktop sessions and separate selected folders. Both folders began with identical package.json, tsconfig.json, workspace-client stub and shared Type/HintMode enums. Neither contained a QuickCapture implementation or tests. The rules condition also had CLAUDE.md and PRD/flow/prototype references; the control had no rules or design documents. The same short task prompt was used. The original P2 repository was never modified.

Model shown: Opus 5.5 Medium. Control session: local_6dabba2c-49ea-456a-a20d-e5d332868d48. Rules session: local_24261f76-53e2-4531-a3e9-0f5198fee42a. The prompts instructed no parent-folder, previous-chat or memory access. Memory isolation was not independently audited.

Results: control generated 5 tests; rules generated 10. All 15 passed when run in the same installed Vitest environment. A separate shared six-case acceptance suite passed 3/6 for control and 5/6 for rules. Both failed the production request-contract check. The extra passing rules cases covered hint controls and stable retry identity.

Revision: added an explicit production createCapture request example and a requirement to test the adapter boundary. Added a pending-edit preservation rule after inspecting the rules candidate's editable textarea. Candidates remain unchanged as evidence. The revision is a rules improvement, not a claim that the original candidate now passes the production-contract test.

The earlier pasted-context comparison is supplementary evidence only. The final report uses the later file-based comparison.

## Shared task prompt
Implement a React TypeScript QuickCapture feature for NoteWise: a user can enter a note and save it in the current project. Add a few behavior tests. Work only inside the selected folder; do not inspect parent folders, previous chats or memory. Use the existing scaffold. Save component and tests as files. Do not install packages, access credentials, call external services, or modify configuration. Report the files and assumptions.

## Evidence
- experiments/file-trial-control/: unchanged control files
- experiments/file-trial-rules/: unchanged rules-enabled files and input CLAUDE.md
- experiments/file-trials-log.txt: generated tests, 15 passed
- experiments/file-trials-acceptance.test.tsx: shared evaluator
- experiments/file-trials-acceptance-log.txt: expected failures documented
