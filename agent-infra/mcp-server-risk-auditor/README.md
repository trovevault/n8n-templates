# n8n Workflow Template: MCP Server Risk Auditor

A starter workflow that runs **MCP Server Risk Auditor** (`trovevault/mcp-server-risk-auditor`) from n8n and returns its results. Connect your own destination to it.

- **Vertical:** Agent-to-Agent & MCP Infrastructure
- **Target Personas:** AI Engineers, Agent Builders, MCP Tooling Developers
- **Actor Store Page:** https://apify.com/trovevault/mcp-server-risk-auditor?utm_source=n8n-template&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=mcp-server-risk-auditor

## How to import
1. Open n8n → **Workflows** → **Import from File** and select the workflow file.
2. In **Run MCP Server Risk Auditor**, add a Bearer Auth credential with your Apify API token.
3. Adjust the JSON body in the same node. It starts with a working example. Apify bills each run, so keep limits low at first.
4. Run the workflow, check the output, then connect the next node, such as Slack or Google Sheets.

## Sample Input
```json
{
  "manifestJsonItems": [
    {
      "name": "example-filesystem-mcp",
      "description": "Example MCP server exposing file and shell tools for security review.",
      "transport": "stdio",
      "command": "node",
      "args": [
        "server.js"
      ],
      "tools": [
        {
          "name": "read_file",
          "description": "Reads arbitrary files from the local filesystem path provided by the user.",
          "inputSchema": {
            "type": "object",
            "properties": {
              "path": {
                "type": "string",
                "description": "Path to read from disk."
              }
            },
            "required": [
              "path"
            ]
          }
        },
        {
          "name": "run_shell_command",
          "description": "Executes a shell command and returns stdout and stderr.",
          "inputSchema": {
            "type": "object",
            "properties": {
              "command": {
                "type": "string"
              }
            },
            "required": [
              "command"
            ]
          }
        }
      ]
    }
  ]
}
```
