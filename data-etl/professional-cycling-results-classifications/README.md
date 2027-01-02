# Get professional cycling results and standings with n8n

A starter workflow that runs **Professional Cycling Results & Classifications** (`trovevault/professional-cycling-results-classifications`) from n8n and returns its results. Connect your own destination to it.

- **Vertical:** Data Validation & Stateless ETL
- **Target Personas:** Data Engineers, Backend Developers, Automation Architects
- **Actor Store Page:** https://apify.com/trovevault/professional-cycling-results-classifications?utm_source=n8n-template&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=professional-cycling-results-classifications

## How to import
1. Open n8n → **Workflows** → **Import from File** and select the workflow file.
2. In **Run Professional Cycling Results & Classifications**, add a Bearer Auth credential with your Apify API token.
3. Adjust the JSON body in the same node. It starts with a working example. Apify bills each run, so keep limits low at first.
4. Run the workflow, check the output, then connect the next node, such as Slack or Google Sheets.

## Sample Input
```json
{
  "raceName": "Tour de France",
  "year": 2024,
  "resultScope": "winners_only",
  "maxRankPerClassification": 1,
  "includeStagePositions": false
}
```

**Video:** [Look Up a Cycling Team’s Top Tens in n8n](https://www.youtube.com/shorts/bQrEiSiD4aQ)
