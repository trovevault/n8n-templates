# n8n Workflow Template: UEFA Euro Results & Tables

A starter workflow that runs **UEFA Euro Results & Tables** (`trovevault/uefa-euro-results-tables`) from n8n and returns its results. Connect your own destination to it.

- **Vertical:** RegTech, Legal & EU Compliance
- **Target Personas:** Compliance Officers, DPOs, Legal Ops, SaaS Founders
- **Actor Store Page:** https://apify.com/trovevault/uefa-euro-results-tables?utm_source=n8n-template&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=uefa-euro-results-tables

## How to import
1. Open n8n → **Workflows** → **Import from File** and select the workflow file.
2. In **Run UEFA Euro Results & Tables**, add a Bearer Auth credential with your Apify API token.
3. Adjust the JSON body in the same node. It starts with a working example. Apify bills each run, so keep limits low at first.
4. Run the workflow, check the output, then connect the next node, such as Slack or Google Sheets.

## Sample Input
```json
{
  "season": "2024"
}
```
