# Engineering SOP

How every engineer at Opex Labs plans, builds and ships code, in every
repository the team owns, using Multica as the one place work lives.

Every piece of work follows one path: **issue → spec → plan → tasks → one task
per PR → CI → review → merge → release**. A person approves at each gate;
agents do the drafting and building in between.

The rule that holds it together: **agents draft, people approve.** No agent
approves a gate, edits an approved spec without saying so, pushes to `main` or
merges.

## Sources

The SOP joins three things that already work:

- **Spec-driven development** as written in Parth's SDD SOP (30 Oct 2026) and
  run today in [export-house-crm](https://github.com/opex-labs-ai/export-house-crm):
  specs in the repo, three PR gates, tests that carry acceptance-criterion IDs.
- **The agent skills from [mattpocock/skills](https://github.com/mattpocock/skills)**:
  grill before you build, `to-spec`, `to-tickets` as tracer-bullet slices,
  `tdd`, two-axis `code-review`, `diagnosing-bugs`, `triage`.
- **Multica** as the one place work lives: issues, sub-issues, projects,
  agents, skills, squads and autopilots, running on the shared agent runtime
  (`Multica-AgentRuntime`, see [infrastructure/RUNBOOK.md](../../infrastructure/RUNBOOK.md)).

## Where each thing lives

| Thing | Lives in | Why there |
| --- | --- | --- |
| The work item, its status, owner, discussion and runs | Multica issue | One record per piece of work, visible to people and agents |
| A product or workstream, its repo and agent brief | Multica project | Its description enters every agent run on its issues |
| Spec, plan, data model, contracts, tasks, decisions | `specs/NNN-name/` in the repo | Versioned and reviewed through PR gates |
| Project-wide rules | `CLAUDE.md` (or `AGENTS.md`) and `memory/constitution.md` | Read at the start of every agent session |
| Domain words | `GLOSSARY.md` | Specs, code, tests and screens use the same words |
| Team methods for agents | Multica workspace skills, plus repo `.claude/skills/` | One copy, attached to many agents |
| Code changes | GitHub PRs, auto-linked to the Multica issue | CI status and mergeability show on the issue |

## Roles

| Role | Who | Owns | Never does |
| --- | --- | --- | --- |
| Tech lead and PM | Parth | Constitution, architecture (LLD), the feature map, all three gates, merges, releases | Approves a spec or plan they have not read line by line |
| Spec owner | The engineer driving a feature | Grilling, `spec.md`, `plan.md`, the feature's parent issue, answering review | Hands a spec to Gate 1 with a `[NEEDS CLARIFICATION]` left |
| Implementer | An engineer, or the Developer agent on an assigned sub-issue | One task per PR, test first, the PR body | Changes behaviour beyond the approved spec silently |
| Reviewer | At least one engineer who did not write the PR; the Reviewer agent gives a first pass | Approving or requesting changes on the PR | Approves on the agent's review alone |
| QA | The Reviewer agent's conformance report, read by the tech lead | Gate 3 evidence that every AC is built and tested | Signs off without the report |
| Client or stakeholder | Named per project | Answering the open-questions list, reviewing screens | Reviews specs or code |

### Agents in the workspace

All three run on the `Claude (subscription)` runtime, shared with the whole
workspace. When a run fails with `provider_quota_limit`, switch the agent to
`Claude (Bedrock)` and retry; Multica has no automatic fallback.

| Agent | Assign it | Skills attached | Delivers |
| --- | --- | --- | --- |
| Planner | A feature's parent issue, or `@Planner` in a comment | `grilling`, `domain-modeling`, `to-spec`, `to-tickets`, `codebase-design`, `to-questionnaire`, `triage` | Draft `spec.md`, `plan.md`, `tasks.md` as a PR; sub-issues for each task |
| Developer | One task sub-issue | `tdd`, `codebase-design`, `diagnosing-bugs`, `pr` | One PR that implements that task, linked to the sub-issue |
| Reviewer | `@Reviewer` on a PR's issue | `review-against-spec` (two-axis code review) | Standards and spec findings as an issue comment; the Gate 3 conformance report |

A squad named **Delivery**, led by the Planner, may take any issue whose owner
is not obvious; the Planner routes it by `@`-mention. Assign straight to an
agent when the owner is clear.

## The lifecycle, step by step

A feature passes three gates, each a PR the tech lead approves. A bug fix,
docs change or set-up work skips the spec and goes straight to a `fix/`,
`docs/`, `ops/` or `chore/` PR.

```mermaid
flowchart LR
  A[Intake + triage] --> B[Gate 1: spec]:::gate --> C[Gate 2: plan]:::gate --> D[Tasks as staged sub-issues]
  D -- each sub-issue --> E[Implement a task<br/>test first, one PR]
  A -. no spec .-> E
  E --> F[CI + review<br/>green, 1 approval] --> G[Squash merge<br/>sub-issue to Done]
  G -- next task --> E
  G -- last task --> H[Gate 3: release<br/>conformance report]:::gate
  classDef gate stroke-width:2px
```

### 0. Intake and triage

Anyone, person or agent, files work as a Multica issue in the right project. A
title is enough; it lands in **Backlog**, where no agent runs.

Triage gives every issue one category label and one state, using the `triage`
skill's roles mapped onto Multica:

| Triage role | In Multica |
| --- | --- |
| `needs-triage` | Backlog, label `needs-triage` |
| `needs-info` | Blocked, with a comment saying what is missing and from whom |
| `ready-for-agent` | Todo, label `ready-for-agent`, an agent brief in the description, assigned to an agent |
| `ready-for-human` | Todo, label `ready-for-human`, with the reason it can't be delegated |
| `wontfix` | Cancelled, with the reason |
| Category | Label `bug` or `enhancement` |

- [ ] Category label and state set
- [ ] Checked the code for an existing implementation and the issue list for a duplicate
- [ ] A bug is reproduced before it is marked ready
- [ ] New behaviour is labelled `spec` and gets a feature number `NNN` in `specs/000-index.md`; a fix, docs or set-up task does not

### 1. Grill and specify (Gate 1)

The spec owner and the Planner turn intent into `specs/NNN-name/spec.md` on
branch `feat/NNN-name`. Start with `/grill-me` (or `@Planner` with the
`grilling` skill) until every branch of the design is answered; run
`domain-modeling` so new words land in `GLOSSARY.md`. Unknowns are written as
`[NEEDS CLARIFICATION: …]`, never guessed. Questions only the client can answer
go out as one short list (`/to-questionnaire`).

The spec says what and why, from the user's side: problem, user stories
`US-n`, requirements `FR-n`, testable acceptance criteria `AC-n`, out of scope.
It does not name files or paste code.

- [ ] The feature's parent issue is in **In Review**, labelled `gate:spec`, linked to the spec PR
- [ ] Zero `[NEEDS CLARIFICATION]` left; each answer logged in `decisions.md`
- [ ] Every AC is testable and has an ID
- [ ] Every requirement and client point this spec owns is covered or listed as out of scope (coverage script green)
- [ ] Tech lead approves the PR within one working day

### 2. Plan (Gate 2)

On the same branch, the Planner drafts `plan.md`, `data-model.md` and
`contracts/`. The plan names the seams where tests will sit (fewest possible,
highest possible), the modules it touches and their interfaces, and the test
strategy for every AC.

- [ ] Constitution check and architecture (LLD) check in `plan.md` pass, or an exception is recorded with its reason
- [ ] `data-model.md` and `contracts/` present; migrations are additive
- [ ] The test strategy covers every AC
- [ ] Parent issue labelled `gate:plan`; tech lead approves within one working day

### 3. Tasks as sub-issues

The Planner runs `to-tickets` on the approved plan and writes `tasks.md`
(`T01`, `T02`, …). Each task is a **tracer-bullet vertical slice**: a thin,
complete path through schema, API, UI and tests that can be demoed alone,
about half a day of work, small enough for one fresh agent context.
Prefactoring comes first. A wide refactor is sequenced expand, migrate in
batches, contract.

Each task becomes a **sub-issue** of the feature's parent issue, titled
`T07: <what it delivers> [AC-3]`. Its blocking order becomes the sub-issue
**stage** (1, 2, 3 …): when every sub-issue in the earliest stage is done, the
parent's assignee is woken to start the next one. `tasks.md` has no gate and
may change during the build.

- [ ] Every AC is carried by at least one task
- [ ] Each sub-issue says what it delivers, which ACs it carries and what blocks it
- [ ] Stage 1 holds only tasks with no blockers

### 4. Implement one task

An engineer, or the Developer agent assigned the sub-issue, implements exactly
one task on `feat/NNN-name-Tnn` from an up-to-date `main`. Moving the sub-issue
to Todo with the Developer as assignee starts the run.

- [ ] Read the task, `spec.md`, `plan.md`, `data-model.md`, `contracts/`, the constitution and the glossary first
- [ ] `tdd`: for each AC, a failing test named with its ID first (`007 AC-3: a walk-in enquiry needs no buyer code`), then the code; one slice at a time
- [ ] Typecheck and the touched test files pass locally; CI runs the full suite
- [ ] `review-against-spec` run on the diff and its findings fixed or answered
- [ ] Commit `feat(007): add walk-in enquiry [T07, AC-3]` and tick the task in `tasks.md`

If the task can't be done without changing what the spec says, stop and raise
it on the issue (step 8).

### 5. Pull request, CI and review

The PR fills every section of the repository's PR template and links its
Multica issue with `Closes <KEY>-123` in the body, so the issue shows the PR,
its CI and its mergeability. The sub-issue moves to **In Review**.

- [ ] One task per PR; nothing outside its scope
- [ ] PR body: what changed, why, the spec and gate, ACs covered, how it was tested (what failed before and passes now), deploy impact, merge danger (one-way or two-way door, blast radius)
- [ ] Every required CI check green; a red check is fixed, never skipped
- [ ] `@Reviewer` posts the two-axis review: standards, and spec
- [ ] At least one engineer approves; review comments are answered or fixed before merge

### 6. Merge

The tech lead, or an engineer the lead names for that repo, squash-merges; the
PR title becomes the commit on `main`. Merging every PR linked to an issue
moves it to **Done**. Agents never merge.

### 7. Conformance (Gate 3) and release

The feature's last code PR carries the Reviewer agent's conformance report and
the definition of done. The tech lead approves, sets `specs/000-index.md` to
Done, demos the feature against its ACs and moves the parent issue to **Done**.
Release follows the repo's release path.

### 8. When the spec has to change

No silent spec edits. A PR whose code must do something the approved spec
doesn't say edits `spec.md` in the same PR and records why in `decisions.md`.
Asks that arrive after Gate 1 go to the next spec unless the tech lead moves
them in.

### Fixes, docs and set-up work

No spec. File the issue, branch `fix/`, `docs/`, `ops/` or `chore/`, and open
one PR. A bug fix runs `diagnosing-bugs`: a test that goes red on the bug
first, then the fix; the PR says whether the defect was reintroduced to watch
the test fail. A fix that changes specified behaviour goes back through step 8.

## Branches, CI and definition of done

Nothing reaches `main` except a squash-merged PR with green required checks and
one human approval; nothing reaches production except a commit already on
`main` that passed gamma.

### Names

| What | Pattern | Example |
| --- | --- | --- |
| Spec and plan branch | `feat/NNN-name` | `feat/007-enquiries` |
| Task branch | `feat/NNN-name-Tnn` | `feat/007-enquiries-T07` |
| Other work | `fix/`, `docs/`, `ops/`, `chore/` + short name | `fix/login-redirect` |
| Commit and PR title | Conventional Commits, spec number as scope, task and ACs in brackets | `feat(007): add walk-in enquiry [T07, AC-3]` |
| Link to Multica | Closing keyword in the PR body | `Closes <KEY>-123` |
| IDs | Inside a spec `US-1`, `FR-1`, `AC-1`, `T01`; outside it, with the spec number | `007/AC-3` |

### Branch protection on `main`, in every repo

- [ ] Pull request required; direct pushes blocked, for admins too
- [ ] One approving review from someone other than the author; stale approvals dismissed on new commits
- [ ] Required status checks: the repo's gate jobs below, branch up to date before merge
- [ ] Squash merge only; force pushes and deletion blocked
- [ ] Production environment requires the tech lead's approval

### Required checks

| Repo | Required on every PR | Runs on its own path or trigger |
| --- | --- | --- |
| export-house-crm | Specs and agent rules, Typecheck and fast tests, Postgres tests, Web app builds, Browser tests, Infrastructure and deploy scripts, Image builds | Image to ECR and Deploy to gamma on every green push to `main`; Deploy to production by hand |
| multica | `frontend` and `backend` gate jobs, which roll up the path-scoped jobs chosen by `.github/ci-paths.json` | Infrastructure (validate on PR, deploy by hand), Mobile verify, Desktop smoke, Release on a version tag |

### Rules every CI pipeline follows

1. Runs on every PR and every push to `main`, with `permissions: contents: read` unless a job needs more.
2. A newer push cancels an older PR run; a run on `main` is never cancelled, since it may be deploying.
3. The process is checked by CI, not by memory: a coverage script (every requirement and client point is in a spec), an AC script (every approved AC has a test carrying its ID), and a check that `.cursorrules`, `.windsurfrules` and `.github/copilot-instructions.md` are copies of `CLAUDE.md`.
4. Path-scoped jobs roll up into one gate job per area, so branch protection requires a stable name and skipped jobs never count as failures.
5. The container image builds on every PR, so a broken Dockerfile is found before `main`.
6. Green `main` deploys to gamma automatically. Production is a manual workflow run behind an environment approval that promotes the image gamma already ran; nothing is rebuilt, only commits on `main` are accepted, and rollback means running it with an earlier commit.
7. Infrastructure is validated on every change (typecheck, tests, `cdk synth`, `shellcheck`) and deployed only by hand: `diff` first, then `deploy` with the security changes confirmed.
8. Cloud access is through OIDC roles, never stored keys.
9. A release is a semantic version tag pushed on a reviewed commit of `main`, patch bump by default. The verify job runs the tests and `govulncheck` first and fails closed; the bypass in [RELEASING.md](../../.github/RELEASING.md) is for emergencies only.
10. Never skip, disable or quarantine a test to get green, and never re-run CI hoping a real failure passes.

### Before you open a PR

| Repo | Run locally |
| --- | --- |
| export-house-crm | `python3 specs/check-coverage.py`, `python3 specs/check-acs.py`, `npm run typecheck`, `npx vitest run <files you touched>` |
| multica | Frontend: `pnpm typecheck`, `pnpm lint`, `pnpm test`. Go: `make test`, and `make sqlc` after SQL changes. Both: `make check`. Mobile and infrastructure have their own commands |

Run the narrowest check that covers your change; CI runs the full suite. Say in
the PR what you ran and what you skipped.

### Definition of done for a feature (Gate 3)

- [ ] Every task in `tasks.md` ticked, or dropped with a note; every task sub-issue Done or Cancelled
- [ ] Every acceptance criterion has at least one automated test, all green in CI
- [ ] The code matches `contracts/` and `data-model.md`; migrations applied
- [ ] No behaviour in the code that is not in the spec (conformance report attached)
- [ ] `spec.md`, `plan.md` and `decisions.md` describe what was built
- [ ] Non-functional requirements checked where the spec states them
- [ ] `specs/000-index.md` set to Done; feature demoed against its ACs; parent issue Done

## Setting up Multica and each repo

### Workspace, once

- [ ] GitHub connected under **Settings → Code**, with PR sidebar, Auto-link PRs, and CI and mergeability on; **After PRs merge** set to Done
- [ ] One project per product or workstream, its repository attached, its description written as the agent brief: goal, constraints, where things live, how to run tests, a pointer to `CLAUDE.md`
- [ ] Labels: `bug`, `enhancement`, `spec`, `needs-triage`, `ready-for-agent`, `ready-for-human`, `gate:spec`, `gate:plan`, `gate:conformance`
- [ ] A `Sprint` select property and an `Estimate` number property (Multica has no sprint object)
- [ ] Planner, Developer and Reviewer agents on `Claude (subscription)`, open to the whole workspace, each with one small test issue run
- [ ] The mattpocock skills imported from GitHub as workspace skills and attached per the agents table; they are refreshed only on purpose, after reading the upstream change
- [ ] Optional: the Delivery squad, led by the Planner

### Each repository

- [ ] `CLAUDE.md` with the git rules, the SOP's names and the pre-PR checks; `.cursorrules`, `.windsurfrules` and `.github/copilot-instructions.md` as copies
- [ ] `memory/constitution.md`, `GLOSSARY.md`, and the architecture doc agents cite by section
- [ ] `specs/000-index.md`, `specs/README.md` (who does what in this repo) and `specs/templates/` (`spec.md`, `plan.md`, `data-model.md`, `contracts/`, `tasks.md`, `decisions.md`)
- [ ] `.claude/commands/` with one `/sdd-*` command per phase, and `.claude/skills/` copied from mattpocock/skills at a pinned commit, with a README saying what was changed
- [ ] A PR template with the sections from step 5, and CI that follows the rules above
- [ ] Branch protection on `main` as above

### Recurring work (autopilots)

| Autopilot | Trigger | Assignee | Does |
| --- | --- | --- | --- |
| Weekly triage | Monday 09:00 IST | Planner | Runs `triage` over Backlog and proposes category, state and duplicates for a person to confirm |
| Sprint planning | Monday 09:30 IST | Planner | Proposes the next sprint from Todo and sets `Sprint` once the tech lead agrees |
| Red `main` | Webhook: `workflow_run` completed with failure on `main` | Developer | Opens an issue with the failing job and a first diagnosis; a person decides the fix |
| Weekly retro | Friday 16:00 IST | Planner | Runs `retro` over the week's merged PRs and suggests changes to checks, skills and `CLAUDE.md` |

## Quick reference

| You want to | Do this |
| --- | --- |
| Report a bug or idea | New issue in the project; it lands in Backlog |
| Start a feature | Label the issue `spec`, take a number in `specs/000-index.md`, assign the Planner or run `/grill-me` |
| Get a spec drafted | `/sdd-spec NNN` locally, or the Planner on the parent issue |
| Close open questions | `/sdd-clarify NNN`, then `/grill-me`; client questions via `/to-questionnaire` |
| Plan and split into tasks | `/sdd-plan NNN`, then `/sdd-tasks NNN`; the Planner creates staged sub-issues |
| Hand a task to an agent | Assign the sub-issue to the Developer and move it to Todo |
| Implement a task yourself | `/sdd-implement NNN Tnn` on `feat/NNN-name-Tnn` |
| Review a PR | `@Reviewer` on the issue, then your own review and approval |
| Fix a hard bug | `diagnosing-bugs`: red test first, then the fix, on `fix/` |
| Finish a feature | `/sdd-conformance NNN` on the last PR for Gate 3 |
| Ship | Merge; gamma deploys from `main`; production by hand with approval (multica: push a version tag) |

## Reviewing the process

After every three or four features the tech lead looks at four numbers: time
to Gate 1, clarifications raised after Gate 1, spec changes per feature, and
ACs with a test at Gate 3. A change to this SOP is a PR to this file, approved
by the tech lead.

### Open questions

- Who besides Parth may merge, per repo?
- Which client contact answers the questionnaire on each project?
- The workspace issue key used in `Closes <KEY>-123`.
