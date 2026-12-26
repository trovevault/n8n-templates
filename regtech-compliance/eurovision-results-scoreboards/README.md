# n8n Workflow Template: Eurovision Results & Scoreboards

Automate **Eurovision Results & Scoreboards** (`trovevault/eurovision-results-scoreboards`) directly inside n8n with zero scraping setup.

- **Vertical:** RegTech, Legal & EU Compliance
- **Target Personas:** Compliance Officers, DPOs, Legal Ops, SaaS Founders
- **Actor Store Page:** https://apify.com/trovevault/eurovision-results-scoreboards?utm_source=n8n-template&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=eurovision-results-scoreboards

## How to import
1. Open n8n → **Workflows** → **Import from File** and select `n8n-template.json`.
2. Set the environment variable `APIFY_TOKEN` in n8n (or replace `{{ $env.APIFY_TOKEN }}` in the HTTP Request node header).
3. Adjust the JSON body in **Run Eurovision Results & Scoreboards** to match your data.
4. Click **Execute Workflow** to test and connect downstream nodes (Slack, Google Sheets, HubSpot, Webhook).

## Sample Input
```json
{}
```
