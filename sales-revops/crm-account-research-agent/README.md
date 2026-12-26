# Research CRM accounts before sales calls with n8n

A starter workflow that runs **CRM Account Research Agent** (`trovevault/crm-account-research-agent`) from n8n and returns its results. Connect your own destination to it.

- **Vertical:** Sales Ops & Revenue Intelligence
- **Target Personas:** RevOps Engineers, SDR/BDR Leads, Growth Marketers
- **Actor Store Page:** https://apify.com/trovevault/crm-account-research-agent?utm_source=n8n-template&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=crm-account-research-agent

## How to import
1. Open n8n → **Workflows** → **Import from File** and select the workflow file.
2. In **Run CRM Account Research Agent**, add a Bearer Auth credential with your Apify API token.
3. Adjust the JSON body in the same node. It starts with a working example. Apify bills each run, so keep limits low at first.
4. Run the workflow, check the output, then connect the next node, such as Slack or Google Sheets.

## Sample Input
```json
{
  "accountList": "Apify | apify.com | Developer platform account. Interested in web data, automation, and AI agent workflows.\nOpenAI | openai.com | AI platform account for developer and enterprise workflows."
}
```
