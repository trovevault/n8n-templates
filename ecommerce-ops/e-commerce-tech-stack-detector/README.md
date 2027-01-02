# Detect the tech stack of online stores with n8n

A starter workflow that runs **E-Commerce Tech Stack Detector** (`trovevault/e-commerce-tech-stack-detector`) from n8n and returns its results. Connect your own destination to it.

- **Vertical:** E-Commerce Ops, Catalog & Margin
- **Target Personas:** E-Commerce Managers, Merchandising Ops, Pricing Analysts
- **Actor Store Page:** https://apify.com/trovevault/e-commerce-tech-stack-detector?utm_source=n8n-template&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=e-commerce-tech-stack-detector

## How to import
1. Open n8n → **Workflows** → **Import from File** and select the workflow file.
2. In **Run E-Commerce Tech Stack Detector**, add a Bearer Auth credential with your Apify API token.
3. Adjust the JSON body in the same node. It starts with a working example. Apify bills each run, so keep limits low at first.
4. Run the workflow, check the output, then connect the next node, such as Slack or Google Sheets.

## Sample Input
```json
{
  "startUrls": [
    {
      "url": "https://www.cotopaxi.com"
    },
    {
      "url": "https://www.gymshark.com"
    },
    {
      "url": "https://ruggable.com"
    }
  ]
}
```

**Video:** [See the Apps Behind Any Online Store](https://www.youtube.com/shorts/ZOE8zZ-am2I)
