# Check if an email domain is blacklisted with n8n

A starter workflow that runs **Email Domain Blacklist Checker** (`trovevault/email-domain-blacklist-checker`) from n8n and returns its results. Connect your own destination to it.

- **Vertical:** Data Validation & Stateless ETL
- **Target Personas:** Data Engineers, Backend Developers, Automation Architects
- **Actor Store Page:** https://apify.com/trovevault/email-domain-blacklist-checker?utm_source=n8n-template&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=email-domain-blacklist-checker

## How to import
1. Open n8n → **Workflows** → **Import from File** and select the workflow file.
2. In **Run Email Domain Blacklist Checker**, add a Bearer Auth credential with your Apify API token.
3. Adjust the JSON body in the same node. It starts with a working example. Apify bills each run, so keep limits low at first.
4. Run the workflow, check the output, then connect the next node, such as Slack or Google Sheets.

## Sample Input
```json
{
  "domains": [
    "mybrand.com",
    "newsletter.example.com"
  ]
}
```

**Video:** [Check Your Email Signing Key in n8n](https://www.youtube.com/shorts/PC9cHvGsHEs)
