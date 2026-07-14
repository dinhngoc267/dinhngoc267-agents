---
name: sync-agents
description: This skill should be used when the user says 'sync agents', 'update agents', or 'pull latest agents'. Pulls the agents repo and installs definitions globally.
---

## Steps

1. Pull the latest agent definitions from GitHub:
   ```bash
   cd ~/dinhngoc267-agents
   git pull origin main
   ```

2. Install all agent definitions globally:
   ```bash
   cp -r ~/dinhngoc267-agents/.claude/agents/* ~/.claude/agents/
   ```

3. Confirm the install:
   ```bash
   ls ~/.claude/agents/
   ```
   Expected: developer.md, devops.md, designer.md, email-marketer.md, product-manager.md, qa.md, web-publisher.md, writer.md
