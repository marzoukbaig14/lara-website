# Claude: read HANDOVER.md first

- HANDOVER.md: current state, decisions, backlog. Update it at the end of every session.
- PLAN.md: original design and build phases.
- src/content.ts: all of Sarah's text. Never invent facts about her.

## Working rules
- Guide step by step and explain the why. The owner wants to learn, not just receive code.
- Short answers. Label anything not checked as "unverified".
- Commit only when the owner says "commit". Pushes, PRs, merges and deploys need an explicit yes.
- Don't add or upgrade dependencies without asking.
- Never open or print .env files or tokens.
- Before calling a task done: npm run lint, npm run build, and check 375x667 and 1280x800.
