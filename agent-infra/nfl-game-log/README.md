# n8n Workflow Template: NFL Game Log: Player & Team Match History

A starter workflow that runs **NFL Game Log: Player & Team Match History** (`trovevault/nfl-game-log`) from n8n and returns its results. Connect your own destination to it.

- **Vertical:** Agent-to-Agent & MCP Infrastructure
- **Target Personas:** AI Engineers, Agent Builders, MCP Tooling Developers
- **Actor Store Page:** https://apify.com/trovevault/nfl-game-log?utm_source=n8n-template&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=nfl-game-log

## How to import
1. Open n8n → **Workflows** → **Import from File** and select the workflow file.
2. In **Run NFL Game Log: Player & Team Match History**, add a Bearer Auth credential with your Apify API token.
3. Adjust the JSON body in the same node. It starts with a working example. Apify bills each run, so keep limits low at first.
4. Run the workflow, check the output, then connect the next node, such as Slack or Google Sheets.

## Sample Input
```json
{
  "players": [
    "Patrick Mahomes"
  ],
  "maxItems": 10
}
```
