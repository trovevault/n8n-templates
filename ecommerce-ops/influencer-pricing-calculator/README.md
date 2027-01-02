# Calculate influencer rates by platform with n8n

A starter workflow that runs **Influencer Pricing Calculator - Rates by Platform** (`trovevault/influencer-pricing-calculator`) from n8n and returns its results. Connect your own destination to it.

- **Vertical:** E-Commerce Ops, Catalog & Margin
- **Target Personas:** E-Commerce Managers, Merchandising Ops, Pricing Analysts
- **Actor Store Page:** https://apify.com/trovevault/influencer-pricing-calculator?utm_source=n8n-template&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=influencer-pricing-calculator

## How to import
1. Open n8n → **Workflows** → **Import from File** and select the workflow file.
2. In **Run Influencer Pricing Calculator - Rates by Platform**, add a Bearer Auth credential with your Apify API token.
3. Adjust the JSON body in the same node. It starts with a working example. Apify bills each run, so keep limits low at first.
4. Run the workflow, check the output, then connect the next node, such as Slack or Google Sheets.

## Sample Input
```json
{
  "platforms": [
    "instagram",
    "youtube",
    "tiktok",
    "twitter",
    "linkedin",
    "facebook",
    "pinterest",
    "twitch"
  ],
  "followers": 100000,
  "engagementRate": 3,
  "niche": "lifestyle",
  "currency": "USD"
}
```

**Video:** [Which Instagram Topics Get Paid the Most?](https://www.youtube.com/shorts/o8rOP06tYx0)
