# Compare cost of living between cities with n8n

A starter workflow that runs **Cost of Living Scraper - Remote Work Score & Budget** (`trovevault/cost-of-living-scraper`) from n8n and returns its results. Connect your own destination to it.

- **Vertical:** Specialized Scrapers & Market Intelligence
- **Target Personas:** Market Researchers, E-Commerce Analysts, Growth Teams
- **Actor Store Page:** https://apify.com/trovevault/cost-of-living-scraper?utm_source=n8n-template&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=cost-of-living-scraper

## How to import
1. Open n8n → **Workflows** → **Import from File** and select the workflow file.
2. In **Run Cost of Living Scraper - Remote Work Score & Budget**, add a Bearer Auth credential with your Apify API token.
3. Adjust the JSON body in the same node. It starts with a working example. Apify bills each run, so keep limits low at first.
4. Run the workflow, check the output, then connect the next node, such as Slack or Google Sheets.

## Sample Input
```json
{
  "cities": [
    "New York",
    "London",
    "Lisbon",
    "Berlin",
    "Bangkok",
    "Buenos Aires",
    "Medellin",
    "Tallinn",
    "Tbilisi",
    "Bali"
  ],
  "referenceSalary": 80000
}
```

**Video:** [Ask Your AI Assistant About Internet Prices](https://www.youtube.com/shorts/fM71d0isThM)
