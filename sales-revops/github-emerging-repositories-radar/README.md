# n8n Workflow Template: GitHub Emerging Repositories Radar

Automate **GitHub Emerging Repositories Radar** (`trovevault/github-emerging-repositories-radar`) directly inside n8n with zero scraping setup.

- **Vertical:** Sales Ops & Revenue Intelligence
- **Target Personas:** RevOps Engineers, SDR/BDR Leads, Growth Marketers
- **Actor Store Page:** https://apify.com/trovevault/github-emerging-repositories-radar?utm_source=n8n-template&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=github-emerging-repositories-radar

## How to import
1. Open n8n → **Workflows** → **Import from File** and select `n8n-template.json`.
2. Set the environment variable `APIFY_TOKEN` in n8n (or replace `{{ $env.APIFY_TOKEN }}` in the HTTP Request node header).
3. Adjust the JSON body in **Run GitHub Emerging Repositories Radar** to match your data.
4. Click **Execute Workflow** to test and connect downstream nodes (Slack, Google Sheets, HubSpot, Webhook).

## Sample Input
```json
{}
```
