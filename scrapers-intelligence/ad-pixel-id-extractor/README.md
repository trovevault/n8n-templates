# Find Facebook, TikTok, and Google ad pixel IDs on any website with n8n

A starter workflow that runs **Ad Pixel Id Extractor** (`trovevault/ad-pixel-id-extractor`) from n8n and returns its results. Connect your own destination to it.

- **Vertical:** Specialized Scrapers & Market Intelligence
- **Target Personas:** Market Researchers, E-Commerce Analysts, Growth Teams
- **Actor Store Page:** https://apify.com/trovevault/ad-pixel-id-extractor?utm_source=n8n-template&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=ad-pixel-id-extractor

## How to import
1. Open n8n → **Workflows** → **Import from File** and select the workflow file.
2. In **Run Ad Pixel Id Extractor**, add a Bearer Auth credential with your Apify API token.
3. Adjust the JSON body in the same node. It starts with a working example. Apify bills each run, so keep limits low at first.
4. Run the workflow, check the output, then connect the next node, such as Slack or Google Sheets.

## Sample Input
```json
{
  "urls": [
    "https://www.cotopaxi.com"
  ]
}
```

**Video:** [A Monthly Google Ads Tag Check in n8n](https://www.youtube.com/shorts/oriUVTW6PC8)
