# n8n Workflow Template: Remote Work Hub Market Analyzer

A starter workflow that runs **Remote Work Hub Market Analyzer** (`trovevault/remote-work-hub-market-analyzer`) from n8n and returns its results. Connect your own destination to it.

- **Vertical:** E-Commerce Ops, Catalog & Margin
- **Target Personas:** E-Commerce Managers, Merchandising Ops, Pricing Analysts
- **Actor Store Page:** https://apify.com/trovevault/remote-work-hub-market-analyzer?utm_source=n8n-template&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=remote-work-hub-market-analyzer

## How to import
1. Open n8n → **Workflows** → **Import from File** and select the workflow file.
2. In **Run Remote Work Hub Market Analyzer**, add a Bearer Auth credential with your Apify API token.
3. Adjust the JSON body in the same node. It starts with a working example. Apify bills each run, so keep limits low at first.
4. Run the workflow, check the output, then connect the next node, such as Slack or Google Sheets.

## Sample Input
```json
{
  "locations": [
    "Lisbon, Portugal"
  ],
  "buyerProfile": "coworking_operator",
  "benchmarkAgainst": [
    "Porto, Portugal"
  ]
}
```
