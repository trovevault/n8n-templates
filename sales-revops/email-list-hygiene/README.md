# Clean and verify an email list with n8n

A starter workflow that runs **Email List Hygiene** (`trovevault/email-list-hygiene`) from n8n and returns its results. Connect your own destination to it.

- **Vertical:** Sales Ops & Revenue Intelligence
- **Target Personas:** RevOps Engineers, SDR/BDR Leads, Growth Marketers
- **Actor Store Page:** https://apify.com/trovevault/email-list-hygiene?utm_source=n8n-template&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=email-list-hygiene

## How to import
1. Open n8n → **Workflows** → **Import from File** and select the workflow file.
2. In **Run Email List Hygiene**, add a Bearer Auth credential with your Apify API token.
3. Adjust the JSON body in the same node. It starts with a working example. Apify bills each run, so keep limits low at first.
4. Run the workflow, check the output, then connect the next node, such as Slack or Google Sheets.

## Sample Input
```json
{
  "emails": [
    "valid@gmail.com",
    "admin@example.com",
    "user@mailinator.com",
    "test@nonexistentdomain12345.com"
  ]
}
```

**Video:** [Count the Real Sign-Ups in Your Free Trial](https://www.youtube.com/shorts/kkuT3_F4pMY)
