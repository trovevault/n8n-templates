# n8n Workflow Template: CRM Hygiene & Deduplication Engine

Automate **CRM Hygiene & Deduplication Engine** (`trovevault/crm-hygiene-deduplication-engine`) directly inside n8n with zero scraping setup.

- **Vertical:** Sales Ops & Revenue Intelligence
- **Target Personas:** RevOps Engineers, SDR/BDR Leads, Growth Marketers
- **Actor Store Page:** https://apify.com/trovevault/crm-hygiene-deduplication-engine?utm_source=n8n-template&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=crm-hygiene-deduplication-engine

## How to import
1. Open n8n → **Workflows** → **Import from File** and select `n8n-template.json`.
2. Set the environment variable `APIFY_TOKEN` in n8n (or replace `{{ $env.APIFY_TOKEN }}` in the HTTP Request node header).
3. Adjust the JSON body in **Run CRM Hygiene & Deduplication Engine** to match your data.
4. Click **Execute Workflow** to test and connect downstream nodes (Slack, Google Sheets, HubSpot, Webhook).

## Sample Input
```json
{}
```
