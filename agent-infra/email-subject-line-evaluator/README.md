# n8n Workflow Template: Email Subject Line A/B Test Evaluator

A starter workflow that runs **Email Subject Line A/B Test Evaluator** (`trovevault/email-subject-line-evaluator`) from n8n and returns its results. Connect your own destination to it.

- **Vertical:** Agent-to-Agent & MCP Infrastructure
- **Target Personas:** AI Engineers, Agent Builders, MCP Tooling Developers
- **Actor Store Page:** https://apify.com/trovevault/email-subject-line-evaluator?utm_source=n8n-template&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=email-subject-line-evaluator

## How to import
1. Open n8n → **Workflows** → **Import from File** and select the workflow file.
2. In **Run Email Subject Line A/B Test Evaluator**, add a Bearer Auth credential with your Apify API token.
3. Adjust the JSON body in the same node. It starts with a working example. Apify bills each run, so keep limits low at first.
4. Run the workflow, check the output, then connect the next node, such as Slack or Google Sheets.

## Sample Input
```json
{
  "subjectLines": [
    "Summer sale: 20% off until Sunday",
    "Something special just landed ☀️",
    "{{first_name}}, your summer offer is here"
  ],
  "campaignType": "promotion",
  "industry": "ecommerce",
  "audienceContext": "existing_customers",
  "campaignTopic": "20% off the summer collection until Sunday"
}
```
