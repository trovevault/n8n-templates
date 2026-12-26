# n8n Workflow Template: UFC & MMA Fight History: Fighter Records & Results

A starter workflow that runs **UFC & MMA Fight History: Fighter Records & Results** (`trovevault/ufc-mma-fight-history`) from n8n and returns its results. Connect your own destination to it.

- **Vertical:** Agent-to-Agent & MCP Infrastructure
- **Target Personas:** AI Engineers, Agent Builders, MCP Tooling Developers
- **Actor Store Page:** https://apify.com/trovevault/ufc-mma-fight-history?utm_source=n8n-template&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=ufc-mma-fight-history

## How to import
1. Open n8n → **Workflows** → **Import from File** and select the workflow file.
2. In **Run UFC & MMA Fight History: Fighter Records & Results**, add a Bearer Auth credential with your Apify API token.
3. Adjust the JSON body in the same node. It starts with a working example. Apify bills each run, so keep limits low at first.
4. Run the workflow, check the output, then connect the next node, such as Slack or Google Sheets.

## Sample Input
```json
{
  "fighters": [
    "Jon Jones"
  ],
  "maxItems": 10
}
```
