# AI use log

Record actual tool/model when known, contribution, artifacts, verification, owner reading and acceptance. Do not claim unobserved tests or approval. No secrets or sensitive information.

| ID | Tool | Contribution | Verification | Review |
|---|---|---|---|---|
| ai-scrum-20261123 | ChatGPT | Proposed and created approved nine-issue Scrum structure and planning documents | GitHub issue readback; documentation-only, runtime tests not run | Scope approved; output read and explicitly accepted by product owner on 2026-11-24 (Calgary); S01 remains unauthorized. |

Future entries: date, sprint/story, tool/model, exact contribution, evidence, owner reading/acceptance, commit/PR. Setup is not S01 implementation.

## Acceptance record — 2026-11-24

Product owner explicitly confirmed reading and acceptance of the Scrum infrastructure, issue tracking system and planning documents. Governance issue #1 remains open for overall project tracking. Do not begin Sprint S01. Accepted setup commit: `e8dc89cb543bccd3829a97e655b4543a3a11d680`.

## S01 scope approval — 2026-12-06

ID: ai-s01-scope-20261206. Tool: ChatGPT (GPT-6.2). Contribution: record user-approved sprint scope, revised schedule and first guided step. S01 scope approved by product owner on 2026-12-06. Revised execution window: December 7–19, 2026; no implementation on Sunday December 6 or 13. Holiday pause December 21–January 3. Later sprint dates are original provisional targets requiring replanning before S02; no later sprint authorized.

Approved scope: Python/PyTorch environment, PyCharm, pytest/TDD, modular AI-model directory structure, Git commit template and verified automatic issue references, AI-use logging and development acceptance. First guided story S01-01, one small step at a time. All story completion and sprint review gates remain pending.

Scope approval is not acceptance of implementation. Runtime tests not run; planning-only change. Output verification/implementation evidence remains pending.

## AI-use record — 2026-12-16

- ID: ai-s01-01-20261216
- Sprint: S01
- User story: S01-01
- GitHub issue: #2
- Tool: ChatGPT
- Branch: AI-model
- Commit reference: Refs #2

### AI contribution

- Guided Python and PyTorch environment configuration.
- Diagnosed the Windows Application Control conflict.
- Guided migration to WSL2 without disabling Windows security.
- Guided CUDA and GPU verification.
- Assisted with PyCharm WSL interpreter configuration.
- Guided dependency locking and environment reproduction.
- Assisted with documentation and architecture decisions.
- Guided environment recovery following a Windows reboot.

### Artifacts

- AI-model/README.md
- AI-model/pyproject.toml
- AI-model/uv.lock
- AI-model/requirements-wsl-cuda.txt
- AI-model/docs/architecture/ADR-001-WSL2.md
- AI-model/docs/evidence/S01-01-ENVIRONMENT.md

### Verification

The developer executed the verification commands and
provided terminal results.

The environment evidence document records 22 passing checks.

Automated pytest infrastructure has not yet been implemented.

### Acceptance

Sprint S01 scope: Previously approved.

S01-01 technical verification: Passed within the tested scope.

Product owner reading and acceptance of S01-01: Pending.

Signed commit and GitHub synchronization: Pending.

GitHub issue #2 remains open.


## Scrum replanning approval — 2026-12-16

- ID: ai-scrum-replan-20261216
- Tool: ChatGPT
- Branch: AI-model
- References: Refs #1, Refs #2

The product owner explicitly approved:

- Revised S02–S12 schedule.
- Revised target completion: June 6, 2027.
- Preservation of Sunday rest and Dec 21–Jan 3 holiday break.
- Clarification of S01-01 environment verification.
- S01-02 ownership of automated RED/GREEN/REFACTOR testing.
- Preservation of all 48 stories, dependencies and acceptance gates.

ChatGPT searched existing open and closed GitHub issues,
updated issues #1–#9 and verified their updated contents.

All nine issues remain open. No duplicate issues were created.

Approval applies to planning changes, not acceptance of
S01-01 implementation or authorization to start later sprints.

Documentation synchronization and signed commit: Pending.
