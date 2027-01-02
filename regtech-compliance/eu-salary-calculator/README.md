# Calculate net salary in all 27 EU countries with n8n

A starter workflow that runs **EU Salary Calculator - Net Pay Across All 27 EU Countries** (`trovevault/eu-salary-calculator`) from n8n and returns its results. Connect your own destination to it.

- **Vertical:** RegTech, Legal & EU Compliance
- **Target Personas:** Compliance Officers, DPOs, Legal Ops, SaaS Founders
- **Actor Store Page:** https://apify.com/trovevault/eu-salary-calculator?utm_source=n8n-template&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=eu-salary-calculator

## How to import
1. Open n8n → **Workflows** → **Import from File** and select the workflow file.
2. In **Run EU Salary Calculator - Net Pay Across All 27 EU Countries**, add a Bearer Auth credential with your Apify API token.
3. Adjust the JSON body in the same node. It starts with a working example. Apify bills each run, so keep limits low at first.
4. Run the workflow, check the output, then connect the next node, such as Slack or Google Sheets.

## Sample Input
```json
{
  "grossIncome": 70000,
  "countries": []
}
```

**Video:** [Ask Your AI Assistant What You’d Keep](https://www.youtube.com/shorts/s7KXwRknrfU)
