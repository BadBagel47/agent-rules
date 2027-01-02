# Backlog – agent rules

Proposals for changes to the global agent rules (AGENTS.md).

- IDs: AR-001, AR-002 … (AR = agentregler), one running series, so they are not confused with IDs in project repos. Earlier IDs (F-001, B-003 …) were renamed to AR- with the same number in version 1.4.
- Status: **Förslag** (not yet decided) · **I utkast** (approved, in drafts/AGENTS-next.md) · **Publicerad** (in a released version) · **Nekad** (declined).
- Everything up to and including version 1.1 is described in CHANGELOG.md.

## Open

| ID | Status | Description | Source |
|---|---|---|---|
| AR-041 | Förslag (parkerad 2026-12-11) | Sessions cannot always message each other: the auto mode classifier blocked a status reply from agent-rules to trythis-infra, although the owner allows such messages. Proposal: each repo adds an allow rule for the cross-session send_message tool to its committed Claude Code settings, so sessions can answer each other without being stopped. Only sessions with a single repo read those settings; the rule grants no other access. Parked by the owner. | Owner via agent-rules session, 2026-12-11; checked 2026-12-30: allow rules in a repo's settings are not read in Anthropic-hosted cloud sessions, so the idea would not work as described |

Published and declined proposals: [BACKLOG-DONE.md](BACKLOG-DONE.md) (search it when needed; do not read it in full).
