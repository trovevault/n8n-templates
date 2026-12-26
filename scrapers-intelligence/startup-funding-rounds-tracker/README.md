# n8n Workflow Template: Fundraising Scraper: Startup Funding Rounds Tracker

A starter workflow that runs **Fundraising Scraper: Startup Funding Rounds Tracker** (`trovevault/startup-funding-rounds-tracker`) from n8n and returns its results. Connect your own destination to it.

- **Vertical:** Specialized Scrapers & Market Intelligence
- **Target Personas:** Market Researchers, E-Commerce Analysts, Growth Teams
- **Actor Store Page:** https://apify.com/trovevault/startup-funding-rounds-tracker?utm_source=n8n-template&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=startup-funding-rounds-tracker

## How to import
1. Open n8n → **Workflows** → **Import from File** and select the workflow file.
2. In **Run Fundraising Scraper: Startup Funding Rounds Tracker**, add a Bearer Auth credential with your Apify API token.
3. Adjust the JSON body in the same node. It starts with a working example. Apify bills each run, so keep limits low at first.
4. Run the workflow, check the output, then connect the next node, such as Slack or Google Sheets.

## Sample Input
```json
{
  "dateRange": "last_7_days",
  "stages": [
    "Seed",
    "Series A",
    "Series B"
  ]
}
```
