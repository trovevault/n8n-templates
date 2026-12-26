# n8n Workflow Template: Eurovision Results & Scoreboards

A starter workflow that runs **Eurovision Results & Scoreboards** (`trovevault/eurovision-results-scoreboards`) from n8n and returns its results. Connect your own destination to it.

- **Vertical:** RegTech, Legal & EU Compliance
- **Target Personas:** Compliance Officers, DPOs, Legal Ops, SaaS Founders
- **Actor Store Page:** https://apify.com/trovevault/eurovision-results-scoreboards?utm_source=n8n-template&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=eurovision-results-scoreboards

## How to import
1. Open n8n → **Workflows** → **Import from File** and select the workflow file.
2. In **Run Eurovision Results & Scoreboards**, add a Bearer Auth credential with your Apify API token.
3. Adjust the JSON body in the same node. It starts with a working example. Apify bills each run, so keep limits low at first.
4. Run the workflow, check the output, then connect the next node, such as Slack or Google Sheets.

## Sample Input
```json
{
  "startYear": 2025,
  "endYear": 2025,
  "stages": [
    "final"
  ]
}
```
