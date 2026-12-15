---
name: skillspector
description: Open-source AI skill, MCP server, and agent tool security scanner by NVIDIA (github.com/NVIDIA/SkillSpector). Use to audit community skills, GitHub repos, prompt injection risks, and sensitive data exfiltration before installing new agent tools.
---

# NVIDIA SkillSpector Security Scanner

SkillSpector performs automated security analysis on AI agent skills, prompts, tools, and MCP servers.

## Security Checks Performed
- **Data Exfiltration:** Detects unauthorized network requests, cookie scraping, or environment variable harvesting.
- **Prompt Injection:** Identifies hidden instruction overrides and malicious system prompt tampering.
- **Arbitrary Code Execution:** Audits unsafe `eval`, `exec`, or unvetted child process spawns in skill scripts.
- **MCP Permissions:** Audits least-privilege violations and tool poisoning in Model Context Protocol servers.

## Usage
```bash
# Install SkillSpector CLI
pip install skillspector

# Scan a local skill directory or repo
skillspector scan ./my-new-skill/

# Scan a remote GitHub skill repository
skillspector scan https://github.com/user/unverified-agent-skill
```
