# Get Turkish football results and Super Lig tables with n8n

A starter workflow that runs **Turkey Football Results & Tables** (`trovevault/turkey-football-results-tables`) from n8n and returns its results. Connect your own destination to it.

- **Vertical:** Data Validation & Stateless ETL
- **Target Personas:** Data Engineers, Backend Developers, Automation Architects
- **Actor Store Page:** https://apify.com/trovevault/turkey-football-results-tables?utm_source=n8n-template&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=turkey-football-results-tables

## How to import
1. Open n8n → **Workflows** → **Import from File** and select the workflow file.
2. In **Run Turkey Football Results & Tables**, add a Bearer Auth credential with your Apify API token.
3. Adjust the JSON body in the same node. It starts with a working example. Apify bills each run, so keep limits low at first.
4. Run the workflow, check the output, then connect the next node, such as Slack or Google Sheets.

## Sample Input
```json
{
  "leagues": [
    "super-lig"
  ]
}
```

**Video:** [Teach Statistics With Süper Lig Scores](https://www.youtube.com/shorts/SlAhiTjMyhw)
