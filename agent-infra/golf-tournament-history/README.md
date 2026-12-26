# n8n Workflow Template: Golf Tournament History: PGA, LPGA, DP World & LIV Results

A starter workflow that runs **Golf Tournament History: PGA, LPGA, DP World & LIV Results** (`trovevault/golf-tournament-history`) from n8n and returns its results. Connect your own destination to it.

- **Vertical:** Agent-to-Agent & MCP Infrastructure
- **Target Personas:** AI Engineers, Agent Builders, MCP Tooling Developers
- **Actor Store Page:** https://apify.com/trovevault/golf-tournament-history?utm_source=n8n-template&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=golf-tournament-history

## How to import
1. Open n8n → **Workflows** → **Import from File** and select the workflow file.
2. In **Run Golf Tournament History: PGA, LPGA, DP World & LIV Results**, add a Bearer Auth credential with your Apify API token.
3. Adjust the JSON body in the same node. It starts with a working example. Apify bills each run, so keep limits low at first.
4. Run the workflow, check the output, then connect the next node, such as Slack or Google Sheets.

## Sample Input
```json
{
  "players": [
    "Scottie Scheffler"
  ],
  "maxItems": 10
}
```
