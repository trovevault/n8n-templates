# n8n Workflow Template: Conference Events Scout

A starter workflow that runs **Conference Events Scout** (`trovevault/conference-events-scout`) from n8n and returns its results. Connect your own destination to it.

- **Vertical:** Sales Ops & Revenue Intelligence
- **Target Personas:** RevOps Engineers, SDR/BDR Leads, Growth Marketers
- **Actor Store Page:** https://apify.com/trovevault/conference-events-scout?utm_source=n8n-template&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=conference-events-scout

## How to import
1. Open n8n → **Workflows** → **Import from File** and select the workflow file.
2. In **Run Conference Events Scout**, add a Bearer Auth credential with your Apify API token.
3. Adjust the JSON body in the same node. It starts with a working example. Apify bills each run, so keep limits low at first.
4. Run the workflow, check the output, then connect the next node, such as Slack or Google Sheets.

## Sample Input
```json
{
  "categories": [
    "AI & Machine Learning"
  ],
  "region": "Worldwide",
  "maxResults": 5,
  "companyDescription": "A B2B SaaS company selling web data, scraping automation, and AI data workflows to developers, agencies, and e-commerce teams.",
  "aiProvider": "none"
}
```
