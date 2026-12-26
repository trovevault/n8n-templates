# n8n Workflow Template: CRM Hygiene & Deduplication Engine

A starter workflow that runs **CRM Hygiene & Deduplication Engine** (`trovevault/crm-hygiene-deduplication-engine`) from n8n and returns its results. Connect your own destination to it.

- **Vertical:** Sales Ops & Revenue Intelligence
- **Target Personas:** RevOps Engineers, SDR/BDR Leads, Growth Marketers
- **Actor Store Page:** https://apify.com/trovevault/crm-hygiene-deduplication-engine?utm_source=n8n-template&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=crm-hygiene-deduplication-engine

## How to import
1. Open n8n → **Workflows** → **Import from File** and select the workflow file.
2. In **Run CRM Hygiene & Deduplication Engine**, add a Bearer Auth credential with your Apify API token.
3. Adjust the JSON body in the same node. It starts with a working example. Apify bills each run, so keep limits low at first.
4. Run the workflow, check the output, then connect the next node, such as Slack or Google Sheets.

## Sample Input
```json
{
  "records": [
    {
      "id": "crm-101",
      "firstName": "Sarah",
      "lastName": "Jenkins",
      "email": "SARAH.JENKINS@ACME.COM",
      "phone": "(415) 555-0192",
      "company": "Acme Corp., Inc.",
      "website": "https://www.acme.com/about",
      "title": "VP of Revenue Operations"
    },
    {
      "id": "crm-102",
      "fullName": "Sarah Jenkins",
      "email": "sarah.jenkins@acme.com",
      "phone": "+1 415 555 0192",
      "company": "Acme",
      "title": "Vice President, RevOps"
    },
    {
      "id": "crm-103",
      "fullName": "Sara Jenkins",
      "phone": "(415) 555-0192 ext 42",
      "company": "Acme Inc.",
      "website": "acme.com"
    },
    {
      "id": "crm-104",
      "firstName": "Marcus",
      "lastName": "Vance",
      "email": "sales@globex.io",
      "phone": "(212) 555-0144",
      "company": "Globex GmbH",
      "title": "Director of Engineering"
    }
  ],
  "defaultCountryCode": "US",
  "fuzzyThreshold": 0.85,
  "maxRecords": 1000
}
```
