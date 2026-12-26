# n8n Workflow Template: Hotel & Stay Price Comparison

Automate **Hotel & Stay Price Comparison** (`trovevault/hotel-stay-price-comparison`) directly inside n8n with zero scraping setup.

- **Vertical:** E-Commerce Ops, Catalog & Margin
- **Target Personas:** E-Commerce Managers, Merchandising Ops, Pricing Analysts
- **Actor Store Page:** https://apify.com/trovevault/hotel-stay-price-comparison?utm_source=n8n-template&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=hotel-stay-price-comparison

## How to import
1. Open n8n → **Workflows** → **Import from File** and select `n8n-template.json`.
2. Set the environment variable `APIFY_TOKEN` in n8n (or replace `{{ $env.APIFY_TOKEN }}` in the HTTP Request node header).
3. Adjust the JSON body in **Run Hotel & Stay Price Comparison** to match your data.
4. Click **Execute Workflow** to test and connect downstream nodes (Slack, Google Sheets, HubSpot, Webhook).

## Sample Input
```json
{}
```
