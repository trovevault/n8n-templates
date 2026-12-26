# n8n Workflow Template: Academic Conference CFP & Registration Monitor

A starter workflow that runs **Academic Conference CFP & Registration Monitor** (`trovevault/academic-conference-cfp-monitor`) from n8n and returns its results. Connect your own destination to it.

- **Vertical:** Specialized Scrapers & Market Intelligence
- **Target Personas:** Market Researchers, E-Commerce Analysts, Growth Teams
- **Actor Store Page:** https://apify.com/trovevault/academic-conference-cfp-monitor?utm_source=n8n-template&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=academic-conference-cfp-monitor

## How to import
1. Open n8n → **Workflows** → **Import from File** and select the workflow file.
2. In **Run Academic Conference CFP & Registration Monitor**, add a Bearer Auth credential with your Apify API token.
3. Adjust the JSON body in the same node. It starts with a working example. Apify bills each run, so keep limits low at first.
4. Run the workflow, check the output, then connect the next node, such as Slack or Google Sheets.

## Sample Input
```json
{
  "sourceBundles": [
    "curated-upcoming-deadlines"
  ]
}
```
