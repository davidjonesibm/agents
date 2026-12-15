# local-routing — Open Issues To Handle

The sync/install model changed (agents went opt-out, install.mjs gained include/exclude
filtering) after `local-routing` and `rug-routing` were written. These are unreconciled as a
result. Not fixed yet — decide the intended behavior, then update the affected files.

## 1. "Optional agent" framing is stale

`sync.mjs` syncs **all** agents by default now (`excludeAgents` to opt out) — there is no more
opt-in `agents` array; supplying one makes `sync.mjs` hard-error with a migration message. That
means Product Owner, App Store Deployment Expert, and CI Monitor Subagent already sync to every
consumer repo unless explicitly excluded.

`skill-templates/local-routing/SKILL.md` Section 1 still says _"Add an optional agent to your
`.copilot-deps.json` `agents` array"_ — that instruction now fails. Needs rewording to: these
agents are present by default; local-routing is for **routing rules**, and `excludeAgents` is
how you remove one you don't want.

## 2. Agents vs. skills use different opt models

- Agents (`sync.mjs`): opt-**out** — `excludeAgents: [...]`, everything else syncs.
- Skills (`sync.mjs`): opt-**in** — `skills: [...]`, default is none.
- `.github/copilot-instructions.md` describes skills as opt-out (`excludeSkills`) — that key
  doesn't exist in `sync.mjs`. Either the docs or the code is wrong.

Decide which model skills should use, then fix whichever side is stale (`sync.mjs` or
`copilot-instructions.md`).

## 3. Global install has no repo-scoped override at all

`install.mjs` installs the same roster machine-wide; there's no per-workspace `local-routing`
equivalent for it (`install.mjs`'s own header comment says the scaffold "stays per-repo by
design"). A globally-installed RUG now gets a correctly-reconciled roster (fixed), but has no
cost-policy or routing overrides anywhere — every workspace on the machine gets identical
defaults. Decide if that's acceptable or if global install needs its own override file.

## 4. `rug-routing` base/override contract is broken

`agents/rug-orchestrator.agent.md` Section 5 says _"do not read `rug-routing` — this table
replaces it."_ But `skills/rug-routing/SKILL.md`'s own header, and this local-routing template,
both describe RUG reading `rug-routing` first and `local-routing` second. Pick one:

- Restore "read `rug-routing` first, `local-routing` second" in `rug-orchestrator.agent.md`, or
- Deprecate `rug-routing/SKILL.md` and strip the base/override language from its header and
  from this template.

## 5. Roster reconciliation now runs in both installers — confirm parity

`install.mjs` and `sync.mjs` both rewrite `rug-orchestrator.agent.md`'s `agents:` frontmatter
from a shared `lib/rug-roster.mjs` (fixed — previously only `sync.mjs` did this). No further
action needed here, but worth a regression check next time either installer's agent-filtering
logic changes, since roster correctness silently depends on that shared call still happening.
