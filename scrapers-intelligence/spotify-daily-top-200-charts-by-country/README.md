# Get Spotify Top 200 charts by country with n8n

A starter workflow that runs **Spotify Top 200 Charts Scraper** (`trovevault/spotify-daily-top-200-charts-by-country`) from n8n and returns its results. Connect your own destination to it.

- **Vertical:** Specialized Scrapers & Market Intelligence
- **Target Personas:** Market Researchers, E-Commerce Analysts, Growth Teams
- **Actor Store Page:** https://apify.com/trovevault/spotify-daily-top-200-charts-by-country?utm_source=n8n-template&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=spotify-daily-top-200-charts-by-country

## How to import
1. Open n8n → **Workflows** → **Import from File** and select the workflow file.
2. In **Run Spotify Top 200 Charts Scraper**, add a Bearer Auth credential with your Apify API token.
3. Adjust the JSON body in the same node. It starts with a working example. Apify bills each run, so keep limits low at first.
4. Run the workflow, check the output, then connect the next node, such as Slack or Google Sheets.

## Sample Input
```json
{
  "markets": [
    "Global",
    "United States",
    "Brazil",
    "Portugal"
  ],
  "chartType": "daily"
}
```

**Video:** [Spotify Top 200 Charts Scraper Tutorial: Daily, Weekly, A&R Filters & Track Metadata](https://www.youtube.com/watch?v=FgOD5m42pU4)
