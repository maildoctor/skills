# MailDoctor skill for coding agents

An [Agent Skill](https://docs.claude.com/en/docs/claude-code/skills) that lets Claude Code, Codex and other coding agents check and fix a domain's email deliverability: SPF (including the 10-lookup limit), DKIM, DMARC, MX, MTA-STS and blocklists.

It calls the free [MailDoctor](https://maildoctor.dev) API with curl. No sign-up and no API key.

## Install

Claude Code (personal skills):

```sh
git clone https://github.com/maildoctor/skills /tmp/maildoctor-skills
mkdir -p ~/.claude/skills && cp -r /tmp/maildoctor-skills/maildoctor ~/.claude/skills/
```

For one project, copy `maildoctor/` into `.claude/skills/` in that repo instead.

Codex and other agents that read `SKILL.md` files: copy `maildoctor/` into their skills folder (for Codex, `~/.codex/skills/`).

## Use

Ask your agent things like:

- "Why do my emails from example.com go to spam?"
- "Gmail bounces our mail with 550 5.7.26. Fix it."
- "Is it safe to move example.com's DMARC to p=reject?"
- "Our SPF record gives permerror / too many DNS lookups. Which includes can we cut?"

The agent checks the domain, gives you the exact DNS records to change, and checks again after you change them.

## Without the skill

- Terminal: `curl maildoctor.dev/example.com`
- Remote MCP server: `https://maildoctor.dev/mcp`
- OpenAPI: https://maildoctor.dev/openapi.json

## License

MIT
