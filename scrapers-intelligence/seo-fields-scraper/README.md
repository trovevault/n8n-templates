# Extract title tags, meta descriptions, and SEO data in bulk with n8n

A starter workflow that runs **SEO Fields Scraper** (`trovevault/seo-fields-scraper`) from n8n and returns its results. Connect your own destination to it.

- **Vertical:** Specialized Scrapers & Market Intelligence
- **Target Personas:** Market Researchers, E-Commerce Analysts, Growth Teams
- **Actor Store Page:** https://apify.com/trovevault/seo-fields-scraper?utm_source=n8n-template&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=seo-fields-scraper

## How to import
1. Open n8n → **Workflows** → **Import from File** and select the workflow file.
2. In **Run SEO Fields Scraper**, add a Bearer Auth credential with your Apify API token.
3. Adjust the JSON body in the same node. It starts with a working example. Apify bills each run, so keep limits low at first.
4. Run the workflow, check the output, then connect the next node, such as Slack or Google Sheets.

## Sample Input
```json
{
  "startUrls": [
    {
      "url": "https://apify.com/",
      "label": "Apify homepage"
    }
  ],
  "maxPages": 3
}
```

**Video:** [Collect Every Page’s Share Image With n8n](https://www.youtube.com/shorts/uoS8MQ6BbEQ)
