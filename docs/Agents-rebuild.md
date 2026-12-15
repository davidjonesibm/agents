# Rebuild Guide: `davidjonesibm/agents`

**Audience:** a local coding agent (GitHub Copilot or Claude Code) working in a clone of `davidjonesibm/agents`, with the repo owner reviewing its work.
**Date of research:** 2026-12-15. Platform behavior changes monthly, so check anything marked _(verify)_ against the installed client before relying on it.
**Goal:** turn a large, Copilot-centric repo written for older models into a **small, portable, tested** set of skills, agents and deterministic hooks and scripts that work in both GitHub Copilot (CLI and VS Code) and Claude Code.

---

## 0. How to use this document (instructions to the rebuilding agent)

1. Read this whole document once, then read the current repo's `README.md`, `agents/`, and two or three `skills/*/SKILL.md` files to confirm the diagnosis in §3.
2. Work in **phases (§7)**, one branch per phase, and open one PR per phase. Do not delete and rewrite everything in a single change.
3. The owner answered the **decisions in §9** on 2026-12-15. Follow them; ask before deviating.
4. Every skill you keep or write has to pass the **eval gate in §8**. A skill that doesn't measurably change agent behavior gets deleted, not polished.
5. Apply the principles here to your own output. Keep files short, explain the reason behind each rule, avoid ALL-CAPS commands, and put every mechanical check in a script.

---

## 1. Latest insights: what changed and what the providers now recommend

### 1.1 Models got smarter, so prompts should get shorter

- **"Default assumption: agents are already very smart. Only add context they don't already have."** For each paragraph, ask whether it justifies its token cost. _(Anthropic, Skill authoring best practices.)_
- **Explain why instead of shouting.** Anthropic's own `skill-creator` tells authors to explain _why_ something matters "in lieu of heavy-handed musty MUSTs". Current models have good theory of mind, and loud CRITICAL/MUST/🚨 language causes over-application and rigid behavior. _(anthropics/skills `skill-creator`.)_
- **Match the level of freedom to how fragile the task is.** Use prose heuristics when several approaches are valid, and exact scripts or commands only when a step is fragile or must be identical every time. _(Anthropic best practices, "degrees of freedom".)_
- **Instructions guide the model but don't guarantee anything.** They don't replace tests, code review or security controls. Start with **one rule for one observed, recurring failure**, test it in a fresh session, then add more only when needed. _(VS Code, Custom instructions docs, approved 2026-12-15.)_

### 1.2 Each mechanism has its own job

| Need                                                                                   | Use                                                                    | Not                                               |
| -------------------------------------------------------------------------------------- | ---------------------------------------------------------------------- | ------------------------------------------------- |
| Facts the agent can't infer: build/test commands, repo layout, non-obvious conventions | **Root instruction file** (`AGENTS.md`), short                         | Long persona prompts                              |
| Specialized, repeatable workflow or domain knowledge, loaded on demand                 | **Skill** (`SKILL.md` + optional `scripts/`, `references/`, `assets/`) | Always-on instructions                            |
| A different **tool boundary** or **isolated context** (read-only reviewer, researcher) | **Custom agent / subagent**                                            | Role-play personas ("You are a senior engineer…") |
| Something that must happen every time (format, lint, block a command, secret scan)     | **Hook** or **CI** calling a script                                    | "ALWAYS run X" in a prompt                        |
| External systems and live data                                                         | **MCP server**                                                         | Agents whose prompt is "MUST call tool X first"   |
| Distribution to many repos or machines                                                 | **Plugins/marketplace** or **`gh skill`**                              | Custom sync scripts and PAT-dispatch workflows    |

Sources: GitHub Copilot customization cheat sheet; VS Code custom agents docs ("give the agent concrete decisions… rather than only naming a persona", "keep shared rules in project instructions", "match tools to the task"); GitHub hooks docs ("hooks run code rather than asking the model to follow a rule").

### 1.3 Skills are the main unit, and they're portable

- **Open standard** ([agentskills/agentskills](https://github.com/agentskills/agentskills)): `SKILL.md` with YAML `name` (must match the directory name, ≤64 chars, lowercase and hyphens) and `description`. Optional `scripts/`, `references/`, `assets/`. Validate with `skills-ref validate` or `gh skill publish --dry-run`.
- **Progressive disclosure:** at startup only `name` and `description` (~100 words) load. The body loads when the skill triggers, and references and scripts load only when needed. Scripts can **run without being loaded into context**.
- **Size limits are ceilings, not targets:** keep `SKILL.md` under 500 lines and about 5k tokens, keep references one level deep, and give any reference over 300 lines a table of contents.
- **The description does the triggering.** Write it in the third person and cover _what it does_ plus _when to use it_. Claude tends to under-trigger, so trigger contexts should be explicit, but tune them with evals rather than keyword stuffing. Jesse Vincent's _superpowers_ adds a power-user refinement: **the description should state only when to use the skill, never summarize its workflow.** An agent that reads a workflow summary in the description follows that summary instead of opening the skill.
- **Skills replace prompt files.** VS Code docs (2026-12-15) say `.prompt.md` runs only in the deprecated _Local_ harness, which will be removed by Feb 2027: "convert existing prompt files to skills."
- **Discovery locations:**
  - Copilot project: `.github/skills/`, `.claude/skills/`, **or** `.agents/skills/`
  - Copilot personal: `~/.copilot/skills/` or `~/.agents/skills/`
  - Claude Code project: `.claude/skills/`; personal: `~/.claude/skills/`
- **Test skills like code.** Anthropic's `skill-creator` runs every eval prompt **with and without the skill** (or against the old version), then grades both. The _superpowers_ "writing-skills" rule is: _"If you didn't watch an agent fail without the skill, you don't know if the skill teaches the right thing."_
- **Don't write skills for** standard practices that are well documented elsewhere, for project-specific conventions (those go in `AGENTS.md`), or for mechanical constraints you can enforce with a linter or regex. _(superpowers, writing-skills.)_

### 1.4 Agents and subagents: built-in ones cover most needs

- Copilot CLI ships built-in **explore, general-purpose, code-review, research, rubber-duck and security-review** agents. Claude Code ships Explore, Plan and general-purpose subagents. Custom orchestrators and "cheap model executor" agents largely duplicate these.
- Use a custom agent for **context isolation or a tool boundary**, not for a persona. A good agent states its task, inputs, stop condition and output format, and lists only the tools it needs.
- In Copilot CLI, a custom subagent **does not receive repository instructions by default**; set `include-custom-instructions: true` if it needs them _(verify)_. Handoffs are interactive stage transitions, not deterministic orchestration, and cloud agents ignore `handoffs`.
- Avoid hardcoding model names in frontmatter. They go stale quickly; the current repo already pins `Claude Sonnet 5 (copilot)` and `Claude Haiku 4.5 (copilot)`. Let the harness choose. **Owner decision:** the only place a model is chosen is the `cross-model-review` skill (§6.2), and even there it picks a model from the _other provider_ at runtime rather than naming one.

### 1.5 Deterministic workflows

- **Hooks** (Copilot CLI, cloud agent and VS Code preview: `.github/hooks/*.json`, `~/.copilot/hooks/*.json`; Claude Code: `settings.json` hooks) run shell commands at lifecycle events. Use `preToolUse` for allow/deny decisions and `postToolUse` for format-after-edit. Hooks run **synchronously**, so keep each one under ~5 s. Event sets differ by surface. _(GitHub hooks docs.)_
- **Skill security caveat:** `allowed-tools` in a skill is experimental and is **not** a permission boundary. A missing tool doesn't guarantee a prompt. Enforce real boundaries with hooks and permissions.
- **Put deterministic logic in scripts that skills call** (the `monitor-ci` skill already does this well). "Solve, don't punt": scripts should handle their own errors and print clear output. _(Anthropic best practices.)_
- **CI:** use `copilot -p` / `claude -p` in headless mode with narrow `--allow-tool` lists, never `--allow-all`. For agentic GitHub Actions use `github/gh-aw`, but keep builds, tests and lint as ordinary deterministic Actions.
- **Plan, then execute, then verify.** Follow explore → plan → implement → review for multi-file work, with tests or expected output as the oracle, and skip the ceremony for small changes. _(VS Code best practices.)_ Spec Kit and superpowers are heavier options to adopt **per task type**, not as mandatory process.
- **12-Factor Agents (HumanLayer):** own your context window and control flow. Good systems are mostly deterministic software with LLM steps where judgment is needed.

### 1.6 Portability facts verified for late 2026

- **Claude Code ≥ 2.1.277 reads `AGENTS.md` when there is no `CLAUDE.md`**, including nested `AGENTS.md` in subfolders. One root `AGENTS.md` now serves Copilot, Claude Code and Codex. _(Claude Code CHANGELOG.)_
- Path-scoped rules are **not** portable. Copilot uses `.github/instructions/*.instructions.md` with `applyTo:`. Claude Code uses `.claude/rules/*.md` with `paths:`. Prefer nested `AGENTS.md` files in subdirectories, which both read, or keep path rules few.
- Agent files are **not** portable. Copilot uses `.github/agents/*.agent.md` with tool aliases like `read`, `search`, `edit`, `execute`. Claude uses `.claude/agents/*.md` with tools like `Read`, `Grep`, `Bash`, `Edit` and fields such as `permissionMode` and `disallowedTools`. Share the body text, but keep separate thin wrappers.
- **Plugins:**
  - Copilot supports **Agent Plugins 1.0**: `plugin.json` plus portable `skills/` and `mcp.json`, with Copilot-only parts under `com.github.copilot/`. The default marketplace is `awesome-copilot`. Repository defaults live in `.github/copilot/settings.json`.
  - Claude Code has its own plugin and marketplace system (`.claude-plugin/plugin.json`, `marketplace.json`).
  - One repo _can_ act as a skills source for both. Check exact manifest layouts against current docs _(verify)_.
- **`gh skill` (GitHub CLI ≥ 2.90, preview):** `gh skill install OWNER/REPO SKILL --agent claude-code --scope user`, with `@version` / `--pin`, and `gh skill update` driven by provenance metadata written into the frontmatter. This replaces most of what `install.mjs` and `sync.mjs` do today.

---

## 2. Signs of bloat from older-model habits (use as a review checklist)

| Bloat pattern                                                                | Why it existed                          | Replace with                                                               |
| ---------------------------------------------------------------------------- | --------------------------------------- | -------------------------------------------------------------------------- |
| ALL-CAPS MUST/NEVER/CRITICAL, emoji alarms                                   | Older models ignored soft instructions  | One-sentence rule with the reason                                          |
| Numbered step-by-step procedures for things the model already does well      | Weak planning                           | Goal, constraints and a "done when" check                                  |
| Personas ("You are an expert…")                                              | Role prompting helped older models      | Task, tools, output contract                                               |
| Orchestrator agents that route to cheap-model executors with tier tables     | Expensive models, no built-in subagents | Built-in subagents and model choice in the harness                         |
| Skill-detection tables inside agents ("if `go.mod` exists, load golang-api") | No automatic skill discovery            | A good skill `description`; discovery is automatic                         |
| Generic framework knowledge dumps (React hooks rules, Docker basics)         | Older models lacked or misremembered it | Delete; keep only **deltas** the model gets wrong (new APIs, team choices) |
| Rules a linter can enforce                                                   | No hooks                                | Linter, formatter, hook or CI                                              |
| The same rule copied in several places                                       | Fear the model would miss it            | One source of truth, referenced elsewhere                                  |
| Cost-gate and token-budget rules inside prompts                              | Manual cost control                     | Harness settings, `/compact`, smaller always-on context                    |
| Custom distribution tooling                                                  | No marketplaces                         | Plugins or `gh skill`                                                      |

---

## 3. Diagnosis of the current repo (snapshot of `main` @ `0ca5144`)

**Size:** 337 files, 3.2 MB. 38 skills totaling about **225,000 words**. 8 agents (~13k words). About 2,800 lines of sync/install JavaScript. 7 docs (~14k words).

### 3.1 Agents (`agents/*.agent.md`, Copilot-only format)

| Agent                         | Words | Finding                                                                                                                                                                                                                                                                                 |
| ----------------------------- | ----- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `rug-orchestrator`            | 2,538 | Pure-dispatch orchestrator with cost gates, T1/T2/T3 model tiers, failure budget, dispatch template, anti-pattern list. Rebuilds what built-in subagents and plan mode now provide. Hardcodes model names. Its "§7 Executing vs Dispatching" exists only to work around its own design. |
| `software-engineer`           | 1,876 | Combines implementer, tester, architect and reviewer. About 40% of the file is a **skill-detection table** that duplicates skill descriptions. Generic advice ("AAA tests", "prefer simple solutions") the model already follows.                                                       |
| `haiku-engineer`              | 393   | No-terminal executor for the tier scheme. Obsolete.                                                                                                                                                                                                                                     |
| `context7`                    | 3,328 | 13 MUST/CRITICAL markers, 🚨 alarms, a scripted tool-call order. Really just an MCP server plus one sentence.                                                                                                                                                                           |
| `foundry`                     | 680   | Meta-agent for writing agents and skills. Overlaps with the `agent-builder` and `skill-builder` skills and with Anthropic's `skill-creator`. Requires "RUG registration".                                                                                                               |
| `app-store-deployment-expert` | 1,500 | Persona with a 25-tool list. Should be a skill.                                                                                                                                                                                                                                         |
| `product-owner`               | 777   | Persona wrapper around the `workmaker-pro` skill.                                                                                                                                                                                                                                       |
| `ci-monitor-subagent`         | 230   | Helper for the vendored `monitor-ci` skill.                                                                                                                                                                                                                                             |

### 3.2 Skills (`skills/`)

- **27 generic "-pro" domain skills** (react, vue, postgres, docker, fastify, flutter, etc.) at **3k–11k words each**, each with 4–12 reference files. Every description starts "Comprehensively reviews…" and many end in long keyword lists. Most content is mainstream framework knowledge current models already have. The rest is a review-only checklist, even though the descriptions claim "reading, writing, or reviewing".
- **Orchestration skills tied to RUG:** `rug-routing` (1,322 words; RUG itself says "do not read `rug-routing`"), `token-optimization` (3,044), `work-planning` (4,088), plus the 1,511-word `skill-templates/local-routing` scaffold.
- **Vendored third-party skills:** `swiftui-pro` (Paul Hudson, includes `agents/openai.yaml` and icons), `appinsights-instrumentation` (Microsoft), `monitor-ci` and `link-workspace-packages` (Nx). These are copied in, so they drift from upstream.
- **High-value, original content worth keeping (trimmed):** `root-cause-analysis` (prove the cause before editing, observation loop, honest "unverified" reporting) and the ideas in `global-instructions/cost-control.instructions.md` (two-attempt failure budget, verify behavior rather than build status, check the pinned dependency version before trusting memory).
- **`dotnet-migration`:** 4,735 words in a single `SKILL.md`, with no progressive disclosure.

### 3.3 Duplication, staleness and breakage

- The failure budget and stop report appear in 3 places: `cost-control`, RUG and `root-cause-analysis`. Model tier tables appear in RUG and `token-optimization`.
- `CLAUDE.md` points to `.claude/agents/` and `.claude/skills/`, which **don't exist**. Claude Code users get a skills table and nothing behind it.
- `.github/workflows/ci.yml` runs `pnpm install/lint/build/test`, but **there's no `package.json`**, so CI can't pass.
- `README.md` says only listed skills sync, while `.github/copilot-instructions.md` says all skills sync by default. They contradict each other.
- Legacy files: `core-agents.json` ("legacy… current sync ignores it"), opt-in→opt-out migration docs, `skill-deps.json` (only needed for the RUG dependency scheme).
- Distribution infrastructure: `sync.mjs` (1,189 LOC), `consumers.json`, `notify-consumers.yml`, `consumer-workflow.yml`, `COPILOT_SYNC_PAT`, fork-mirror mode, `install.mjs` (766 LOC, manifest pruning), `init-templates.*`, `token-audit.mjs`. Most of this now exists natively (§1.6).
- `docs/environment-graph-plan.md` (4,730 words) is an unimplemented plan.

### 3.4 Worth preserving

- Keeping sources outside `.github/` so the repo doesn't load its own skills twice. The new layout handles this differently (§4), but the concern is valid.
- Manifest-based pruning in `install.mjs`, so personal skills aren't overwritten. Keep this only if `gh skill` or plugins don't cover the need.
- The script-backed skill pattern in `monitor-ci/scripts/`.
- Honest-reporting rules: "Unverified — needs a run; check X", and stopping after repeated failure.

---

## 4. Target architecture

Design goals: **one source of truth per concern, portable by default, thin harness-specific wrappers, nothing always-on that isn't needed every turn.**

```text
agents/                                   # repo root (published name unchanged)
├── AGENTS.md                             # ≤60 lines: how to work IN THIS REPO (authoring rules, validate cmd)
├── README.md                             # human-facing: what's here, how to install (≤150 lines)
├── skills/                               # PORTABLE source of truth (agentskills.io format)
│   ├── <skill-name>/
│   │   ├── SKILL.md                      # ≤150 lines typical, hard cap 500
│   │   ├── references/                   # optional, one level deep
│   │   ├── scripts/                      # deterministic helpers the skill calls
│   │   └── evals/evals.json              # required: trigger + behavior evals (§8)
├── agents/                               # only agents that earn their place (§6.3)
│   ├── copilot/<name>.agent.md           # thin wrapper: frontmatter + shared body
│   └── claude/<name>.md                  # thin wrapper: frontmatter + shared body
├── user-instructions/
│   └── personal.md                       # ≤40 lines: cross-repo working style (from cost-control)
├── hooks/
│   ├── copilot/*.json                    # .github/hooks format
│   ├── claude/settings.hooks.json        # Claude settings fragment
│   └── scripts/*.sh                      # shared, tested hook scripts
├── templates/                            # starter files for OTHER repos (AGENTS.md, nested AGENTS.md)
├── plugin/ (or root manifests)           # plugin/marketplace manifests for Copilot + Claude (§6.5)
├── tools/
│   ├── validate.mjs                      # lint frontmatter, size budgets, links, name==dir, no ALL-CAPS spam
│   ├── eval.mjs                          # §8 runner: isolated COPILOT_HOME, one command per arm
│   └── install.mjs                       # owner's symlink installer with manifest (§6.5)
└── .github/workflows/ci.yml              # runs tools/validate.mjs + gh skill publish --dry-run
```

**Why `skills/` stays at the root, not in `.claude/skills` or `.github/skills`:** this repo is a _library_, not a consumer. Keeping skills out of discovery paths stops them auto-loading while you edit them here. If you want them active while working in this repo, symlink `.claude/skills → ../skills` and accept duplicates, or test through the installed copy.

**Personal install targets:**

| Item                  | Copilot (CLI and VS Code)                       | Claude Code                         |
| --------------------- | ----------------------------------------------- | ----------------------------------- |
| Skills                | `~/.copilot/skills/` or `~/.agents/skills/`     | `~/.claude/skills/`                 |
| Agents                | `~/.copilot/agents/*.agent.md`                  | `~/.claude/agents/*.md`             |
| Personal instructions | `~/.copilot/copilot-instructions.md`            | `~/.claude/CLAUDE.md`               |
| Hooks                 | `~/.copilot/hooks/*.json`                       | `~/.claude/settings.json` → `hooks` |

VS Code may show duplicate skills if it reads more than one personal tree. The current README already notes this, and `chat.agentSkillsLocations` controls it.

---

## 5. Authoring standards for the new repo

### 5.1 `AGENTS.md` (in this repo and the template for consuming repos)

- Write it by hand rather than auto-generating it, and keep it under ~60–100 lines. Include only what the agent can't infer: exact build, test and lint commands; directory map; non-obvious conventions; things never to touch.
- No generic advice ("write clean code"), no persona, no style rules a formatter enforces.
- If something only matters in one subtree, put it in a nested `AGENTS.md` there. Both harnesses read nested files.
- If a Claude-specific file is required, use a `CLAUDE.md` that contains only `@AGENTS.md`, or a symlink, so there is still one source.

### 5.2 `SKILL.md`

```markdown
---
name: kebab-name # == directory name
description: >- # third person; WHAT + WHEN; no workflow summary; ≤ ~60 words
  Writes and reviews xUnit v3 tests. Use when a .NET test project references
  xunit.v3, when migrating from xUnit v2, or when tests use IAsyncLifetime/TestContext.
---

# <Title>

<1–3 sentences: what good output looks like and why this skill exists
(which mistake the model makes without it).>

## Key rules / deltas

- <Only things the model gets wrong or that are team decisions. Each with a short "because…">

## Workflow (only if order matters)

1. … (call `scripts/x.sh` for anything deterministic)

## References

- `references/migration-v2-v3.md` — read when migrating from v2.
```

Rules:

- **Content test:** for each line, ask whether a frontier model would get this wrong without it. If not, delete it.
- **Deltas over encyclopedias:** "React 19: `ref` is a prop, `<Context>` replaces `.Provider`, don't hand-memoize when React Compiler is on" is the useful part of an 8,000-word react skill.
- Plain language, no ALL-CAPS commands. Give the reason with each rule.
- Write skills for **writing and reviewing** code. If the skill is a review checklist, name and describe it as one.
- Never hardcode model names (the one exception is `cross-model-review`, which selects by provider at runtime) or "load skill X" instructions. Cross-reference other skills by name only when there's a real dependency.
- Avoid time-sensitive phrasing ("latest version is…"). Put versions in a clearly labeled "as of" line, or tell the agent to read the pinned version from the project.

### 5.3 Agent wrappers

File `agents/copilot/reviewer.agent.md` (frontmatter must be the first line of the file):

```markdown
---
name: reviewer
description: Reviews a diff for behavioral bugs, security issues and missing tests without editing files.
tools: ['read', 'search']
---

Review the supplied changes. Report only actionable findings: file:line, problem, impact, suggested fix.
If you find nothing, say so and list what you could not verify. Do not edit files.
```

The Claude twin uses the same body with `tools: Read, Grep, Glob` _(verify field names in current Claude Code docs)_. Keep each body under ~40 lines. Generate both wrappers from one body file with `tools/validate.mjs` or a tiny build step if you want zero duplication.

### 5.4 Hooks and scripts

- Every hook calls a script in `hooks/scripts/` that runs alone from the command line and has a test, such as a bats test or a Node test with sample JSON input.
- Starter hooks worth offering:
  1. `postToolUse` on edits: run the project formatter.
  2. `preToolUse`: deny destructive commands such as `rm -rf /`, `git push --force` to main, or writes to `.env`.
  3. Optionally, `agentStop` / `Stop`: run quick tests and feed failures back to the agent _(verify per-surface event names)_.
- Keep each hook under ~5 s, validate its JSON input and never log secrets.

---

## 6. Disposition of every current artifact

Legend: **KEEP** (light edit) · **REWRITE** (keep intent, new content) · **MERGE** · **EXTERNALIZE** (install from upstream, stop vendoring) · **DELETE**

### 6.1 Root and infrastructure

| Path                                                                                                                                                     | Action                                                 | Notes                                                                                                                                                                                                                                                                            |
| -------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `CLAUDE.md`                                                                                                                                              | DELETE → `AGENTS.md`                                   | Broken `.claude/` references. Add a `CLAUDE.md` containing `@AGENTS.md` only if older Claude Code versions need it.                                                                                                                                                              |
| `.github/copilot-instructions.md`                                                                                                                        | REWRITE → root `AGENTS.md`                             | ≤60 lines about authoring in this repo.                                                                                                                                                                                                                                          |
| `README.md`                                                                                                                                              | REWRITE                                                | ≤150 lines: catalog plus install instructions.                                                                                                                                                                                                                                   |
| `global-instructions/cost-control.instructions.md`                                                                                                       | REWRITE → `user-instructions/personal.md`              | Owner likes the current cost controls, so keep the behaviors and cut the wording: two attempts then stop with the report format, verify behavior not just build status, check pinned dependency versions before trusting memory, ask before broad scans. Drop the output-padding table; current models with brevity settings handle it. New cost lessons go to the `cost-learning` skill (§6.2), not here. |
| `sync.mjs`, `sync.sh`, `consumers.json`, `consumer-workflow.yml`, `.github/workflows/notify-consumers.yml`, `.copilot-deps*.json`, fork/source mode docs | DELETE                                                 | Replaced by `gh skill` plus `tools/install.mjs` (§6.5).                                                                                                                                                                                                                          |
| `install.mjs`, `install.sh`, `install.config.example.json`, `lib/`                                                                                       | REWRITE → `tools/install.mjs` (≤150 LOC)               | Owner's machine: symlink install, so edits (including `cost-learning` updates) land in this repo. Keep the include/exclude selection idea; drop profiles and the fork mode.                                                                                                       |
| `install.config.json` (gitignored, personal)                                                                                                             | KEEP as local input                                    | Its `includeSkills` list is the owner's real stack: .NET (server, xUnit v3, Testcontainers, Respawn, Coverlet, Dapper, MediatR, migration), Postgres, Docker, API design, Insomnia, App Insights, RCA, user stories. Use it as Phase 3's priority order. `tools/install.mjs` reads the same keys. |
| `docs/local-routing-to-handle.md`                                                                                                                        | DELETE                                                 | Open issues about `local-routing` and opt-in/opt-out sync. Moot once Phase 2 and Phase 5 delete both.                                                                                                                                                                            |
| `docs/Agents-rebuild.md` (this file)                                                                                                                     | DELETE in Phase 6                                      | Working plan. Tick phases off here until then.                                                                                                                                                                                                                                   |
| `ignored/`                                                                                                                                               | Leave as is                                            | Gitignored scratch space.                                                                                                                                                                                                                                                        |
| `init-templates.*`, `instruction-templates/`                                                                                                             | REWRITE → `templates/AGENTS.md` (+ one nested example) | Instruction templates collapse into one short starter.                                                                                                                                                                                                                           |
| `core-agents.json`, `skill-deps.json`, `skill-templates/`                                                                                                | DELETE                                                 | Exist only for the RUG and sync dependency scheme.                                                                                                                                                                                                                               |
| `token-audit.mjs`, `docs/token-optimization.md`                                                                                                          | DELETE (or move to a personal gist)                    | Not agent content. GitHub billing shows actual usage.                                                                                                                                                                                                                            |
| `docs/environment-graph-plan.md`, `docs/codebase-graph.md`                                                                                               | DELETE or move to an issue                             | Unimplemented plan.                                                                                                                                                                                                                                                              |
| Other `docs/*`                                                                                                                                           | DELETE                                                 | Folded into the README.                                                                                                                                                                                                                                                          |
| `.github/workflows/ci.yml`                                                                                                                               | REWRITE                                                | Run `node tools/validate.mjs` and `gh skill publish --dry-run`. No pnpm.                                                                                                                                                                                                             |

### 6.2 Skills

| Skill(s)                                                                                                                                                                                                                               | Action                                                                                            | Notes                                                                                                                                                                                                                      |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `root-cause-analysis`                                                                                                                                                                                                                  | KEEP, trim to ≤120 lines                                                                          | Best original content. Remove the subagent-tier instructions. Keep "prove cause before editing", the observation loop, ruled-out list and honest stop.                                                                     |
| **New:** `current-docs`                                                                                                                                                                                                                | CREATE first in Phase 3                                                                           | Owner's goal for domain skills is up-to-date APIs. This skill fetches them on demand instead of storing them: read the project's pinned version (lockfile, `.csproj`, `go.mod`), then pull docs for that version (Context7 MCP if configured, otherwise official docs or release notes via web fetch, otherwise package source), and say which version it read. It absorbs the `context7` agent. Its eval asks about APIs released after the model's training cutoff. |
| `react-pro`, `vue-pro`, `tanstack-query-pro`, `zustand-pro`, `xunit-v3-pro`, `testcontainers-dotnet-pro`, `respawn-pro`, `coverlet-pro`, `pocketbase-pro`, `supabase-pro`, `fastify-pro`, `insomnia-pro`, `appium-wdio-pro`, `pwa-pro` | **Three-arm eval, then REWRITE as delta skills or DELETE**                                        | Compare baseline, `current-docs` alone, and `current-docs` plus the domain skill. Delete the domain skill if `current-docs` alone matches it. Keep only what fetched docs don't fix: team decisions, gotchas the docs don't flag, and fiddly setup. Target ≤150 lines. Start with the owner's stack (see `install.config.json` in §6.1). |
| `docker-pro`, `postgres-pro`, `golang-api`, `dotnet-server`, `api-design-pro`, `mediatr-pro`, `dapper-pro`, `caddy-pro`, `android-kotlin-pro`, `flutter-pro`, `mobile-uiux-pro`                                                        | **Default DELETE** unless the three-arm eval shows value                                          | Mainstream knowledge. `api-design-pro` holds a _personal_ 3-layer architecture opinion, so keep that opinion as a short skill if you still want it enforced.                                                               |
| `recoil-pro`                                                                                                                                                                                                                           | DELETE                                                                                            | Recoil is archived/unmaintained _(verify)_.                                                                                                                                                                                |
| `dotnet-migration`                                                                                                                                                                                                                     | REWRITE                                                                                           | Split the 4,735-word body into a ≤150-line workflow plus references, or delete if unused.                                                                                                                                  |
| `agent-builder` + `skill-builder` + `foundry` agent                                                                                                                                                                                    | MERGE → one `authoring-agent-customizations` skill **or** EXTERNALIZE Anthropic's `skill-creator` | Must encode this guide's §5 standards and the §8 eval loop, not VS Code tool-ID tables that go stale.                                                                                                                      |
| `workmaker-pro` + `product-owner` agent                                                                                                                                                                                                | MERGE → `writing-user-stories` skill                                                              | Keep the templates and INVEST checks; drop the persona.                                                                                                                                                                    |
| `rug-routing`, `token-optimization`, `work-planning`                                                                                                                                                                                   | DELETE                                                                                            | Orchestration scaffolding. Built-in plan mode replaces `work-planning`. Seed `cost-learning` with any `token-optimization` lesson that still applies, such as prompt-cache-friendly ordering.                              |
| **New:** `cost-learning`                                                                                                                                                                                                               | CREATE in Phase 4                                                                                 | Self-improving cost skill. It records a lesson when a session shows a measurable saving or waste (tokens, premium requests, retries) without a loss in quality. Each lesson is one line: what happened, evidence, rule. Lessons go in `references/lessons.md`, capped at about 40 lines. When a lesson repeats, promote it to `user-instructions/personal.md` or a hook and remove it from the list. Writes are proposed as a diff to this repo for the owner to approve; the symlink install makes that possible. A `scripts/` helper reads usage data where available (Copilot session store, `/usage`; Claude Code `/cost`) _(verify)_. |
| **New:** `cross-model-review`                                                                                                                                                                                                          | CREATE in Phase 4                                                                                 | Reviews one provider's output with a model from another provider (Anthropic author, OpenAI reviewer, and the reverse). The skill identifies the author's provider, lists the available models at runtime and picks the strongest one from another provider, so no model names are written down. In Copilot, use a subagent with a model override or `copilot -p --model <picked>`. In Claude Code, call `copilot -p` from the shell. The reviewer is read-only and returns findings in the format from §5.3. This is the only skill the validator allows to set a model. |
| `swiftui-pro`, `appinsights-instrumentation`, `monitor-ci`, `link-workspace-packages`                                                                                                                                                  | EXTERNALIZE                                                                                       | Install from upstream with `gh skill install … --pin`. Record them in the README "recommended third-party skills" list. Don't vendor copies. Check licenses.                                                               |

### 6.3 Agents

| Agent                                | Action                                      | Replacement                                                                                                                                                                         |
| ------------------------------------ | ------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `rug-orchestrator`, `haiku-engineer` | DELETE                                      | Built-in subagents (explore, general-purpose, code-review, rubber-duck) and harness model selection.                                                                                |
| `software-engineer`                  | DELETE                                      | The default agent plus auto-discovered skills. Move any unique bits (e.g. "close out against the todo list", "report unverified items") into `user-instructions/personal.md`.       |
| `context7`                           | MERGE into `current-docs` skill             | Keep Context7 (or similar) as optional MCP config that the skill uses when it's present.                                                                                            |
| `app-store-deployment-expert`        | REWRITE → `mobile-release` skill            | With scripts for checks such as signing-identity verification, if useful.                                                                                                           |
| `product-owner`                      | MERGE into the `writing-user-stories` skill | —                                                                                                                                                                                   |
| `foundry`                            | MERGE into the authoring skill              | —                                                                                                                                                                                   |
| `ci-monitor-subagent`                | EXTERNALIZE with `monitor-ci`               | —                                                                                                                                                                                   |
| **New (optional)** `reviewer`        | CREATE (Copilot + Claude wrappers)          | Read-only, with an output contract. Only if the built-in code-review agent is insufficient in your eval.                                                                            |

### 6.4 Expected end state

About 6–15 skills (each ≤150 lines on average, including the new `current-docs`, `cost-learning` and `cross-model-review`), 0–2 custom agents, 1 short `AGENTS.md`, 1 personal instructions file, 2–3 tested hooks, a validator, an eval runner and about 400 LOC of tooling. That is roughly **a 90–95% reduction in words**.

### 6.5 Distribution (replaces `sync.mjs` and the consumer dispatch)

**Owner decision:** keep it local and shareable as a plain GitHub repo, with no marketplace.

1. **Owner's machine:** `tools/install.mjs` symlinks `skills/*` into `~/.copilot/skills` and `~/.claude/skills`, and agents into the matching folders. Because they are symlinks, edits made by an agent (such as `cost-learning` lessons) show up as diffs in this repo. The installer keeps a manifest so it only prunes what it installed, and reads `includeSkills`/`excludeSkills` from `install.config.json`.
2. **Everyone else:** `gh skill install davidjonesibm/agents <skill> --agent github-copilot|claude-code --scope user`, pinned with `--pin`, updated with `gh skill update`.
3. **Versioning:** `gh skill publish --tag vX.Y.Z` creates a tagged release and adds the `agent-skills` topic. `gh skill publish --dry-run` checks every skill against the agentskills.io spec, so CI uses it in place of `skills-ref`.

Consuming repos hold their own `AGENTS.md` and install only the skills they need. Drop the PAT-based push-sync.

---

## 7. Phased execution plan

Each phase is one PR. "Done when" items are binary.

**Phase 0: Baseline and guardrails**

- Tag commit `a93d1a5` (message "v1-legacy") as the git tag `v1-legacy` and push the tag. Today it is only a commit message, so it isn't a tag yet.
- Write `tools/validate.mjs`. It checks: frontmatter parses; `name` == directory; description length ≤ 1024 chars and no first or second person; `SKILL.md` ≤ 500 lines and warns over 150; reference links resolve; no file has more than 3 ALL-CAPS imperative words (MUST/NEVER/ALWAYS/CRITICAL); no `model:` or model names outside `skills/cross-model-review/`.
- Fix CI to run the validator and `gh skill publish --dry-run`. Node is managed by nvm locally, so CI uses `actions/setup-node`.
- _Done when:_ CI is green on a branch where the validator reports, but doesn't yet fail on, existing violations.

**Phase 1: Root instruction files**

- Replace `CLAUDE.md` and `.github/copilot-instructions.md` with a root `AGENTS.md` (≤60 lines). Write `user-instructions/personal.md` (≤40 lines) from `cost-control`. Rewrite the README skeleton.
- _Done when:_ in a fresh Copilot CLI session and a fresh Claude Code session in this repo, asking "how do I validate a skill here?" returns the validator command without being told.

**Phase 2: Delete orchestration scaffolding**

- Remove RUG, Haiku Engineer, Software Engineer, `rug-routing`, `token-optimization`, `work-planning`, `skill-templates/`, `skill-deps.json` and `core-agents.json`.
- _Done when:_ `grep -ri "rug\|haiku\|runSubagent\|T1\|T2\|T3"` finds no active content.

**Phase 3: Eval and rebuild skills** (largest phase; batch 3–5 skills per PR)

- First PR: write `tools/eval.mjs` (the §8 runner) and the `current-docs` skill, and prove `current-docs` beats baseline. Every domain-skill eval after that has three arms.
- For each remaining skill, in the priority order from `install.config.json`, run the §8 loop. Delete skills that fail. Rewrite survivors as delta skills.
- Externalize vendored skills.
- _Done when:_ each remaining skill has `evals/evals.json`, passes the validator with no warnings, and its eval shows the with-skill run beats the strongest other arm on at least one assertion and doesn't regress on any.

**Phase 4: Agents, hooks, new workflow skills**

- Merge foundry, product-owner and app-store into skills. Add the 2–3 tested hooks.
- Create `cross-model-review` and `cost-learning` (§6.2), each with evals. For `cross-model-review`, the eval plants a known bug in a sample diff and checks that the reviewer, running on another provider's model, reports it. Create the `reviewer` agent wrappers only if `cross-model-review` needs one.
- _Done when:_ hook scripts have passing tests, both new skills pass §8, and each agent wrapper is discovered in both harnesses (list agents in Copilot CLI with `/agent`, and in Claude Code with `/agents`).

**Phase 5: Distribution**

- Write `tools/install.mjs` (symlink plus manifest, §6.5) and publish the first tagged release with `gh skill publish`. Delete `sync.mjs` and related files. In `davidjonesibm/commerce-api`, remove `.copilot-deps.json` and the sync workflow. Breaking it is fine (owner decision).
- _Done when:_ a clean `COPILOT_HOME` plus `gh skill install` gives working skills in Copilot CLI (and in Claude Code, once it's installed), and `commerce-api` has no sync workflow.

**Phase 6: Documentation and cleanup**

- The README lists each skill with a one-line description, install commands for both harnesses, and the authoring rules (link to `AGENTS.md`). Delete `docs/` remnants.
- _Done when:_ the repo has no file the validator or this guide doesn't account for.

---

## 8. Skill eval gate (the main step older repos skip)

For each candidate skill:

1. **Write 3–5 realistic task prompts** where the skill _should_ matter, plus 3–5 near-miss prompts where it _shouldn't_ trigger. Save them to `skills/<name>/evals/evals.json`:
   ```json
   {
     "skill": "xunit-v3-pro",
     "evals": [
       {
         "id": "migrate-iasynclifetime",
         "prompt": "Convert this v2 fixture to xUnit v3 …",
         "files": ["fixtures/LegacyFixture.cs"],
         "assertions": [
           "uses ValueTask InitializeAsync",
           "references xunit.v3 package"
         ]
       },
       {
         "id": "no-trigger-nunit",
         "prompt": "Add a NUnit test for …",
         "should_trigger": false
       }
     ]
   }
   ```
2. **Run the baseline in an isolated session.** Your personal skills are installed globally, so a plain `copilot -p` run would load them and the baseline would be contaminated. Don't uninstall them; isolate the run instead. Verified with Copilot CLI 1.0.127 on 2026-12-15:
   ```sh
   # COPILOT_HOME hides ~/.copilot/* and ~/.agents/skills; an empty one has no stored login, hence GH_TOKEN.
   # COPILOT_SKILLS_DIRS: leave $T/skills empty for baseline; symlink skill dirs in for the other arms.
   T=$(mktemp -d); mkdir -p "$T/home" "$T/skills"
   cp -R sample-project "$T/work" && cd "$T/work"   # outside any repo with .github/skills
   COPILOT_HOME="$T/home" COPILOT_SKILLS_DIRS="$T/skills" GH_TOKEN="$(gh auth token)" \
     copilot -p "<prompt>" -s --no-custom-instructions --allow-tool='write,shell'
   ```
   Only the CLI's built-in skills load alongside whatever is in `$T/skills`. Claude Code isn't installed yet; when it is, use `CLAUDE_CONFIG_DIR` the same way _(verify)_. `tools/eval.mjs` wraps this so each arm is one command.
3. **Run the other arms** (with the skill; for domain skills, also `current-docs` alone) under identical settings, symlinking the skill dirs into `$T/skills`.
4. **Grade** each assertion against both outputs, by script where possible and by a separate grading session otherwise. Record pass rate, tokens and time.
5. **Decide:**
   - Baseline already passes everything: delete the skill.
   - With-skill wins: trim the skill until it stops winning, then restore the last line removed. This finds the minimum effective content.
   - Description mis-triggers: rewrite the description only, then rerun the trigger prompts.
6. Repeat on the cheapest model you'll realistically use. Anthropic advises testing with every model you plan to use, since what's enough for Opus may be too little for Haiku.

Anthropic's `skill-creator` (in `anthropics/skills`) automates this loop with a benchmark viewer. Install it and use it instead of building your own if it runs in your setup.

---

## 9. Owner decisions (answered 2026-12-15)

1. **Distribution:** local and shareable as a plain GitHub repo, with no marketplace. → Symlink installer for the owner, `gh skill` for others (§6.5).
2. **Domain skills:** the goal is up-to-date APIs, whether through maintained skills or on-demand lookup. → Build `current-docs` first. Domain skills survive only if they beat it in a three-arm eval (§6.2, §8).
3. **Cost controls:** keep the current ones, and keep learning and saving new ways to cut cost without losing quality. → `user-instructions/personal.md` plus the self-improving `cost-learning` skill (§6.2).
4. **Model pinning:** none anywhere, except in review. → The `cross-model-review` skill picks a reviewer from the other provider at runtime (§6.2).
5. **`commerce-api`:** breaking it is fine; starting fresh.
6. **History:** the legacy state is committed (`a93d1a5`). Rewrite in place on this repo and tag that commit `v1-legacy` (Phase 0).

---

## 10. Sources

Verified 2026-12-15 unless noted. Some primary Anthropic pages (code.claude.com, anthropic.com/engineering) were unreachable from the research environment. Anthropic guidance was taken from its GitHub repos and from a verbatim mirror of the official skill best-practices page bundled in `obra/superpowers`.

**Provider: Anthropic**

- Agent Skills open spec: https://github.com/agentskills/agentskills (docs/specification.mdx)
- Anthropic skill-creator (MUSTs vs. why, under-triggering, with/without-skill evals, description optimization): https://github.com/anthropics/skills/blob/main/skills/skill-creator/SKILL.md
- Anthropic "Skill authoring best practices" (concise, degrees of freedom, descriptions, progressive disclosure, test across models, solve-don't-punt), mirrored at: https://github.com/obra/superpowers/blob/main/skills/writing-skills/references/anthropic-best-practices.md (original: https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices)
- Claude Code CHANGELOG (AGENTS.md support ≥2.1.277, nested AGENTS.md fixes, plugin `engines`, `context: fork` skills): https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md
- Claude Agent SDK (allowed_tools is auto-approve, not removal): https://github.com/anthropics/claude-agent-sdk-python

**Provider: GitHub and Microsoft**

- Copilot customization cheat sheet: https://docs.github.com/en/copilot/reference/customization-cheat-sheet
- Agent skills (locations, `gh skill`): https://docs.github.com/en/copilot/concepts/customizations/agent-skills · https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/add-skills
- Hooks: https://docs.github.com/en/copilot/concepts/customizations/hooks · https://docs.github.com/en/copilot/reference/hooks-reference
- Plugins and marketplaces (Agent Plugins 1.0): https://docs.github.com/en/copilot/concepts/customizations/plugins · https://docs.github.com/en/copilot/reference/plugin-and-marketplace-reference
- Custom agents and CLI (built-ins, `include-custom-instructions`, `strict-tools-list`): https://docs.github.com/en/copilot/concepts/customizations/custom-agents · https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli · https://docs.github.com/en/copilot/reference/custom-agents-configuration
- Copilot CLI programmatic mode: https://docs.github.com/en/copilot/reference/copilot-cli-reference/cli-programmatic-reference
- VS Code docs source (best practices; custom instructions; custom agents; prompt files deprecated → skills; skills reference by harness): https://github.com/microsoft/vscode-docs/tree/main/docs/agents and https://github.com/microsoft/vscode-docs/tree/main/docs/agent-customization
- GitHub Agentic Workflows: https://github.com/github/gh-aw · Spec Kit: https://github.com/github/spec-kit · Awesome Copilot (inspect before installing): https://github.com/github/awesome-copilot

**Power users**

- Jesse Vincent, _superpowers_ (skills as TDD for docs; description = when, not workflow; don't write skills for mechanical constraints): https://github.com/obra/superpowers
- HumanLayer, _12-Factor Agents_ (own your context and control flow; mostly deterministic software): https://github.com/humanlayer/12-factor-agents
- Not directly verified (sites unreachable), so treat as heuristics: HumanLayer's "Writing a good CLAUDE.md" (keep the root file short, don't auto-generate it, instruction-count budget around 150–200), Simon Willison on skills vs. MCP, and the GitHub Blog's "How to write a great agents.md" (lessons from 2,500+ repos: commands first, concrete examples, clear boundaries).
