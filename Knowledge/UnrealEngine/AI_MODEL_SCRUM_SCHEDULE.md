# Gladiator AI Model — Scrum Development Schedule

Status: S01-01 in progress; later sprints pending. Created 2026-11-23.
Branch: AI-model (from albert). Target: 2026-12-07 through 2027-06-06.
12 two-week active sprints; pause December 21–January 3. Dates are estimates, not commitments. Sundays are reserved for rest; finish reviews by Saturday.

## Product goal
Create context-aware gladiators that recognize actors, decide whether and with whom to converse, and choose actions using own exact statistics and permitted observations of others. Preserve individual memories without retraining model weights on each encounter. Keep C++ and Blueprint loosely coupled. Start with an exact-information baseline, then deploy a hybrid perception model.

## Backlog and sprint acceptance

| ID | Dates | Sprint goal and tasks | Acceptance / visible demo |
|---|---|---|---|
| S01 | Dec 7–19 2026 | Python environment, pinned dependencies, pytest, Git workflow, reproducible seeds, architecture decision records | Clean checkout can run tests; demonstrate red-green-refactor on one function |
| S02 | Jan 4–17 2027 | Actor identity, role/rank, relationship, conversation capability, health, power (define semantics), attack, defense, distance, alive/activity; own vs other fields; known masks, confidence and age; versioned schema | Test validation, normalization, unknown vs zero, actor ID stability, self vs other isolation; print feature vector |
| S03 | Jan 18–31 2027 | Deterministic omniscient baseline; legal action masks; Talk, Attack, Defend, Retreat, Ignore; select one target among eligible actors; debug-only exact opponent provider | Demo a single encounter; dead/out-of-range actors cannot be conversed with; deterministic ties; no legal action yields safe fallback |
| S04 | Feb 1–14 2027 | Seeded synthetic encounter generator; policy labels; balanced scenarios, conflicting evidence, unknown features; grouped train/validation/test splits by encounter/actor archetype and scenarios | Dataset manifest, schema and distribution report; no overlap across splits; regenerate with same seed; label checks |
| S05 | Feb 15–28 2027 | Small PyTorch MLP; categorical encoding, normalization, action scores; compare rule baseline; record experiments | Training and inference run on CPU; tests for tensor shape, finite outputs, masking, checkpoint load; demo predictions on held-out examples |
| S06 | Mar 1–14 2027 | Evaluate confusion matrix, macro F1, per-action recall, learning curves; regularization/early stopping; assess overfitting, class imbalance, leakage, unseen archetypes; freeze acceptance thresholds before final test | Report baseline comparison and errors; held-out evaluation once after tuning; document that imitation of synthetic labels is not proof of superior strategy; approve deployment gate |
| S07 | Mar 15–28 2027 | Export ONNX; pin feature schema and opset; verify supported Unreal NNE runtime; C++ inference adapter and fallback; model version/hash | Python/ONNX numerical parity within documented tolerance; unsupported model and malformed inputs safely fall back; demo C++ output |
| S08 | Mar 29–Apr 11 2027 | Blueprint-facing facade, C++ action executor, test map isolated from team assets, debug overlay, multi-target score contract | Demo one gladiator interacting with another actor; verify C++ revalidates permissions and distance; no edits to unrelated team maps |
| S09 | Apr 12–25 2027 | Perception events, line of sight, belief estimates, per-stat confidence and freshness; separate ground truth from observed state; train/evaluate hybrid model on realistic inputs | Hidden-stat isolation and leakage tests; unknown actor and contradictory observations demo; changed hidden stats alone do not change input or decision; compare exact and hybrid modes |
| S10 | Apr 26–May 9 2027 | Per-gladiator persistent actor memory, stable IDs, trust/fear/familiarity, conversation history, aging and save/load versioning | Two gladiators remember same actor differently; restart restores memory; stale stats lose confidence; no model retraining required |
| S11 | May 10–23 2027 | Multiple actors, rank/status-sensitive interactions, personality and risk tolerance; target scoring, talk intent (greet/warn/negotiate); scripted dialogue adapter; optional deception scenarios | Demo ally, enemy, neutral and higher-rank actor; choose eligible conversation partner; no forced interaction; separate dialogue content from decision policy |
| S12 | May 24–Jun 6 2027 | End-to-end regression, performance profiling, save/load migration, invalid model fallback, VR/non-VR smoke tests, documentation and demo | All required tests pass; agreed frame/inference budget measured on target hardware; demo unknown opponent → observation → relationship → saved memory; review-ready PR |

## Architecture and guardrails
World stats → permitted perception → beliefs + memory → context builder → action scoring → legal action validation → Blueprint execution. Exact opponent data is for baseline/debug/evaluation only after hybrid rollout. Game engine may use actual stats to resolve outcomes, not secretly feed them to character inference. Use Strategy for knowledge providers, Observer for observation events, Adapter for ONNX/NNE, Repository for memories, Facade for Blueprint and Command for actions. These are proposed patterns, not a claim of existing implementations.

Use stable actor identifiers for memory lookup, not arbitrary numeric identity as a model feature. Separate role, social rank, relationship and current condition. Unknown is distinct from zero. Define power (e.g., current stamina versus inherent strength) before generating data. Start with per-candidate scoring and explicit target eligibility; no need to retrain when an unfamiliar actor appears. Dialogue generation/LLM integration and online weight updates are outside initial MVP.

## Scrum cadence
- Sprint planning: agree goal, estimate capacity, select small stories with testable acceptance criteria; no automatic assignment or scope expansion.
- Daily workday check-in: completed, next action, blocker (15 minutes maximum).
- Mid-sprint: review blockers, model metrics and integration risks.
- Sprint review: live demonstration and evidence; product owner accepts or returns incomplete work to backlog.
- Retrospective: one improvement action for next sprint. Replan remaining dates based on capacity.
- Roles: product owner prioritizes and accepts; developers implement/test; Scrum Master facilitates and removes blockers. Names to be agreed.

## Definition of done (every story)
- [ ] Acceptance criteria and test cases documented before implementation.
- [ ] Red → green → refactor evidence for deterministic code; ML experiments have reproducible seeds, dataset versions and evaluation checks.
- [ ] Relevant Python unit/integration tests and Unreal automation tests pass.
- [ ] No leakage from hidden actor state or holdout data; no unexpected access to private stats.
- [ ] Feature/model/schema changes versioned; dependencies and reproducibility documented.
- [ ] Small reviewable Git commit and PR; no unrelated Blueprint, .uasset or .umap edits; coordinate LFS locks if needed.
- [ ] Visible demo and test evidence attached; reviewer/product owner acceptance recorded.

## Risks and milestones
- M1 S03: playable deterministic decision baseline.
- M2 S06: evaluated model; do not deploy if quality gate fails.
- M3 S08: Unreal inference and Blueprint demonstration.
- M4 S10: perception and persistent individual memory.
- M5 S12: integrated MVP, review-ready.
- Synthetic labels may merely reproduce rules; compare against baseline and independent scenario tests.
- Overfitting: grouped splits, validation tuning, untouched test set, learning curves, regularization.
- Runtime compatibility: verify NNE runtime and ONNX operators early; deterministic fallback.
- Scope/capacity: protect team assets, use isolated test map and prioritize core features over advanced dialogue.

## Sprint tracking template
Sprint ID / goal / capacity / story ID / priority / estimate / owner / acceptance criteria / status (Backlog, Ready, In Progress, Review, Done, Blocked) / evidence / blockers / review decision / retrospective action.

## First story (S01-01)
As a developer, I want a repeatable Python test environment so that every teammate can verify changes. Acceptance: documented isolated Python/PyTorch setup; clean checkout installs pinned dependencies, verifies interpreter and demonstrates environment smoke tests. Automated pytest and RED/GREEN/REFACTOR belong to S01-02. No Unreal assets modified.

## S01 scope approval — 2026-12-06

S01 scope approved by product owner on 2026-12-06. Revised execution window: December 7–19, 2026; no implementation on Sunday December 6 or 13. Holiday pause December 21–January 3. Later sprint dates are original provisional targets requiring replanning before S02; no later sprint authorized.

Approved scope: Python/PyTorch environment, PyCharm, pytest/TDD, modular AI-model directory structure, Git commit template and verified automatic issue references, AI-use logging and development acceptance. First guided story S01-01, one small step at a time. All story completion and sprint review gates remain pending.

Revised S01 sequence: Dec 7 Git/Python; Dec 8–9 PyCharm/venv; Dec 10 PyTorch; Dec 11–12 pytest; Dec 14–15 TDD; Dec 16–17 architecture; Dec 18 Git/documentation; Dec 19 demonstration/review/retrospective. S02 dates overlap the revised S01 and are not executable until replanned and approved.

## Replanning approval — 2026-12-16

The product owner approved the revised roadmap through
June 6, 2027. These dates supersede the previous
provisional schedule and resolve the S01/S02 overlap.

Sundays remain rest days. The Dec 21–Jan 3 holiday
break is preserved.

S01-01 owns environment reproducibility and clean-checkout
verification. S01-02 owns the automated pytest and
RED/GREEN/REFACTOR demonstration.

Dependencies, all 48 stories and explicit acceptance
requirements remain unchanged. Later sprints require
separate authorization.

Refs #1, Refs #2.
