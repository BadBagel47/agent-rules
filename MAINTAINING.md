# Maintaining the global agent rules

Applies only when working in BadBagel47/agent-rules.

- Proposals are tracked in BACKLOG.md with IDs AR-001, AR-002 … and a status (Förslag, I utkast, Publicerad, Nekad).
- An agent may propose changes to these rules. Changes the user has approved are first collected in the draft drafts/AGENTS-next.md, never directly in AGENTS.md. The draft is never in effect.
- The draft is a full copy of AGENTS.md with the changes applied, marked as a draft at the top, with the changes listed under "Unreleased" in drafts/CHANGELOG-next.md (a draft of CHANGELOG.md, created from CHANGELOG.md). If the draft is missing: create it from the current AGENTS.md.
- The original lives in the public repo BadBagel47/agent-rules. If the agent lacks write access: ask the user to grant access (e.g. add the repo to the session) and give ready-made steps for it.
- Publish only when the user explicitly says so (e.g. "Publicera reglerna"). Then:
  1. Save the current AGENTS.md unchanged as versions/AGENTS-vX.Y.md.
  2. Copy the draft to AGENTS.md, remove the draft marking and set the new version number and today's date:
     - X (major) when existing content in repos must be changed, moved or removed, e.g. new file structure or new ID system.
     - Y (minor) for clarifications and additions, including new sections or notes that are only added.
  3. In CHANGELOG.md, replace "Unreleased" with a line: version, date and a short description of what changed.
  4. Mark the published proposals as Publicerad with the version and move them to BACKLOG-DONE.md.
  5. Delete the drafts.
- SETUP.md and WEB.md are part of the rules: every change to them goes through the same backlog, draft (drafts/SETUP-next.md, drafts/WEB-next.md) and publication, gets a new rules version and is listed in CHANGELOG.md, so that repos notice it. Keep each rule in one place, and keep AGENTS.md to what is needed every session.
- The rules are written in English. The user may describe the change in Swedish.
- Commit and push to main per the normal rules and report the new version.
- After every publication, give the user this message in its own code block, to paste into the agent of any repo. It works whether or not the repo has followed the rules before, and it names no version:
  `Läs de senaste agentreglerna i https://raw.githubusercontent.com/BadBagel47/agent-rules/main/AGENTS.md och bekräfta vilken version du följer. Anpassa repot om det behövs och visa sedan aktuella förslag enligt reglerna.`

