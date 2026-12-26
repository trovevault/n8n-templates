# n8n Workflow Template: Artist Public Collection Finder

Automate **Artist Public Collection Finder** (`trovevault/artist-public-collection-finder`) directly inside n8n with zero scraping setup.

- **Vertical:** E-Commerce Ops, Catalog & Margin
- **Target Personas:** E-Commerce Managers, Merchandising Ops, Pricing Analysts
- **Actor Store Page:** https://apify.com/trovevault/artist-public-collection-finder?utm_source=n8n-template&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=artist-public-collection-finder

## How to import
1. Open n8n → **Workflows** → **Import from File** and select `n8n-template.json`.
2. Set the environment variable `APIFY_TOKEN` in n8n (or replace `{{ $env.APIFY_TOKEN }}` in the HTTP Request node header).
3. Adjust the JSON body in **Run Artist Public Collection Finder** to match your data.
4. Click **Execute Workflow** to test and connect downstream nodes (Slack, Google Sheets, HubSpot, Webhook).

## Sample Input
```json
{}
```
