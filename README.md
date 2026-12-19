# Claude Code SOC workflow

Personal Claude Code agents and skills for an authorized SOC / security-engagement workflow:
scoping, passive and active recon, detection engineering, validation, and reporting.

- `agents/` — subagent definitions (blue-team, red-team, purple-team, detection-engineering)
- `commands/` — slash-command skills (`setup-soc`, `scan-subnet`, `osint-recon`,
  `validate-logs`, `generate-report`)
- `skills/` — `soc-tooling-notes`, `controlled-language`

Copy into `~/.claude/` (agents → `agents/`, commands → `commands/`, skills → `skills/`).

Pairs with [dfir-training](https://github.com/El-Zilcho01/dfir-training) (log triage,
malware forensics, IR playbooks, SOC-analyst study). `purple-team`, `detection-engineering` and
`validate-logs` hand off to its `log-analysis` agent; `blue-team` hands maldoc/malware work to
`malware-forensics`. Both repos work standalone — those hand-offs just need the other installed.

Engagement-specific data (clients, scopes, targets, authorizing parties) has been removed or
replaced with placeholders. Examples use documentation IP ranges. For authorized security work only.
