# Analyze a chess opponent's games and openings with n8n

A starter workflow that runs **Chess Opponent Analyzer** (`trovevault/chess-opponent-analyzer`) from n8n and returns its results. Connect your own destination to it.

- **Vertical:** Data Validation & Stateless ETL
- **Target Personas:** Data Engineers, Backend Developers, Automation Architects
- **Actor Store Page:** https://apify.com/trovevault/chess-opponent-analyzer?utm_source=n8n-template&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=chess-opponent-analyzer

## How to import
1. Open n8n → **Workflows** → **Import from File** and select the workflow file.
2. In **Run Chess Opponent Analyzer**, add a Bearer Auth credential with your Apify API token.
3. Adjust the JSON body in the same node. It starts with a working example. Apify bills each run, so keep limits low at first.
4. Run the workflow, check the output, then connect the next node, such as Slack or Google Sheets.

## Sample Input
```json
{
  "lichessUsername": "DrNykterstein",
  "dateFrom": "",
  "dateTo": ""
}
```

**Video:** [Compare Chess Players With Your AI Assistant](https://www.youtube.com/shorts/IkAweS4_Pkw)
