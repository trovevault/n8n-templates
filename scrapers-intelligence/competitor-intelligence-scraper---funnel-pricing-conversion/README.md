# Analyze competitor websites, pricing, and funnels with n8n

A starter workflow that runs **Competitor Intelligence Scraper – Funnel, Pricing & Conversion** (`trovevault/competitor-intelligence-scraper---funnel-pricing-conversion`) from n8n and returns its results. Connect your own destination to it.

- **Vertical:** Specialized Scrapers & Market Intelligence
- **Target Personas:** Market Researchers, E-Commerce Analysts, Growth Teams
- **Actor Store Page:** https://apify.com/trovevault/competitor-intelligence-scraper---funnel-pricing-conversion?utm_source=n8n-template&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=competitor-intelligence-scraper---funnel-pricing-conversion

## How to import
1. Open n8n → **Workflows** → **Import from File** and select the workflow file.
2. In **Run Competitor Intelligence Scraper – Funnel, Pricing & Conversion**, add a Bearer Auth credential with your Apify API token.
3. Adjust the JSON body in the same node. It starts with a working example. Apify bills each run, so keep limits low at first.
4. Run the workflow, check the output, then connect the next node, such as Slack or Google Sheets.

## Sample Input
```json
{
  "competitorUrls": [
    "https://notion.so",
    "https://airtable.com"
  ]
}
```

**Video:** [Match Every Web Page to Its Goal](https://www.youtube.com/shorts/a6abxq-OwwI)
