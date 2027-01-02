# Check if an online store is ready for AI shopping agents with n8n

A starter workflow that runs **AI Commerce Agent Readiness Auditor** (`trovevault/ai-commerce-agent-readiness-auditor`) from n8n and returns its results. Connect your own destination to it.

- **Vertical:** RegTech, Legal & EU Compliance
- **Target Personas:** Compliance Officers, DPOs, Legal Ops, SaaS Founders
- **Actor Store Page:** https://apify.com/trovevault/ai-commerce-agent-readiness-auditor?utm_source=n8n-template&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=ai-commerce-agent-readiness-auditor

## How to import
1. Open n8n → **Workflows** → **Import from File** and select the workflow file.
2. In **Run AI Commerce Agent Readiness Auditor**, add a Bearer Auth credential with your Apify API token.
3. Adjust the JSON body in the same node. It starts with a working example. Apify bills each run, so keep limits low at first.
4. Run the workflow, check the output, then connect the next node, such as Slack or Google Sheets.

## Sample Input
```json
{
  "startUrls": [
    {
      "url": "https://demo.saleor.io/",
      "label": "Saleor demo storefront"
    }
  ],
  "shoppingTasks": [
    "Find a product suitable as a gift",
    "Find shipping or delivery information"
  ]
}
```
