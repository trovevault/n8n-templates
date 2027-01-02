# Get World Cup results and tables with n8n

A starter workflow that runs **World Cup Results & Tables** (`trovevault/world-cup-results-tables`) from n8n and returns its results. Connect your own destination to it.

- **Vertical:** Data Validation & Stateless ETL
- **Target Personas:** Data Engineers, Backend Developers, Automation Architects
- **Actor Store Page:** https://apify.com/trovevault/world-cup-results-tables?utm_source=n8n-template&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=world-cup-results-tables

## How to import
1. Open n8n → **Workflows** → **Import from File** and select the workflow file.
2. In **Run World Cup Results & Tables**, add a Bearer Auth credential with your Apify API token.
3. Adjust the JSON body in the same node. It starts with a working example. Apify bills each run, so keep limits low at first.
4. Run the workflow, check the output, then connect the next node, such as Slack or Google Sheets.

## Sample Input
```json
{
  "year": "2026"
}
```

**Video:** [Ask Your AI Assistant About World Cup Venues](https://www.youtube.com/shorts/Hs_GcV5BSfI)
