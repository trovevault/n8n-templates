# n8n Workflow Template: Sanctions, PEP & Adverse-Registry KYB Screener

Automate **Sanctions, PEP & Adverse-Registry KYB Screener** (`trovevault/sanctions-pep-kyb-screener`) directly inside n8n with zero scraping setup.

- **Vertical:** Sales Ops & Revenue Intelligence
- **Target Personas:** RevOps Engineers, SDR/BDR Leads, Growth Marketers
- **Actor Store Page:** https://apify.com/trovevault/sanctions-pep-kyb-screener?utm_source=n8n-template&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=sanctions-pep-kyb-screener

## How to import
1. Open n8n → **Workflows** → **Import from File** and select `n8n-template.json`.
2. Set the environment variable `APIFY_TOKEN` in n8n (or replace `{{ $env.APIFY_TOKEN }}` in the HTTP Request node header).
3. Adjust the JSON body in **Run Sanctions, PEP & Adverse-Registry KYB Screener** to match your data.
4. Click **Execute Workflow** to test and connect downstream nodes (Slack, Google Sheets, HubSpot, Webhook).

## Sample Input
```json
{}
```
