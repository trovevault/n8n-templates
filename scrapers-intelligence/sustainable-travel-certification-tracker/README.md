# n8n Workflow Template: Sustainable Travel Certification Tracker

A starter workflow that runs **Sustainable Travel Certification Tracker** (`trovevault/sustainable-travel-certification-tracker`) from n8n and returns its results. Connect your own destination to it.

- **Vertical:** Specialized Scrapers & Market Intelligence
- **Target Personas:** Market Researchers, E-Commerce Analysts, Growth Teams
- **Actor Store Page:** https://apify.com/trovevault/sustainable-travel-certification-tracker?utm_source=n8n-template&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=sustainable-travel-certification-tracker

## How to import
1. Open n8n → **Workflows** → **Import from File** and select the workflow file.
2. In **Run Sustainable Travel Certification Tracker**, add a Bearer Auth credential with your Apify API token.
3. Adjust the JSON body in the same node. It starts with a working example. Apify bills each run, so keep limits low at first.
4. Run the workflow, check the output, then connect the next node, such as Slack or Google Sheets.

## Sample Input
```json
{
  "locations": [
    "Portugal"
  ],
  "certifications": [
    "green_key",
    "travelife"
  ],
  "maxResults": 5
}
```
