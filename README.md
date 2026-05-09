# 8n8 Engineering Pulse

An [n8n](https://n8n.io) workflow that produces a daily morning digest of open pull request health for an engineering org and emails it as a formatted briefing.

## What it does

On a weekday cron schedule (08:00, Mon–Fri), the workflow:

1. Queries the GitHub GraphQL API for open PRs in a target org (defaults to `n8n-io`).
2. Enriches each PR with `daysOpen`, `daysSinceUpdate`, size, review state, and CI rollup.
3. Flags PRs that are `STALE`, `AGING`, `APPROVED_UNMERGED`, `CI_FAILING`, or `LARGE`.
4. Identifies authors carrying 3+ open PRs (heavy load).
5. Sends the enriched snapshot to an Anthropic LLM that drafts a terse, signal-only briefing.
6. Renders the briefing as styled HTML and emails it via SMTP.

The output targets a Director of Engineering — focused on what to act on today, not a full PR recap.

## Workflow layout

```
Schedule Trigger → HTTP Request (GitHub GraphQL) → Enrich and flag
                                                           ↓
                          Send an Email ← Format data ← Basic LLM Chain ← Anthropic Chat Model
```

## Setup

1. Import `engineering_daily_digest.json` into your n8n instance.
2. Replace placeholder credential references in the imported workflow with your own:
   - **GitHub** — personal access token with `repo` and `read:org` scopes.
   - **Anthropic** — API key for the LLM node.
   - **SMTP** — sending account for the email node.
3. Set the `fromEmail` and `toEmail` on the *Send an Email* node.
4. (Optional) Adjust the GraphQL `q` variable in the *HTTP Request* node to target a different org or filter set.
5. Activate the workflow.

## Customization

- **Schedule** — edit the cron expression on the *Schedule Trigger* node.
- **Flag thresholds** — `STALE` (>5 days no update), `AGING` (>14 days open), `LARGE` (>800 LOC) live in the *Enrich and flag* code node.
- **Briefing style** — the system message and prompt template are on the *Basic LLM Chain* node.

## Requirements

- An n8n instance (cloud or self-hosted).
- GitHub, Anthropic, and SMTP credentials configured in n8n.
