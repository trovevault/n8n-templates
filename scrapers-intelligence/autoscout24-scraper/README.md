# Scrape AutoScout24 car listings and prices with n8n

A starter workflow that runs **AutoScout24 Scraper** (`trovevault/autoscout24-scraper`) from n8n and returns its results. Connect your own destination to it.

- **Vertical:** Specialized Scrapers & Market Intelligence
- **Target Personas:** Market Researchers, E-Commerce Analysts, Growth Teams
- **Actor Store Page:** https://apify.com/trovevault/autoscout24-scraper?utm_source=n8n-template&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=autoscout24-scraper

## How to import
1. Open n8n → **Workflows** → **Import from File** and select the workflow file.
2. In **Run AutoScout24 Scraper**, add a Bearer Auth credential with your Apify API token.
3. Adjust the JSON body in the same node. It starts with a working example. Apify bills each run, so keep limits low at first.
4. Run the workflow, check the output, then connect the next node, such as Slack or Google Sheets.

## Sample Input
```json
{
  "searchTerms": [
    "volkswagen golf"
  ],
  "country": "",
  "maxResultsPerSearch": 20
}
```

**Video:** [A First Car for €8,000: 5 Small Cars Compared With 500 Listings](https://www.youtube.com/watch?v=Is4JS5023_g)
