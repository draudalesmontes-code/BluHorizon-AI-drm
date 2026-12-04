# BluHorizon mock team

This is a practice workplace for BluHorizon. It has two Claude Code agents and a sprint backlog that runs from Dec 2026 to Feb 2027. Each ticket is a small design-pattern exercise in the real code.

| Role | Agent | What it does | What it never does |
|---|---|---|---|
| Engineering Manager (Marta) | `engineering-manager` | Standups, design agreement before coding, check-ins against the timebox, closing tickets, sprint reviews | Writes code or solutions |
| Lead Reviewer (Sam) | `lead-reviewer` | Reviews your branch against the agreed design and acceptance criteria, runs tests, approves or requests changes | Writes the fix |

You write all the code.

## Start here (first time)

```bash
cd ~/Code/Projects/BluHorizon-AI-drm
git checkout team/mock-workplace
mkdir -p .claude/agents && cp team/agents/*.md .claude/agents/   # one-time install of the two agents
claude --agent engineering-manager
```

Then type: `standup`, then `start BH-00`.

## The loop for every ticket

1. **Design.** Run `claude --agent engineering-manager` and type `start BH-xx`. Propose your design in 10 lines or fewer. The EM saves the agreed version to `team/designs/BH-xx.md`.
2. **Build.** Run `git checkout -b bh-xx-short-name` (from `main` once BH-01 is done) and code it yourself, committing each session.
3. **Check in.** Halfway through the timebox, tell the EM `check-in`. If you want to change the design, say `design change request: ...`.
4. **Review.** Run `claude --agent lead-reviewer` and type `review BH-xx`. Fix the blocking items yourself, then ask for `review BH-xx` again until you get APPROVE. The record goes to `team/reviews/BH-xx.md`.
5. **Merge and close.** Merge it (or push and open a PR on GitHub if you want the real flow). Then tell the EM `close BH-xx`.

Other things you can say to the EM: `standup` (daily, 5 min), `I'm blocked`, `sprint review`, `area check` (scores the three improvement areas: Pace, Simplicity, Agreed solutions).

## Files

- `team/BACKLOG.md`: team rules, schedule, status board and all tickets
- `team/designs/`: agreed designs, one per ticket
- `team/reviews/`: review rounds, one file per ticket
- `team/LOG.md`: standups, check-ins and decisions
- `team/agents/`: the source of the two agent definitions. Copy them into `.claude/agents/` (see Start here), and commit that folder in BH-00. Edit them if a role feels off.

Tip: inside a normal `claude` session, you can also ask for a quick review with `@lead-reviewer review BH-03`. It runs as a subagent and reports back.
