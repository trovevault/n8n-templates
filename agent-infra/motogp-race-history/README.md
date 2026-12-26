# n8n Workflow Template: MotoGP Race History: Rider Results incl. Sprints

Automate **MotoGP Race History: Rider Results incl. Sprints** (`trovevault/motogp-race-history`) directly inside n8n with zero scraping setup.

- **Vertical:** Agent-to-Agent & MCP Infrastructure
- **Target Personas:** AI Engineers, Agent Builders, MCP Tooling Developers
- **Actor Store Page:** https://apify.com/trovevault/motogp-race-history?utm_source=n8n-template&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=motogp-race-history

## How to import
1. Open n8n → **Workflows** → **Import from File** and select `n8n-template.json`.
2. Set the environment variable `APIFY_TOKEN` in n8n (or replace `{{ $env.APIFY_TOKEN }}` in the HTTP Request node header).
3. Adjust the JSON body in **Run MotoGP Race History: Rider Results incl. Sprints** to match your data.
4. Click **Execute Workflow** to test and connect downstream nodes (Slack, Google Sheets, HubSpot, Webhook).

## Sample Input
```json
{}
```
