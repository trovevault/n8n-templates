# n8n Workflow Template: MCP Tool Description Optimizer

A starter workflow that runs **MCP Tool Description Optimizer** (`trovevault/mcp-tool-description-optimizer`) from n8n and returns its results. Connect your own destination to it.

- **Vertical:** Agent-to-Agent & MCP Infrastructure
- **Target Personas:** AI Engineers, Agent Builders, MCP Tooling Developers
- **Actor Store Page:** https://apify.com/trovevault/mcp-tool-description-optimizer?utm_source=n8n-template&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=mcp-tool-description-optimizer

## How to import
1. Open n8n → **Workflows** → **Import from File** and select the workflow file.
2. In **Run MCP Tool Description Optimizer**, add a Bearer Auth credential with your Apify API token.
3. Adjust the JSON body in the same node. It starts with a working example. Apify bills each run, so keep limits low at first.
4. Run the workflow, check the output, then connect the next node, such as Slack or Google Sheets.

## Sample Input
```json
{
  "toolsJson": "{\n  \"tools\": [\n    {\n      \"name\": \"search_documents\",\n      \"description\": \"Search docs\",\n      \"inputSchema\": {\n        \"type\": \"object\",\n        \"properties\": {\n          \"query\": { \"type\": \"string\", \"description\": \"query\" },\n          \"limit\": { \"type\": \"integer\" }\n        },\n        \"required\": [\"query\"]\n      }\n    },\n    {\n      \"name\": \"find_document\",\n      \"description\": \"Find a document\",\n      \"inputSchema\": {\n        \"type\": \"object\",\n        \"properties\": {\n          \"query\": { \"type\": \"string\" },\n          \"limit\": { \"type\": \"integer\" }\n        },\n        \"required\": [\"query\"]\n      }\n    },\n    {\n      \"name\": \"delete_document\",\n      \"description\": \"Delete a document by id\",\n      \"inputSchema\": {\n        \"type\": \"object\",\n        \"properties\": {\n          \"documentId\": { \"type\": \"string\" },\n          \"confirm\": { \"type\": \"boolean\", \"description\": \"confirm deletion\" }\n        },\n        \"required\": [\"documentId\", \"confirm\"]\n      }\n    }\n  ]\n}",
  "agentContext": "Knowledge-base agent with document search, retrieval, update, and deletion tools."
}
```
