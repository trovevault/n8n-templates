# Compare chess player ratings across platforms with n8n

A starter workflow that runs **Chess Ratings Aggregator** (`trovevault/chess-ratings-aggregator`) from n8n and returns its results. Connect your own destination to it.

- **Vertical:** Sales Ops & Revenue Intelligence
- **Target Personas:** RevOps Engineers, SDR/BDR Leads, Growth Marketers
- **Actor Store Page:** https://apify.com/trovevault/chess-ratings-aggregator?utm_source=n8n-template&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=chess-ratings-aggregator

## How to import
1. Open n8n → **Workflows** → **Import from File** and select the workflow file.
2. In **Run Chess Ratings Aggregator**, add a Bearer Auth credential with your Apify API token.
3. Adjust the JSON body in the same node. It starts with a working example. Apify bills each run, so keep limits low at first.
4. Run the workflow, check the output, then connect the next node, such as Slack or Google Sheets.

## Sample Input
```json
{
  "mode": "player",
  "topN": 1,
  "playerName": "Magnus Carlsen",
  "fideId": "1503014",
  "includeChessCom": false,
  "includeLichess": false
}
```

**Video:** [A Weekly Blitz Rating Update in n8n](https://www.youtube.com/shorts/mYHhLJOWJ-o)
