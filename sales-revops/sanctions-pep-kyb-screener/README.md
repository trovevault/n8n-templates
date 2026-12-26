# n8n Workflow Template: Sanctions, PEP & Adverse-Registry KYB Screener

A starter workflow that runs **Sanctions, PEP & Adverse-Registry KYB Screener** (`trovevault/sanctions-pep-kyb-screener`) from n8n and returns its results. Connect your own destination to it.

- **Vertical:** Sales Ops & Revenue Intelligence
- **Target Personas:** RevOps Engineers, SDR/BDR Leads, Growth Marketers
- **Actor Store Page:** https://apify.com/trovevault/sanctions-pep-kyb-screener?utm_source=n8n-template&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=sanctions-pep-kyb-screener

## How to import
1. Open n8n → **Workflows** → **Import from File** and select the workflow file.
2. In **Run Sanctions, PEP & Adverse-Registry KYB Screener**, add a Bearer Auth credential with your Apify API token.
3. Adjust the JSON body in the same node. It starts with a working example. Apify bills each run, so keep limits low at first.
4. Run the workflow, check the output, then connect the next node, such as Slack or Google Sheets.

## Sample Input
```json
{
  "names": [
    "Acme Robotics Inc",
    "Bank Melli Iran"
  ],
  "lists": [
    "ofac_sdn",
    "ofac_consolidated"
  ]
}
```
