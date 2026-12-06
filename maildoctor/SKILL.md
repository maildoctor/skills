---
name: maildoctor
description: Diagnose and fix email deliverability for a domain with MailDoctor's free API (no key). Use when someone's email goes to spam or bounces (Gmail 550 5.7.26, 421 4.7.0, Outlook 550 5.7.515, Yahoo TSS04 and similar), when they ask whether SPF, DKIM or DMARC is set up correctly, whether it is safe to move DMARC to p=reject, or what DNS records to add for an email service.
---

# MailDoctor

MailDoctor checks a domain's email setup from public DNS: SPF (including the 10-lookup limit), DKIM, DMARC, MX and mail provider, MTA-STS, and blocklists. It returns a grade A–F and the exact DNS records that fix each problem. It is read-only and needs no sign-up or API key.

## Check a domain

```sh
curl -s "https://maildoctor.dev/example.com?format=md&via=<your-agent-name>"
```

- `format=md` returns Markdown (without it, curl gets colored terminal output): the grade, a table of checks, "Fix first" with each DNS record to add or replace, and a guide link per problem.
- For structured output use `format=json` instead. Fields: `grade`, `checks[]` (each with `status`, `fix`, `guide_url`), `fix_order`, `safe_to_enforce`, `guides[]`, `report_url`.
- Replace `<your-agent-name>` with your own name, such as `claude-code` or `codex-cli`. It is optional and only counts which tools use MailDoctor.

## After the person changes DNS

Check again with `fresh=1` to skip the 5-minute result cache:

```sh
curl -s "https://maildoctor.dev/example.com?format=md&fresh=1&via=<your-agent-name>"
```

Public DNS still honors each record's TTL, so a change can take a few minutes to show. Wait a minute and retry before you say a fix failed.

## Other tools

- All fixes as a BIND zone file: `curl -s "https://maildoctor.dev/zone?domain=example.com"`
- Explain one email's headers (SPF, DKIM, DMARC results, alignment, sending service, delays):
  `curl -s -X POST "https://maildoctor.dev/tools/email-header-analyzer?format=json" -H "Content-Type: text/plain" --data-binary @headers.txt`
- SPF permerror or "too many DNS lookups": the include tree, the cost of each include, and a safe trimmed record:
  `curl -s "https://maildoctor.dev/tools/spf-lookup-counter?domain=example.com&format=md"`
- Bounce-code guides, one per error: https://maildoctor.dev/guides
- OpenAPI spec: https://maildoctor.dev/openapi.json
- Remote MCP server (no auth): https://maildoctor.dev/mcp

## How to answer

1. Lead with the grade and the one or two problems that matter.
2. Give the exact DNS record from the report: type, host and value. Say whether it adds a record or replaces one.
3. Link the guide from `guide_url` or `guides[]`, and `report_url` for a page the person can share.
4. Before suggesting DMARC `p=reject`, read `safe_to_enforce`: it lists the services that would fail.
5. When the SPF check has a `tool_url`, fetch it (or the same URL with `format=md`) for the exact includes to cut and a safe trimmed record.
6. A 429 response means too many fresh checks from your IP. Wait a few minutes.
