# Team Root Cause

> A multi-agent incident postmortem workshop. Instead of one person writing a retrospective, five perspectives cross-examine the same incident until only one root cause survives — and the output is a list of fixes you can actually execute.

[中文](README.md) | English · Workshop rules (written for the AI) live in [SKILL.md](SKILL.md)

## The problem

A single reviewer — human or agent — only sees their own layer:

- Engineers see "cache stampede, retries killed the downstream"
- Team leads see "nobody did a capacity review; alert thresholds unchanged for three years"
- Leadership sees "reliability budget cut for three quarters in a row"

You need all three to build the full causal chain. This workshop turns each layer into a separate agent that speaks in parallel, adds a dedicated skeptic whose job is to shoot down the emerging consensus, and converges on a single root cause instead of a list of "possible causes".

## Roles: two dimensions

**Dimension 1 — level** (how high the agent looks)

| Level | Code | What it tends to attribute to |
|---|---|---|
| Contributor | `contributor` | Code, config, concrete operations |
| Owner | `owner` | Technical decisions, process, collaboration |
| Manager | `manager` | Resourcing, cross-team coordination |
| Executive | `executive` | Culture, technical strategy, investment |

**Dimension 2 — job role** (which direction it looks): backend, frontend, QA, PM, SRE, plus a mandatory **skeptic** that challenges whatever the group has agreed on.

The two combine, and an optional "domain perspective" grounds the role in your field — e.g. an SRE for payment settlement, a backend engineer for a recommendation engine.

## Five phases

| Phase | Goal | Round cap |
|---|---|---|
| 1. Problem framing | Turn "the system is slow" into a falsifiable problem statement | 6 |
| 2. Timeline & evidence | Facts only: what happened, what changed, who did what | 8 |
| 3. Multi-angle analysis | Each role attributes in parallel, producing candidate causes and reasoning chains | 16 |
| 4. Convergence | Drop the candidates that cannot explain all the evidence | 8 |
| 5. Remediation | Stop-the-bleeding / fix-the-cause / prevent-recurrence, each with an owner and an exit criterion | 8 |

Hitting the cap forces the workshop forward; several rounds without new information ends a phase early. It does not spiral.

Phase 3 supports three methods, alone or mixed: **5 Whys**, **fishbone** (6M), **FTA** (AND/OR fault tree).

## Getting started

### Option 1 — inside an AI coding tool (recommended)

```bash
git clone https://github.com/honeyfansy/team-root-cause.git ~/workspace/claude-code/skills/team-root-cause
```

Then just ask:

> Use team-root-cause to review this incident: <incident description / timeline / key logs>

It will ask which levels and roles to use, which attribution method, and how often you want to be consulted — then walk the phases.

### Option 2 — local web canvas (optional)

```bash
npm install
cp packages/backend/.env.example packages/backend/.env   # set LLM_API_KEY / LLM_BASE_URL
npm run dev                                              # backend :3002, frontend :5174
```

Open http://localhost:5174 to watch cards land on the board as the discussion runs.

## What a run looks like

Scenario (fictional): a flight-search endpoint starts timing out at 10:05.

| Phase | Typical output |
|---|---|
| 1 | Problem statement: `10:05–10:22 search P99 went from 180ms to 12s, 37% error rate, domestic routes only` |
| 2 | Timeline: `09:58 deploy v3.2.1` → `10:03 upstream airline API change` → `10:05 timeouts`; evidence: connection pool saturation graph |
| 3 | Backend blames retry storms; SRE blames pool sizing; QA notes the regression suite has no upstream-timeout case; the CTO notes no capacity review in three months |
| 4 | Converges: the root cause is **missing circuit breaking on upstream timeouts, with retries amplifying traffic into a saturated pool**. "No capacity review" is filed as a systemic contributor, not this incident's root cause |
| 5 | Fixes: add circuit breaking and a retry ceiling (stop the bleeding) / isolate pools per upstream (fix the cause) / add upstream timeouts to regression (prevent recurrence) |

The final report has a fixed shape, so it can be pasted straight into your postmortem template:

```
Summary / Participants / Method / Timeline / Candidate causes /
Root cause / Unconfirmed candidates / Remediation / Phase log / User decisions / Open questions
```

## Repository layout

```
SKILL.md              workshop rules: roles, phases, cards, prompt templates (for the AI)
设计思路.md            design rationale and evolution notes
configs.json          saved role presets; edit by hand to pin your own
packages/shared       card / session / canvas type definitions
packages/backend      web orchestration: concurrent agents, WebSocket, LLM calls
packages/frontend     canvas UI (React + Vite)
```

## Configuration

- **Role presets** in `configs.json` — e.g. a lean 3-role preset and a full 7-role preset; pick at startup.
- **Intervention mode** — `smart_pause` (default; only asks on disagreement and real decisions), `automatic`, `manual`.
- **API key** — the web build reads `packages/backend/.env`, or is configured in the UI into `llm.config.json` (OpenAI-compatible endpoints and custom `baseURL` supported).

## FAQ

**What is the minimum number of roles?** Facilitator, two domain roles, and the skeptic. Fewer than that and it degrades into a monologue.

**Doesn't this burn a lot of tokens?** Each phase is capped and ends early when nothing new appears, which is usually cheaper than an open-ended chat that keeps circling.

**The incident data is sensitive.** Everything runs locally; the web build only talks to the LLM endpoint you configure.

**How is this different from asking an AI "what's the root cause"?** Role isolation and phase constraints: agents cannot see each other's conclusions, so they do not converge by agreement, and the skeptic is only rewarded for breaking the consensus.

## Related workshops

- [team-product-workshop](https://github.com/honeyfansy/team-product-workshop) — requirement discovery and PRD review
- [team-architecture-kata](https://github.com/honeyfansy/team-architecture-kata) — system architecture design
- [team-brainstorming](https://github.com/honeyfansy/team-brainstorming) — structured brainstorming
- [agent-timeline](https://github.com/honeyfansy/agent-timeline) — session tracing across AI tools