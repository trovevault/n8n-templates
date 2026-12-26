# n8n Workflow Template: Global Corporate Ownership & UBO Graph Resolver

A starter workflow that runs **Global Corporate Ownership & UBO Graph Resolver** (`trovevault/global-corporate-ownership-resolver`) from n8n and returns its results. Connect your own destination to it.

- **Vertical:** Sales Ops & Revenue Intelligence
- **Target Personas:** RevOps Engineers, SDR/BDR Leads, Growth Marketers
- **Actor Store Page:** https://apify.com/trovevault/global-corporate-ownership-resolver?utm_source=n8n-template&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=global-corporate-ownership-resolver

## How to import
1. Open n8n → **Workflows** → **Import from File** and select the workflow file.
2. In **Run Global Corporate Ownership & UBO Graph Resolver**, add a Bearer Auth credential with your Apify API token.
3. Adjust the JSON body in the same node. It starts with a working example. Apify bills each run, so keep limits low at first.
4. Run the workflow, check the output, then connect the next node, such as Slack or Google Sheets.

## Sample Input
```json
{
  "queries": [
    "Apple Inc",
    "Spotify Technology"
  ]
}
```
