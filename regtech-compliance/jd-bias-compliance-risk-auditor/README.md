# n8n Workflow Template: Job Description Bias And Risk Auditor

A starter workflow that runs **Job Description Bias And Risk Auditor** (`trovevault/jd-bias-compliance-risk-auditor`) from n8n and returns its results. Connect your own destination to it.

- **Vertical:** RegTech, Legal & EU Compliance
- **Target Personas:** Compliance Officers, DPOs, Legal Ops, SaaS Founders
- **Actor Store Page:** https://apify.com/trovevault/jd-bias-compliance-risk-auditor?utm_source=n8n-template&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=jd-bias-compliance-risk-auditor

## How to import
1. Open n8n → **Workflows** → **Import from File** and select the workflow file.
2. In **Run Job Description Bias And Risk Auditor**, add a Bearer Auth credential with your Apify API token.
3. Adjust the JSON body in the same node. It starts with a working example. Apify bills each run, so keep limits low at first.
4. Run the workflow, check the output, then connect the next node, such as Slack or Google Sheets.

## Sample Input
```json
{
  "jobDescription": "Senior Growth Rockstar\n\nWe are looking for a young and energetic digital native to join our fast-paced team in London. The ideal candidate is a native English speaker who can work long hours under pressure, travel at short notice, and thrive in a work-hard-play-hard culture. Must have 10+ years of SaaS experience and be able to lift office equipment when needed. Competitive salary. Remote friendly."
}
```
