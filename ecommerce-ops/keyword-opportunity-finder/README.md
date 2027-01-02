# Find keyword ideas from People Also Ask questions with n8n

A starter workflow that runs **Keyword Opportunity Finder** (`trovevault/keyword-opportunity-finder`) from n8n and returns its results. Connect your own destination to it.

- **Vertical:** E-Commerce Ops, Catalog & Margin
- **Target Personas:** E-Commerce Managers, Merchandising Ops, Pricing Analysts
- **Actor Store Page:** https://apify.com/trovevault/keyword-opportunity-finder?utm_source=n8n-template&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=keyword-opportunity-finder

## How to import
1. Open n8n → **Workflows** → **Import from File** and select the workflow file.
2. In **Run Keyword Opportunity Finder**, add a Bearer Auth credential with your Apify API token.
3. Adjust the JSON body in the same node. It starts with a working example. Apify bills each run, so keep limits low at first.
4. Run the workflow, check the output, then connect the next node, such as Slack or Google Sheets.

## Sample Input
```json
{
  "keyword": "robot vacuum",
  "maxQuestions": 3
}
```

**Video:** [Questions Everyone Already Answered](https://www.youtube.com/shorts/FfEt8EPA5_E)
