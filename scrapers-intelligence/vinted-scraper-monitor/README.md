# Scrape Vinted listings and find new items with n8n

A starter workflow that runs **Vinted Scraper & New Listing Monitor** (`trovevault/vinted-scraper-monitor`) from n8n and returns its results. Connect your own destination to it.

- **Vertical:** Specialized Scrapers & Market Intelligence
- **Target Personas:** Market Researchers, E-Commerce Analysts, Growth Teams
- **Actor Store Page:** https://apify.com/trovevault/vinted-scraper-monitor?utm_source=n8n-template&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=vinted-scraper-monitor

## How to import
1. Open n8n → **Workflows** → **Import from File** and select the workflow file.
2. In **Run Vinted Scraper & New Listing Monitor**, add a Bearer Auth credential with your Apify API token.
3. Adjust the JSON body in the same node. It starts with a working example. Apify bills each run, so keep limits low at first.
4. Run the workflow, check the output, then connect the next node, such as Slack or Google Sheets.

## Sample Input
```json
{
  "mode": "scrape_current",
  "searchTerms": [
    "barbour jacket"
  ],
  "countries": [
    "fr"
  ],
  "maxResultsPerSearch": 20,
  "firstRunMode": "return_current"
}
```

**Video:** [How to Price Used Sneakers on Vinted](https://www.youtube.com/shorts/5LX6_1mGAT0)
