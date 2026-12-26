# n8n Workflow Template: Executive PDF & Branded Report Generator

A starter workflow that runs **Executive PDF & Branded Report Generator** (`trovevault/executive-pdf-report-generator`) from n8n and returns its results. Connect your own destination to it.

- **Vertical:** Data Validation & Stateless ETL
- **Target Personas:** Data Engineers, Backend Developers, Automation Architects
- **Actor Store Page:** https://apify.com/trovevault/executive-pdf-report-generator?utm_source=n8n-template&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=executive-pdf-report-generator

## How to import
1. Open n8n → **Workflows** → **Import from File** and select the workflow file.
2. In **Run Executive PDF & Branded Report Generator**, add a Bearer Auth credential with your Apify API token.
3. Adjust the JSON body in the same node. It starts with a working example. Apify bills each run, so keep limits low at first.
4. Run the workflow, check the output, then connect the next node, such as Slack or Google Sheets.

## Sample Input
```json
{
  "template": "executive_report",
  "title": "Q4 E-Commerce Margin & Performance Summary",
  "subtitle": "Executive Briefing",
  "companyName": "Trove Vault",
  "primaryColor": "#0f172a",
  "accentColor": "#09b1ba",
  "markdownBody": "## Executive Summary\nCross-border landed cost optimization improved net margin by +2.1% across EU and UK channels.",
  "pageSize": "A4"
}
```
