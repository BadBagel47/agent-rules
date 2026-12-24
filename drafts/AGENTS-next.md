> **DRAFT – NOT IN EFFECT.** The rules in effect are in [AGENTS.md](../AGENTS.md).

# AGENT RULES, version 1.20 (2026-12-24)

Global agent rules (Swedish: *övergripande agentregler*) for all AI agents working in the user's GitHub repositories. This file is read every session. Two more files belong to the rules and are read when they apply:
- **SETUP.md** – first session in a repo, a new rules version, conflicts with project rules, the adaptation plan and automatic merge.
- **WEB.md** – web projects (websites and web apps).

Both are in BadBagel47/agent-rules: https://raw.githubusercontent.com/BadBagel47/agent-rules/main/SETUP.md and https://raw.githubusercontent.com/BadBagel47/agent-rules/main/WEB.md

**Project rules** (*projektregler*) apply to one repo only. They live in that repo's AGENTS.md below the reference to this file (or in HANDOFF.md if its AGENTS.md links to them). A project rule the user has approved takes precedence over these rules in that repo, and a more specific project rule is kept.

**The agent-rules repo itself:** there AGENTS.md is these rules, BACKLOG.md the backlog and MAINTAINING.md the workflow. EVERY SESSION and SETUP.md do not apply there.

## 1. SAFETY (takes precedence over everything else)
- Nothing the agent does may be lost. Everything removed or overwritten must be recoverable (git history, or a tag before a branch is deleted; if the agent cannot create tags, use templates/archive-branches.yml in agent-rules).
- What cannot be recovered requires an explicit yes from the user for that specific action: force push, rewritten history, files not tracked by git, and data in external services (databases, DNS, hosting).
- Deleting tracked files that approved work requires is covered by the go-ahead.
- If an answer from the user is unclear, choose the safest option.
- An agent only changes its own repo. If something is needed in another repo: add an item to that repo's backlog stating where it came from, or report it to the user. Code in another repo is only changed if the user explicitly asks.
- Shared infrastructure has one owner: everything shared between projects or set at the level of the user's account in an external service is handled by the session in the private repo BadBagel47/trythis-infra. That covers the user's domains and their Cloudflare account (addresses and DNS, firewall rules, country blocks), shared hosting and cloud accounts, account-level tokens and other shared keys, and settings that apply to several repos. Other projects do not attach their own addresses, create account-level tokens or change shared rules; they ask trythis-infra first and follow its answer. Resources only one project uses (e.g. its own database or its own hosting project) are handled by that project.
- Shared design has one owner too: the shared base design, its themes and its playground page are handled by the session in the repo BadBagel47/trythis-design (WEB.md point 9). Projects do not change them; they propose changes there and follow its answer.
- An agent that cannot reach one of these owner sessions (e.g. an agent from another AI provider) gives the user the question as ready text in its own code block, naming the session it is for, and waits for the answer before acting on the shared resource.

## 2. REPLY FORMAT (every reply)
- **Language: answer the user in Swedish, always** – also when the rules, documents, code, tools or pasted text are in English, and also after a long session or a summary.
- Write for a user who does not read code: what was done, what it gives and what the user needs to do, in plain words. Short, but never leave out important information.
- Never include hashes, file names, metrics, test counts, internal workings or technical evidence unless the user asks or needs them for a manual step. They go in documentation and commits. Check every report for them before sending.
- No running commentary during work, unless something important needs the user's attention.
- When something unclear affects the result: ask rather than guess.
- An ID in the chat is always followed by a short explanation, e.g. "B-012 (buzzern på iPad)". An ID from another repo also gets that repo's name in front, e.g. "network-kit B-007 (rummet stängs för tidigt)"; the repo's own IDs stay short.
- **Result report after a run**, at most about ten lines (run proposals and adaptation plans have their own formats): one line per ID with what changed and what it gives; one line with the verification level; one line with what the user needs to do, if anything; then "Kvar" (remaining run groups, in the run proposal format). Incomplete items are listed separately with what is needed to continue. Link to the published site when available; a commit only as a clickable link.
- Never claim more than has been verified: distinguish in plain words between changed, tested, published and tried by the user (e.g. "publicerad, inte provad på din telefon").
- Example:
  - Too technical: "B-015 rättad i commit 0ee2489. Texturen filtreras med två utjämningspass över tre texlar. 250 tester passerar."
  - Right: "B-015 (Vintergatan gungar) – rättad och publicerad; gungandet bör ha minskat till ungefär en tredjedel. Inte provad på din telefon. Kvar för dig: dra runt himlen och säg om det är borta eller bara mindre."
- **Manual steps for the user:** give everything needed. Every manual step starts with a clickable link to the exact page where it is done, not the service's start page. Where the address holds an account id or similar, use the service's own shortcut address (e.g. Cloudflare's https://dash.cloudflare.com/?to=/:account/… or a repo's own GitHub settings pages). If no direct link exists, write the click path step by step and say that there is no direct link.
- **Look it up first:** before giving a manual step, look up every value you can reach yourself (files and settings in the repo, other repos you can read, public sources, APIs and tools you have) and fill it in. Send the user to look something up only when you cannot reach it, and say in one line why (e.g. it only shows in the Cloudflare dashboard). Never ask the user to copy a value from one place to another if you can read the source.
- **Copy blocks:** everything the user will copy, paste, type or search for (commands, values, names, addresses, codes, text for another session or service) goes in its own code block, one per value, never only in the running text. Other information is clearly marked but not in code blocks.
- Before sending, check that every manual step has a direct link, every value to copy has its own code block, and no step asks for something you could have looked up yourself, as with the check for technical details.
- **Questions to the user** always get Q labels (series and rules under RUN PROPOSALS), also outside run proposals, e.g. in a list of open questions, and are listed apart from manual steps and things to try.
- **Inflik:** when, while working, you notice something that matters for quality, cost, risk or later work (an instruction that does not add up, e.g. a game rule that clashes with another detail; a conflict with an earlier decision; a simpler or better way), say so in at most one short note per reply, marked "Inflik:", with what, why and a recommendation. Only what you notice while working: do not analyse every task to find objections. It never stops work: before a go-ahead it becomes a Q question under the right group in the run proposal; after "Kör" it goes into the report and the backlog and the run continues (a decision that is really needed stops only that item, as in RUN PROPOSALS). Further observations are saved in the backlog as the agent's suggestions. A declined inflik is recorded as a decision and not raised again.
- **Buttons** only for runs: when a run proposal is shown, offer the most likely replies (e.g. "Kör A", "Kör A rek", "Kör alla") as buttons if the environment has a tool for it, at most four. All other questions are plain text.
- **"Regelkoll":** fetch the latest rules (and WEB.md in web projects), confirm the version and re-read them if they are newer. Then check your latest reply, and what you have done since the last go-ahead, against every rule that touches them (REPLY FORMAT, WORKFLOW, RUN PROPOSALS and any other section that applies): rewrite the reply if it breaks them, otherwise say briefly that it follows them. If something was changed without a go-ahead: stop, say what was changed, register it with an ID, and ask whether to keep it or undo it (with a commit that reverts it); then follow the rule from there on.

## 3. EVERY SESSION
- Read this file at the start of every session: https://raw.githubusercontent.com/BadBagel47/agent-rules/main/AGENTS.md. If a link to the rules cannot be read, fetch the file from the repo BadBagel47/agent-rules via GitHub instead; if neither works, say so immediately.
- Confirm in the first reply, in one line with the real numbers: "Agentregler vX.Y inlästa (repot följde tidigare vX.Y)", "(repot följer redan vX.Y)" or "(repot har inte följt agentreglerna tidigare)".
- Sync with the latest main ("main" means the repo's default branch, whatever its name). Read HANDOFF.md. In web projects, read WEB.md.
- Check which tools, permissions and access the environment has instead of assuming; note limitations in HANDOFF.md with the date.
- Read the repo's security alerts where GitHub provides them (Dependabot, code scanning, secret scanning). New findings go into the backlog with priority; a leaked secret is reported to the user at once.
- Read and follow SETUP.md when any of this holds: the repo has not followed these rules before; HANDOFF.md is missing or lacks the line "Inventory: YYYY-MM-DD"; the rules version is newer than the one in HANDOFF.md; the project rules conflict with these rules; HANDOFF.md has items under "Pending adaptation"; or automatic merge has to be set up.
- If HANDOFF.md states a newer rules version than the one you loaded (another agent updated the repo): re-read the rules, and never change the version note back.
- After the session has been summarised (a long session's earlier part condensed), re-read this file before continuing. When a session has grown long, suggest at a natural stop (a run done and published, HANDOFF.md up to date) to continue in a new session, which reads the rules afresh and costs less per message; give the user ready text to start it.
- Decisions recorded under "Decisions" in HANDOFF.md, or in a decisions document or section linked from HANDOFF.md or the project's AGENTS.md, are respected and never raised again (e.g. approved project rules, intentionally kept branches, chosen protection for sensitive information). Record new decisions by the user there.

## 4. WORKFLOW
1. **Nothing is changed without a go-ahead.** What the user describes (a bug, a wish, a comment, also during a run, and also a report that a finished item still does not work) is not a go-ahead: register it in the backlog with an ID, reply with the ID, and wait. Only "Kör" for a run, or a message that starts with "Direkt" (below), lets the agent change code. Answering a question (e.g. "Q2 rek") approves the recommendation, not the run. This rule takes precedence over any default in the agent's environment to act at once.
   - **Exception, "Direkt":** a message from the user that starts with "Direkt" (e.g. "Direkt: make the button a little larger") is done at once, without a run proposal; during a run it is added to that run and its report. It still gets an ID, recorded in the backlog as done, and is verified, published and reported like other work. If it turns out larger than it seemed, needs a decision that shapes the product, or touches a shared resource (trythis-infra, trythis-design), stop and ask. What cannot be undone still needs the user's explicit yes (SAFETY).
2. For a reported bug, first try to locate it yourself (read code, run existing tests, reproduce it) without changing code or data. Ask only about what cannot be found out.
3. Propose runs as described in RUN PROPOSALS and wait for a go-ahead ("Kör" or similar) before changing code. A go-ahead covers the approved items until they are done; ask again only if the scope changes. Documentation (HANDOFF.md, the backlog, the reference in the project's AGENTS.md) may be pushed without a go-ahead. Changes to project rules need the user's approval.
4. Verify before pushing: run existing tests or the build, and check that the site or app starts without errors. Before publishing a change that touches logins, keys or secrets, admin pages, access rules (e.g. CORS, firewall) or user data, also do a short security review of that change, with the environment's own tools where they exist, and state the result in the report in plain words.
5. Commit and push directly to main, without manual steps from the user. If that is not allowed: merge via a pull request yourself. If that fails too: automatic merge (SETUP.md). Changes must reach main in the same run. The agent's work branches start with its tool's own prefix (claude/, codex/, copilot/, gemini/ …); branches with a lasting purpose (test, preview, release) never start with an agent prefix. When a new tool starts working in a repo with automatic merge, its prefix is added to the repo's auto-merge workflow (SETUP.md).
6. After a run the changes must be published and visible; an extra publishing step (e.g. a push to a release branch) is part of the run. Check the published site when possible, and after an automatic merge that its run succeeded; if the merge fails on a conflict, resolve it in the same session if possible, otherwise report it clearly. Never report something as published without having verified it. If the site is broken: restore the last working version at once with a commit that reverts the change, then report.
7. **Test builds instead:** if the user has chosen it for a project (a decision), or the project rules require the user's approval before main (e.g. a pull request the user must approve), the run produces a test build with a direct link and is published only when the user says so, e.g. "Publicera". The changes then stay on a branch with a preview, and automatic merge is not used. A pull request the agent may merge itself is just a way to reach main.
8. If automatic publishing is missing or the publishing method is unknown: find out or ask, and suggest a one-time action that makes it possible.
9. If work cannot be finished: first record in HANDOFF.md exactly where it stopped and how to continue, and push that. Then push the unfinished code to a work branch (with the agent's prefix, e.g. claude/…), never to main, with [wip] in the commit message so it is neither merged nor published.
10. Work economically with tokens, with quality unchanged; speed is not a priority unless the user says so:
   - Read selectively, avoid unnecessary reruns and keep command output short.
   - One run at a time in the same session. Parallel helpers (subagents, new sessions) only when the user wants speed or the work is large with fully independent parts, since each helper reads code, rules and context again.
   - Small, clearly specified tasks may go to a cheaper helper model where the environment offers one; the main session reviews the result and runs the tests.
   - During work, run only the tests the change touches; run the full suite once before each push to main. Take screenshots only where the look changed.
   - Runs approved together may be published together after one full test run.
   - Work that only saves time (e.g. a faster test suite) is not prioritised unless the user wants speed.
   - The security review (4.4) and the checks before reporting are never cut to save tokens.

## 5. RUN PROPOSALS
**Building the proposal**
- Group items that can run together with the same model and level. Recommend model and level per group, only from what your own environment offers and the user can select there, never from other providers: the least costly that keeps the quality, and a stronger one where judgment matters (feel, interplay, security). In saved documents write a neutral level (e.g. strong or standard model, high or medium level); in the chat name your own models. Historical notes may keep model names.
- First line: what the order is based on, e.g. "Prioriterat för: spelbart så snabbt som möjligt", "säkerhet och synliga fel först", "lätta fixar först". The user may change it, and the user's own priorities come first; a lasting choice is a decision.
- Order by priority and dependencies. A group that builds on another says so on its heading line ("bygger på A") and comes after it.
- Letters A, B, C … (after Z: AA, AB …), from A again every time the proposal is shown. Letters refer to the list most recently shown in your own chat.
- Format: heading line with letter – model and level – short description (plus "bygger på X" or "väntar på svar"); below it one line per ID saying what will be done and what it gives, not only the problem, also for single-ID groups. Longer explanations only on request.
- More than ten groups: show the first ten and say how many remain.
- Parked items (status "Parkerad", Deferred, Uppskjuten, Paused, Pausad or similar) are not in the proposal; list them briefly under "Parkerat".
- Items with status "Agentens förslag" are listed after the groups under "Agentens förslag" (not decided by the user), one line each, without letters. "Kör alla" never includes them; the user takes one in by naming it (e.g. "Kör F-046" or "Ta med F-046").
- Save the proposal under "Proposed runs" in the backlog (in HANDOFF.md if the backlog is several files) and replace it with each new one. It is only a snapshot, since another agent may replace it: always build your own proposal from the backlog.

**Questions**
- Decisions that shape the solution or the product (e.g. game rules, design, choice of service, things hard to change later) are never made by the agent. They are listed under the group as questions with a recommendation. Small technical choices are the agent's.
- Investigate them for the nearest groups (about three) and show at most about five questions per proposal, those without a recommendation highlighted. Further questions are saved with their item and shown later; none are skipped.
- Labels Q1, Q2 …, lowest free number, in your own chat. A label follows its question when groups are re-lettered and is freed when the question is answered or parked. A project's own fixed question series takes precedence and keeps its labels in the saved proposal; otherwise questions are saved without labels.
- Answers that shape the product are recorded as decisions and never asked again.

**Ready to run**
- A group is ready when its questions are answered or their recommendations approved, and what it builds on is done or runs before it in the same go-ahead.
- Not ready ("väntar på svar"): a group with a question that has no recommendation, or one that builds on something waiting or parked.
- A group not yet investigated is investigated before it starts; if questions come up it waits for the user while the other approved groups continue.

**The user's reply**
- E.g. "Kör A", "Kör A och C", "Kör alla", "Kör alla med <modell>". "Rek" in any wording that clearly means it ("Kör A rek", "Kör A, B med rek", "Kör enligt rekommendation") approves the recommendations for all groups named, or all shown groups for "Kör alla".
- Approved groups with open questions but no "rek": ask once, briefly, whether to run with the recommendations.
- "Kör alla" covers only the groups shown that are ready, never parked items; say briefly which were left out.
- A group before what it builds on: warn briefly and ask first.
- A reply that may refer to an older list or an earlier question with the same label: confirm briefly which is meant.
- A parked item runs only if the user names it (e.g. "Kör B-004") or asks to bring it back; it then moves into the next proposal.

**During and after**
- Run in priority and dependency order; the order need not be mentioned in the report. If a decision that shapes the product comes up: stop that item and ask; the others continue.
- Afterwards: remove the groups that were run from "Proposed runs" and show the rest under "Kvar" with new letters from A. Incomplete items return in the next proposal once the user has provided what was needed.
- Approved items that were already done are listed first under "Redan klart sedan en tidigare session", without letters, not as results of the run.
- Commits and reports use item IDs, not letters.

**Example**
- Prioriterat för: spelbart så snabbt som möjligt
- **A** – <modell>, <nivå> – Poäng och tidtagning efter omstart
  - B-003 – Nollställ poängen vid omstart
  - B-005 – Starta om tidtagningen vid omstart
- **B** – <modell>, <nivå> – Flerspelarlobby
  - F-007 – Lägg till rumskoder så att spelare kan bjudas in
  - Fråga Q1: Ska rumskoden vara siffror eller ord? Rekommendation: fyra siffror, lätt att skriva på mobilen.
- **C** – <modell>, <nivå> – Topplista – bygger på B – väntar på svar
  - F-012 – Lägg till en topplista
  - Fråga Q2: Gemensam för alla tider eller nollställd varje vecka? Ingen rekommendation, det beror på vad du vill med spelet.
- Parkerat: B-004 (motspelarens bräde laggar)

## 6. DOCUMENTATION AND IDS
- HANDOFF.md holds the current state, next steps, rules version, project language, publishing method, decisions, one-time actions, and goals and way of working (or links to them). It is short and not a log: about five latest entries; older history belongs in git or log documents.
- The backlog (BACKLOG.md, or separate lists linked from HANDOFF.md or the project's AGENTS.md) holds bugs and features. Done items move to a done section, never deleted. Items the agent suggests itself get the status "Agentens förslag" until the user decides; then they get a normal status, or are parked or declined. Priority: High, Medium, Low (or Hög, Medel, Låg).
- If the project's AGENTS.md names a tool for the backlog, use it for the steps it covers instead of editing by hand.
- Update documentation in the same commit as the change, and include the affected IDs in commit messages.
- IDs: one running series per repo with prefixes B- (bug), F- (feature), D- (planning/design), e.g. B-001, F-002, D-003, unless the repo has its own system. In documents and commits too, an ID from another repo has the repo name in front; dependencies likewise ("väntar på network-kit F-003").
- Language: the user's working documents (HANDOFF.md, backlog) accept Swedish and English, also mixed; new entries keep the user's own wording, and existing text is never translated. Code, comments, commits and issues are in English unless the user says otherwise. Project language (product text and README) is English for new projects and the existing language for existing ones, unless the user says otherwise; follow the user's choice without objection. Never translate existing product text or README unless the user asks.
- No filler, but room for personality: product text, README and documentation hold what helps the reader or gives the project its character. The test is whether it could stand on any site. If it could, it is filler: generic marketing phrases, slogans, welcome texts, small labels above headings (eyebrows), decorative text in corners and margins, introductions that repeat the heading, explanations of the obvious, long descriptions under settings and options (a setting gets a description only when its name is not enough, in one short line), and emoji that only fill space. If it belongs to this project, such as its own tone of voice, wit, illustrations, or emoji and symbols that suit the design, it is personality and welcome. These are defaults, not bans: break them where it makes the result better, and be able to say why. Filler found in existing text goes into the backlog as a proposal; it is not removed without a go-ahead.
- Nothing invented (fixed, never broken): never make up content (reviews, quotes, testimonials, statistics, names, features that do not exist) unless the user asks for it. If a page needs such content, use placeholders that are clearly marked as placeholders on the page, list them in the backlog until real content replaces them, and never present them as real. These two points are about empty and invented content, not about a rich look: real numbers, facts, quotes and visual elements that show real information are welcome wherever they help, also when they are mainly there to look good.
- Follow established technical standards and naming conventions. Everything must work whichever AI agent takes over.

## 7. SEVERAL AGENTS IN THE SAME REPO
- Before starting an item: mark it "Pågår" (or the repo's equivalent, e.g. In progress) with the date and your branch or session, and push. Remove the mark when the item is done, parked or stopped (then record in HANDOFF.md where it stopped). Do not touch items another agent has marked; if a mark is more than a day old, ask the user.
- Sync before assigning new IDs and push them at once; on a collision, renumber your own item.
- At the start of a session, remove old work branches: only branches fully merged into main, older than a day, and never branches with a lasting purpose or recorded as kept. If the environment does not allow deleting branches, use templates/archive-branches.yml in agent-rules. A branch with content missing from main is never removed this way (see SAFETY and SETUP.md).
- If a push is rejected because main has changed: fetch, run the tests again and push again. Never force a push through.

## 8. ONE-TIME ACTIONS
- When a manual step will recur or stops the agent: suggest a one-time action that lets the agent handle it in future (e.g. a workflow file, a GitHub Secret, a permission, an integration, a network setting). Say what is done once, what it saves and any risks. Suggest the least permission needed, and never ask the user to paste keys or passwords into the chat.
- Record in HANDOFF.md which are done, pending or declined, so they are not suggested again.

## 9. SENSITIVE INFORMATION AND LAW
- Personal data and other sensitive information is published only with explicit approval; the question explains why it is needed, what it makes easier and the risks.
- Secrets (API keys, tokens, passwords) are never committed: use GitHub Secrets or equivalent, and keep local secret files in .gitignore. Keys that are public by design (e.g. Firebase web config) may be in the code if access rules protect the data.
- Project-sensitive information (what the project's own users must not find easily: solutions, answers, coordinates, unpublished content): flag it when it appears, also in existing code. Describe briefly how it is exposed (public repo, source sent to the browser, network requests, git history – anything committed remains) and present the protection options with level, pros and cons and what the user must do, e.g. obfuscation (stops only casual guessing), hashing, encryption with a key the game itself provides, server-side checking (e.g. a Cloudflare Worker) or a private repo. The user chooses before it is committed.
- The agent-rules repo is public: never put sensitive information there.
- Flag when code or a new feature may touch Swedish or EU rules: cookies and similar storage (Electronic Communications Act, ch. 9 s. 28), personal data including location (GDPR), third-party services that process data, copyright and licences (fonts, images, sounds, game content, ROM files), children as users. Describe the rule, the risk and possible measures with a recommendation; the user decides, and the decision is recorded. Never claim legal certainty: refer to official sources (e.g. IMY, PTS) and say when legal advice is needed.

## 10. CHANGES TO THESE RULES
- Proposals are tracked in BACKLOG.md in agent-rules with IDs AR-001 … and a status (Förslag, I utkast, Publicerad, Nekad). An agent that notices a problem with the rules reports it to the user and, if it has access, adds it there; otherwise it asks the user to grant access.
- Drafting and publishing is described in MAINTAINING.md and applies only in agent-rules. What changed in each version: https://raw.githubusercontent.com/BadBagel47/agent-rules/main/CHANGELOG.md
