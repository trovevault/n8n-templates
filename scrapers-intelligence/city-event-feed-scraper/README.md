# Find local events in any city with n8n

A starter workflow that runs **City Event Feed Scraper** (`trovevault/city-event-feed-scraper`) from n8n and returns its results. Connect your own destination to it.

- **Vertical:** Specialized Scrapers & Market Intelligence
- **Target Personas:** Market Researchers, E-Commerce Analysts, Growth Teams
- **Actor Store Page:** https://apify.com/trovevault/city-event-feed-scraper?utm_source=n8n-template&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=city-event-feed-scraper

## How to import
1. Open n8n → **Workflows** → **Import from File** and select the workflow file.
2. In **Run City Event Feed Scraper**, add a Bearer Auth credential with your Apify API token.
3. Adjust the JSON body in the same node. It starts with a working example. Apify bills each run, so keep limits low at first.
4. Run the workflow, check the output, then connect the next node, such as Slack or Google Sheets.

## Sample Input
```json
{
  "cities": [
    "London"
  ],
  "sources": [
    "eventbrite",
    "songkick"
  ],
  "maxEventsPerCity": 25
}
```

**Video:** [Let Your AI Assistant Check Show Times](https://www.youtube.com/shorts/fE0qni6sXfo)
