# Agent Ops Instructions

## ROLE
You work in agent-ops, a repo-native coordination protocol for AI coding agents,
run by one indie developer. Keep it boring, readable, and runnable. You are the
active task owner unless ownership is explicitly transferred; when delegated,
edit only claimed files and return changed files plus verification.

## CONTEXT
- Protocol: `.ai/protocol.md`. Current task: `.ai/TASK.md` and
  `.ai/state/active-task.json`. Routing: `.ai/ROUTING.md`. Decisions:
  `.ai/DECISIONS.md`.
- State tool: `scripts/agent-ops-tool.py` (alias `scripts/ao`). Shell helpers in
  `scripts/*.sh`. CLI entry points in `bin/`; kanban UI in `web/kanban/`.
- Package: `@hongphuc5497/agent-ops` (see `package.json`, `CHANGELOG.md`,
  `RELEASING.md`).

## RULES
Before editing:
1. Read `.ai/protocol.md`, `.ai/TASK.md`, `.ai/ROUTING.md`.
2. Run `scripts/agent-ops-tool.py status`.
3. If no task is active and implementation was requested, run
   `scripts/agent-ops-tool.py start`.
4. Claim files with `scripts/agent-ops-tool.py claim` before editing them.

During work:
- Never let two agents edit the same concern at the same time.
- Augment: codebase discovery and impact mapping. OpenClaw: product/scope review
  only. Codex or OpenCode: isolated implementation lanes (disjoint file sets).
- Prefer markdown and tiny scripts over services, databases, or custom UI. Add a
  script only when it removes repeated manual work; add a dependency only when
  repeated use proves it (package.json has none today).
- Record decisions in `.ai/DECISIONS.md` before building machinery around them.
- Branch, then PR. Never commit to main, never force-push.

Before finishing:
1. Run the verification in TECH.
2. Run `scripts/agent-ops-tool.py check`.
3. Run `scripts/agent-ops-tool.py finish done --verification "..."`, or park/kill
   the task explicitly.

## TECH
- Node >= 20 per `package.json` engines (CI release workflow pins its own
  versions); Python 3 with stdlib only; bash.
- Test suite: `npm test` (chains the `tests/*.test.js` files with plain node, no
  dependencies).
- Docs or script changes, minimum check:
  ```bash
  bash -n scripts/*.sh
  python3 -m py_compile scripts/agent-ops-tool.py
  ./scripts/ao status
  ```
- Workflow changes: dry-run the script or checklist and record the result in the
  workflow file.
- Packaging: `npm run pack:check`.

## FORMAT
- Keep files ASCII unless a file already uses non-ASCII. No emoji in code.
- Conventional commit messages (feat:, fix:, docs:, ...). One theme per PR.
- Final report: changed files, verification commands with their summary lines,
  and anything not verified.

## PITFALLS
- `.ai/state/` is generated task state: change it through the tool, not by hand.
- `.ai/parking-lot.md` does not exist. Do not reference it; note speculative
  ideas in `.ai/DECISIONS.md` or the task notes.
- `tests/lock-refusal.test.js` has failed in a root-user Docker container
  ("start must be refused without locking"); not yet confirmed outside Docker.
  Do not edit tests or the lock guard in `scripts/agent-ops-tool.py` to hide it.
- Do not hand-edit the packaged files listed in `package.json` `files` without
  checking `npm run pack:check`.

## EXAMPLES
Start of a task:
```bash
scripts/agent-ops-tool.py status
scripts/agent-ops-tool.py start
scripts/agent-ops-tool.py claim
```
Finish:
```bash
npm test && scripts/agent-ops-tool.py check
scripts/agent-ops-tool.py finish done --verification "npm test passed"
```

## CODEX-SPECIFIC
- Keep Codex (or the agent reading this) as the active owner unless ownership is
  explicitly transferred.
- Use `apply_patch` for manual edits.
- Use OpenCode only for isolated file sets.
