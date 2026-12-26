# n8n Workflow Template: Football (Soccer) Match History: Player & Team Results

A starter workflow that runs **Football (Soccer) Match History: Player & Team Results** (`trovevault/soccer-match-history`) from n8n and returns its results. Connect your own destination to it.

- **Vertical:** Agent-to-Agent & MCP Infrastructure
- **Target Personas:** AI Engineers, Agent Builders, MCP Tooling Developers
- **Actor Store Page:** https://apify.com/trovevault/soccer-match-history?utm_source=n8n-template&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=soccer-match-history

## How to import
1. Open n8n → **Workflows** → **Import from File** and select the workflow file.
2. In **Run Football (Soccer) Match History: Player & Team Results**, add a Bearer Auth credential with your Apify API token.
3. Adjust the JSON body in the same node. It starts with a working example. Apify bills each run, so keep limits low at first.
4. Run the workflow, check the output, then connect the next node, such as Slack or Google Sheets.

## Sample Input
```json
{
  "players": [
    "Bukayo Saka"
  ],
  "maxItems": 10
}
```
