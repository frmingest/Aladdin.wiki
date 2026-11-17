# Aladdin team: who does what, and how they fit together

_Written 2026-11-17 from `.claude/` on `main`, `CLAUDE.md` and the audits in `docs/ops/`. Nothing here was run; it describes files and rules as written._

## What a "team member" is here (plain words)

Each team member is a role written down once, so it behaves the same way every session. A role has a job, a short list of tools it may use, and a rule for when it runs. Some roles **build** (they may edit files). Some roles only **check** (they may read, never edit). The point of the split: whoever builds something never marks their own homework.

There are three kinds of member:

- **Repo agents** ([`.claude/agents/`](https://github.com/frmingest/Aladdin/tree/main/.claude/agents)): 8 roles that live in the repo, so every session and every cloud run sees the same ones.
- **Repo skills** ([`.claude/skills/`](https://github.com/frmingest/Aladdin/tree/main/.claude/skills)): 4 method guides the agents load.
- **Account skills**: 6 specialist personas that live in Faiz's Claude account, not in the repo. They are called in when a PR needs them.

## Org chart

```mermaid
flowchart TD
    F["Faiz<br/>Owner: sets priorities, reviews and merges every PR"]
    M["Main session<br/>Orchestrator: reads the board, plans, delegates, opens the PR"]
    F --> M

    subgraph DESIGN["Design"]
        GD["game-designer<br/>(opus)<br/>Specs, never code"]
    end

    subgraph BUILD["Build (can edit files)"]
        BE["backend-engineer<br/>FastAPI, Alembic, pipeline"]
        FE["frontend-engineer<br/>React, pages, pure mappers"]
        GF["game-feel-engineer<br/>Motion, sound, perf,<br/>owns the shared kit"]
    end

    subgraph VERIFY["Verify (read-only, never edit)"]
        RA["rules-auditor<br/>Rules 1-5, migrations"]
        DS["docs-sync-checker<br/>(haiku)<br/>Claims vs git"]
        UX["game-ux-designer<br/>Noise + game identity score"]
        PQ["playtest-qa<br/>Real browser, phone, screenshots"]
    end

    subgraph CONSULT["Account-level specialists (not versioned with the repo)"]
        MG["expert-developer"]
        CA["code-auditor"]
        QT["qa-testlead"]
        CU["compliant-chuck"]
        EC["cwo-economics-analyst"]
        WM["warren-munger"]
    end

    M --> GD
    M --> BE
    M --> FE
    GD -- "spec" --> FE
    GD -- "spec" --> BE
    GF -- "kit pieces" --> FE
    BE --> RA
    BE --> DS
    FE --> UX
    FE --> PQ
    GF --> UX
    UX -- "findings" --> FE
    RA -- "findings" --> BE
    PQ -.-> UX
    M -. "when the work calls for it" .-> CONSULT

    subgraph GUARD["Guardrails that need no agent"]
        CI["CI: ruff, pytest, migrations, tsc, eslint,<br/>vitest, build, gitleaks, E2E, PR template check"]
        HK["Hooks: no in-place prompt edits,<br/>no PR without the template"]
    end
    RA ~~~ GUARD
    DS ~~~ GUARD
```

## The team, one by one

### Repo agents

| Role | Kind | Model | Job in one line | Runs when |
|---|---|---|---|---|
| [`game-designer`](https://github.com/frmingest/Aladdin/blob/main/.claude/agents/game-designer.md) | Design | opus | Writes the spec: player verb, the real fact it shows, unknown-data behaviour, and a "visual verb + scene" line. Rejects anything that rewards trading, streaks or speed. | Before building a game feature; in `/game-ideas` |
| [`backend-engineer`](https://github.com/frmingest/Aladdin/blob/main/.claude/agents/backend-engineer.md) | Builds | sonnet | FastAPI, SQLAlchemy, Alembic, pytest, the LLM pipeline. All money maths is plain tested code; a changed prompt is a new version file. | Any backend, migration, prompt or schema change |
| [`frontend-engineer`](https://github.com/frmingest/Aladdin/blob/main/.claude/agents/frontend-engineer.md) | Builds | sonnet | React/Vite pages. Mapping logic lives in pure tested functions; components only draw. Builds game pages from the shared kit, with a Plain view and game-voice text. | Any frontend or game-page change |
| [`game-feel-engineer`](https://github.com/frmingest/Aladdin/blob/main/.claude/agents/game-feel-engineer.md) | Builds | sonnet | Motion, SVG/CSS effects, sound, frame-rate budgets. Owns the shared page-scene kit so pages do not inline one-off art or colours. | Animation, audio, perf, or a missing kit piece |
| [`rules-auditor`](https://github.com/frmingest/Aladdin/blob/main/.claude/agents/rules-auditor.md) | Checks | sonnet | Checks the five non-negotiable rules (maths in code, evidence IDs, versioned prompts, blind pass, untrusted documents), migrations, and `confirm=true` on destructive endpoints. Gives a fix plan with code. | Every backend, prompt or schema change; before every PR |
| [`docs-sync-checker`](https://github.com/frmingest/Aladdin/blob/main/.claude/agents/docs-sync-checker.md) | Checks | haiku | Confirms every "built / committed / merged" claim against git and the real files; checks the docs mirror. | Before a PR; at session start when a doc claims something exists |
| [`game-ux-designer`](https://github.com/frmingest/Aladdin/blob/main/.claude/agents/game-ux-designer.md) | Checks | sonnet | Two lanes: noise and access (one idea once, colour-blind safe, word budgets) and Game Identity (score 0 to 3; below 2 on a new or changed page blocks it). Also reviews game-voice wording. | Every frontend change |
| [`playtest-qa`](https://github.com/frmingest/Aladdin/blob/main/.claude/agents/playtest-qa.md) | Checks | sonnet | Opens the app in a real browser on demo data: desktop and phone screenshots, reduced motion, keyboard pass, console errors, frame-rate sample. Says plainly what it did not see. | After any game UI change; before a PR |

### Repo skills (methods the agents load)

| Skill | Used by | What it teaches |
|---|---|---|
| [`game-design-reward-knowing`](https://github.com/frmingest/Aladdin/blob/main/.claude/skills/game-design-reward-knowing/SKILL.md) | game-designer | Reward understanding (fog lifts, scrolls read, reviews written), never trading. No streaks, timers, loot or leaderboards. |
| [`game-visual-identity`](https://github.com/frmingest/Aladdin/blob/main/.claude/skills/game-visual-identity/SKILL.md) | designer, frontend, feel, UX | How a page becomes visibly a game: scene header, kit pieces, one real fact drawn, Plain view. |
| [`game-feel-and-performance`](https://github.com/frmingest/Aladdin/blob/main/.claude/skills/game-feel-and-performance/SKILL.md) | game-feel-engineer | Motion that costs little and never lies: compositor-only animation, capped loops, pause when hidden. |
| [`game-ux-onboarding-accessibility`](https://github.com/frmingest/Aladdin/blob/main/.claude/skills/game-ux-onboarding-accessibility/SKILL.md) | game-ux-designer | Tap count first, then first 10 seconds, hierarchy, colour-blind safety, reduced motion, keyboard, phone. |

### Commands (one-line ways to run the team)

| Command | What it runs |
|---|---|
| [`/ship-pr`](https://github.com/frmingest/Aladdin/blob/main/.claude/commands/ship-pr.md) | CI-equivalent checks, the reviewers the change needs, then the PR with the filled-in template. The only allowed way to open a PR. |
| [`/game-review`](https://github.com/frmingest/Aladdin/blob/main/.claude/commands/game-review.md) | designer, playtest-qa, game-ux-designer, game-feel-engineer, rules-auditor, docs-sync-checker, merged into one ranked list with an identity table. |
| [`/game-ideas`](https://github.com/frmingest/Aladdin/blob/main/.claude/commands/game-ideas.md) | Sprint idea gathering where every idea carries a page and a visual verb, plus at least one "visual win". |

### Account-level specialists (from Faiz's Claude account)

These are not in the repo, so a cloud or fresh session only sees them if the account exposes them. `CLAUDE.md` names `qa-testlead` and `code-auditor` in the PR reviewer table; the other four are used when asked.

| Persona | Job (from its skill description) | Fits Aladdin as |
|---|---|---|
| `expert-developer` | Full-stack lead: builds, fixes, architects | A second pair of hands on hard backend or architecture work |
| `code-auditor` | Security review for vulnerabilities and exploits | Security check before a PR (runs before `qa-testlead`) |
| `qa-testlead` | Writes test plans and test code (pytest, Vitest, Playwright) | Test depth beyond the engineers' own tests |
| `cwo-economics-analyst` | Macro and geopolitical analyst (Dalio framework) | Domain check on scoring and macro data (built for the CWO app) |
| `warren-munger` | Buffett/Munger pass/fail stress test for investment ideas | Last-step sanity check on what the "Brain" concludes |
| `compliant-chuck` | Compliance officer: GDPR, EU AI Act, DORA, NIS2 | Compliance review of data flows and vendors (see gaps) |

## How they complement each other

**1. Makers and checkers are different people.** Engineers build; four read-only verifiers check. A verifier cannot fix its own finding, so it cannot talk itself into a pass. Findings go back to the engineer; only the failed checks re-run; after 2 rounds it stops and asks Faiz.

**2. Each verifier watches a different way things have gone wrong before.**

| Verifier | The failure it exists for | Where that happened |
|---|---|---|
| `rules-auditor` | Money maths or untrusted text slipping into the LLM path | The 5 architecture rules in `CLAUDE.md` |
| `docs-sync-checker` | A doc saying "built" when nothing was written | 2026-09-26: a whole sprint documented as built with no code in the repo |
| `game-ux-designer` | Pages that are only a Card and a list; heavy copy | Identity audit of 2026-10-09 |
| `playtest-qa` | "Works" claimed without anyone seeing it | Audit of 2026-11-01: 20 game PRs said the page was not seen in a browser |
| `game-designer` | Mechanics that reward trading or daily return | Principle "reward knowing, never trading" |
| `game-feel-engineer` | Pretty effects that cost frame rate or flatter a weak fact | 3D courtyard measured at 528 draw calls against a budget of 300 (3D discovery plan, 2026-11-02) |

**3. Design leads, build follows, verify closes.** `game-designer` writes the spec first, `frontend-engineer` and `backend-engineer` build from it, `game-feel-engineer` supplies kit pieces that both pages share, and the verifiers judge the result against the same written standards in `.claude/standards/`.

**4. Rules are enforced twice, by people and by machines.** The agents are the judgement layer. CI, the pre-commit hooks and the PR-template check are the mechanical layer, so a tired session cannot skip them. `rules-auditor` covers what machines cannot see (is a number computed by the LLM?); CI covers what agents forget (is the build green?).

**5. Specialists plug the gaps the repo roles do not cover** (security, deep test writing, macro and investing logic, compliance), without bloating the repo team to 16 roles. The 2026-10-09 setup assessment chose this lean setup on purpose.

## The flow of one piece of work

1. Faiz asks, or picks an item. Work starts from an issue on the GitHub Project board (no issue, no branch).
2. Main session reads the board and plans. For a game idea, `game-designer` writes the spec first.
3. `backend-engineer` and/or `frontend-engineer` build on a feature branch; `game-feel-engineer` adds any missing kit piece.
4. Verifiers run: `rules-auditor` and `docs-sync-checker` for backend or docs; `playtest-qa` and `game-ux-designer` for UI.
5. Findings go back to the engineer; only failed checks re-run (max 2 rounds).
6. `/ship-pr` runs the CI-equivalent checks, fills the PR template (every reviewer row answered), opens the PR.
7. CI runs. Faiz reviews and merges; a merge to `main` is a production deploy.

## Known limits today (so nobody over-trusts the chart)

- Verifiers are advisory. Nothing in GitHub forces a merge to wait for them or for CI: `main` has no branch protection (issue #377), and the 2026-11-01 audit found 35 of 97 PRs merged before CI finished.
- The PR-template check proves a reviewer row is filled in, not that the reviewer ran. A row marked `yes` that never ran is a lie only the rules can catch.
- Account specialists are not versioned with the repo and can drift from `CLAUDE.md`.
- The agent definitions began as drafts on 2026-10-09; model choices and tool lists are still worth revisiting after real use.

## Gaps and proposed new roles

Ranked by how much each would raise enterprise maturity. Each is a proposal only: nothing is built, and each would get its own issue on the board first.

| # | Proposed role | Gap it closes | Evidence |
|---|---|---|---|
| 1 | **`compliance-officer`** (repo-local version of Chuck) | Nobody owns GDPR, EU AI Act, DORA or data-processor questions. The app stores real brokerage holdings and financial documents and sends excerpts to Gemini and Mistral. Faiz also wants an enterprise rebuild that must be compliant. | No compliance, DPIA or processor-register doc found in `docs/`; `compliant-chuck` exists only in the account and is not in the PR template |
| 2 | **`release-manager`** (SRE) | The path from merge to production is unguarded and unwatched: no branch protection, merges before CI finished, no standing post-deploy check, cut-over runbook still uncommitted. | Issues #377, #406, #437; audit 2026-11-01 finding 1 |
| 3 | **`llm-quality-guard`** (evals and red team) | Rule 3 creates new prompt versions, but nothing compares a new version's output with the old one, and Rule 5 (hostile documents) has unit tests but no adversarial suite. | Only one golden test (text encoding) found in `backend/tests` |
| 4 | **`valuation-reviewer`** (independent number check) | `rules-auditor` checks that maths lives in code, not that the maths is right. Nobody recomputes a DCF, margin or FX figure independently. | 2026-11-15: a doc claimed the Toll Gate gained most; the engine showed the opposite (`docs/ops/pr-guardrails-2026-11-15.md`) |
| 5 | **`board-steward`** (product owner) | Board hygiene is policed by memory: tasks over the limit, PRs without issues, stacked PRs merged into dead branches. | Audit 2026-11-01 findings 5 and 6 |

Not new agents, but also worth doing:

- **Bring the six account specialists into the repo** as `.claude/skills/`, so cloud sessions and the enterprise copy see the same versions.
- **Write a 3D standard.** `/game3d` has no identity score, kit owner or palette; extend `game-ux-designer` and `game-feel-engineer` rather than adding an agent (audit 2026-11-01, contradiction 4).
- **Wire `compliant-chuck`, `warren-munger` and `cwo-economics-analyst` into `/ship-pr`** as optional reviewer rows until the repo-local versions exist.