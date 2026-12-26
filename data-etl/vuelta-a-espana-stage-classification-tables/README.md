# n8n Workflow Template: Vuelta a Espana Stage & Classification Tables

A starter workflow that runs **Vuelta a Espana Stage & Classification Tables** (`trovevault/vuelta-a-espana-stage-classification-tables`) from n8n and returns its results. Connect your own destination to it.

- **Vertical:** Data Validation & Stateless ETL
- **Target Personas:** Data Engineers, Backend Developers, Automation Architects
- **Actor Store Page:** https://apify.com/trovevault/vuelta-a-espana-stage-classification-tables?utm_source=n8n-template&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=vuelta-a-espana-stage-classification-tables

## How to import
1. Open n8n → **Workflows** → **Import from File** and select the workflow file.
2. In **Run Vuelta a Espana Stage & Classification Tables**, add a Bearer Auth credential with your Apify API token.
3. Adjust the JSON body in the same node. It starts with a working example. Apify bills each run, so keep limits low at first.
4. Run the workflow, check the output, then connect the next node, such as Slack or Google Sheets.

## Sample Input
```json
{
  "year": 2024
}
```
