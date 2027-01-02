# Calculate take-home pay in the US and Canada with n8n

A starter workflow that runs **US & Canada Salary Calculator - State & Provincial Net Pay** (`trovevault/us-ca-salary-calculator`) from n8n and returns its results. Connect your own destination to it.

- **Vertical:** E-Commerce Ops, Catalog & Margin
- **Target Personas:** E-Commerce Managers, Merchandising Ops, Pricing Analysts
- **Actor Store Page:** https://apify.com/trovevault/us-ca-salary-calculator?utm_source=n8n-template&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=us-ca-salary-calculator

## How to import
1. Open n8n → **Workflows** → **Import from File** and select the workflow file.
2. In **Run US & Canada Salary Calculator - State & Provincial Net Pay**, add a Bearer Auth credential with your Apify API token.
3. Adjust the JSON body in the same node. It starts with a working example. Apify bills each run, so keep limits low at first.
4. Run the workflow, check the output, then connect the next node, such as Slack or Google Sheets.

## Sample Input
```json
{
  "country": "US",
  "grossIncome": 70000,
  "state": "TX"
}
```

**Video:** [Turn a US Salary Into Monthly Take-Home Pay](https://www.youtube.com/shorts/MCvxgvTJPQw)
