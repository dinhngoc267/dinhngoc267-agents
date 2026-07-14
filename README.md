# dinhngoc267-agents — Jasper AI Agent Team

Single source of truth for the 8 AI agent definitions used by Jasper AI (operator: Jasper Le, `dinhngoc267`). **This is the only agents repo for this operator — never create a second one.** All machines sync from here.

## The 8 agents

### Build Team
| Agent | Role |
|-------|------|
| **product-manager** | Owns the roadmap and daily plan — epics as hypotheses, approval triage, project-status.html |
| **developer** | Ships production code — spec first, TDD, engineering docs, QA loop, PR to main |
| **qa** | Tests every change — test pyramid, AC coverage, QA-REPORT.md, tight loop with the Developer |
| **devops** | GitHub CI/CD and Vercel operations only — monitoring, logs, env vars; never deploys directly |

### GTM Team
| Agent | Role |
|-------|------|
| **writer** | One blog post per run in the owner's voice, Neil Patel self-critique before saving |
| **designer** | One brand-consistent hero image per run via Gemini, optimised WebP under 200 KB |
| **web-publisher** | Turns approved content into a live page + blog index update; commits locally, operator pushes |
| **email-marketer** | Lead nurture via Resend — draft-only until a real domain is verified; opt-in only |

## Install

```bash
git clone https://github.com/dinhngoc267/dinhngoc267-agents.git ~/dinhngoc267-agents
cp -r ~/dinhngoc267-agents/.claude/agents/* ~/.claude/agents/
```

## Keep agents in sync

Install the `sync-agents` skill once:

```bash
cp -r ~/dinhngoc267-agents/skills/sync-agents ~/.claude/skills/sync-agents
```

Then, whenever definitions change (or daily), say **"sync agents"** in Claude Code. The skill runs `git pull origin main` in `~/dinhngoc267-agents`, copies `.claude/agents/*` to `~/.claude/agents/`, and confirms with `ls`.

## Repo layout

```
.claude/agents/          ← the 8 agent definitions (what Claude Code reads)
agents/<name>/context/   ← default personas + agent-specific context (e.g. email-index.md)
skills/sync-agents/      ← the sync skill
```

Edit definitions here, commit, push — then every machine picks them up on its next sync.
