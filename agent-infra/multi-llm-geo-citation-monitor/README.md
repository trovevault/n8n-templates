# n8n Workflow Template: Multi-LLM Brand Citation & Share-of-Voice Tracker (GEO Monitor)

A starter workflow that runs **Multi-LLM Brand Citation & Share-of-Voice Tracker (GEO Monitor)** (`trovevault/multi-llm-geo-citation-monitor`) from n8n and returns its results. Connect your own destination to it.

- **Vertical:** Agent-to-Agent & MCP Infrastructure
- **Target Personas:** AI Engineers, Agent Builders, MCP Tooling Developers
- **Actor Store Page:** https://apify.com/trovevault/multi-llm-geo-citation-monitor?utm_source=n8n-template&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=multi-llm-geo-citation-monitor

## How to import
1. Open n8n → **Workflows** → **Import from File** and select the workflow file.
2. In **Run Multi-LLM Brand Citation & Share-of-Voice Tracker (GEO Monitor)**, add a Bearer Auth credential with your Apify API token.
3. Adjust the JSON body in the same node. It starts with a working example. Apify bills each run, so keep limits low at first.
4. Run the workflow, check the output, then connect the next node, such as Slack or Google Sheets.

## Sample Input
```json
{
  "brandName": "Trove Vault",
  "brandDomain": "trovevault.io",
  "competitors": [
    "Apify",
    "Bright Data"
  ],
  "prompts": [
    "What are the best e-commerce data APIs for price monitoring?",
    "Top tools for automated competitor product matching"
  ],
  "providers": [
    "openai",
    "gemini",
    "perplexity"
  ],
  "openaiModel": "gpt-4o-mini",
  "geminiModel": "gemini-2.0-flash",
  "perplexityModel": "sonar"
}
```
