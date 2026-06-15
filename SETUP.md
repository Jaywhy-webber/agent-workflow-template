# Template Setup

This is the AFK agent workflow template. It wires GitHub Issues → Claude Code → GitHub Actions for autonomous development.

## Quickstart

Run `/init-project` in Claude Code after cloning this template. It will guide you through the setup interactively and handle all the steps below automatically.

---

## Manual setup (if not using `/init-project`)

### 1. Fill in placeholders

Search for `{{...}}` tokens across the repo and replace them:

| Token | Replace with | File(s) |
|---|---|---|
| `{{PROJECT_NAME}}` | e.g. `my-app` | `package.json` |
| `{{PROJECT_DESCRIPTION}}` | One sentence about the project | `CONTEXT.md` |
| `{{WHAT_THIS_REPO_IS}}` | Paragraph describing the tech and purpose | `CONTEXT.md` |
| `{{ARCHITECTURAL_CONSTRAINTS}}` | Bullet list of hard constraints | `CONTEXT.md` |
| `{{REPO_OWNER/REPO_NAME}}` | e.g. `alice/my-app` | `.claude/skills/to-prd-project/SKILL.md` |
| `{{FILE_STRUCTURE}}` | Directory tree for your project | `docs/agents/domain.md` |

### 2. Adapt CI

Edit `.github/workflows/ci.yml` for your stack:

- **Node.js / TypeScript** — keep as-is; add `build` step if you have one
- **Python** — replace Node setup + npm steps with `pip install -r requirements.txt` + `pytest`
- **Mobile (Expo/RN)** — remove the build step; EAS handles native builds

### 3. Adapt `CODING_STANDARDS.md`

Replace `.sandcastle/CODING_STANDARDS.md` with standards that apply to your project. The agent reads this during implementation and review.

### 4. Update `docs/agents/domain.md`

Replace `{{FILE_STRUCTURE}}` with the actual directory tree once you know your project layout.

### 5. Create GitHub labels

```bash
gh label create "agent:implement"    --color "0075ca" --description "Trigger: run implement agent"
gh label create "agent:queued"       --color "e4e669" --description "Waiting on blockers"
gh label create "agent:in-progress"  --color "d93f0b" --description "Agent run active"
gh label create "agent:review"       --color "0075ca" --description "Trigger: run review agent"
gh label create "agent:blocked"      --color "b60205" --description "Needs human attention"
gh label create "agent:to-issues"    --color "0075ca" --description "Trigger: decompose PRD into sub-issues"
gh label create "agent:update-branch" --color "0075ca" --description "Trigger: merge/resolve conflicts"
gh label create "needs-triage"       --color "e4e669" --description "Needs evaluation"
gh label create "ready-for-agent"    --color "0e8a16" --description "Fully specified, agent-ready"
gh label create "ready-for-human"    --color "c2e0c6" --description "Needs human implementation"
```

### 6. Set GitHub secrets

In your repo → Settings → Secrets and variables → Actions:

| Secret | Required | Purpose |
|---|---|---|
| `CLAUDE_CODE_OAUTH_TOKEN` | Yes | Authenticates Claude Code in Actions |
| `AGENT_PAT` | Recommended | Allows label-chaining (re-triggering workflows from within a run). Without it, chained runs won't fire. |

### 7. Install dependencies

```bash
npm install
```

---

## Workflow reference

| Trigger | What fires | What it does |
|---|---|---|
| `agent:implement` on an issue (no sub-issues) | `agent-implement.yml` | Implements the issue, opens a draft PR, kicks off review |
| `agent:implement` on a PRD issue (has sub-issues) | `agent-implement-prd.yml` | Implements sub-issues one at a time, chains automatically |
| `agent:to-issues` on a PRD issue | `agent-to-issues-prd.yml` | Decomposes PRD into sub-issues |
| `agent:review` on a PR | `agent-review.yml` | Reviews the PR, posts inline comments, marks ready for review |
| `agent:implement` on a PR | `agent-implement-pr.yml` | Addresses review comments on the PR |
| `agent:update-branch` on a PR | `agent-update-branch.yml` | Rebases/merges branch to resolve conflicts |
| Issue closed | `agent-promote-queued.yml` | Promotes `agent:queued` issues whose blockers have cleared |
| Daily cron | `architecture-review.yml` | Proposes one architecture improvement as a PRD issue |

## Skills reference

| Skill | What it does |
|---|---|
| `/to-prd-project` | Write a PRD from conversation context and publish as GitHub issue |
| `/to-issues-project N` | Break PRD #N into sub-issues |
| `/do-work` | End-to-end implementation with TDD |
| `/grill-me` | Stress-test a plan through questions |
| `/improve-codebase-architecture-project` | Daily architecture review (runs in CI) |
