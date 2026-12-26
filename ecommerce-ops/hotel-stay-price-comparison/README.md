# n8n Workflow Template: Hotel & Stay Price Comparison

A starter workflow that runs **Hotel & Stay Price Comparison** (`trovevault/hotel-stay-price-comparison`) from n8n and returns its results. Connect your own destination to it.

- **Vertical:** E-Commerce Ops, Catalog & Margin
- **Target Personas:** E-Commerce Managers, Merchandising Ops, Pricing Analysts
- **Actor Store Page:** https://apify.com/trovevault/hotel-stay-price-comparison?utm_source=n8n-template&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=hotel-stay-price-comparison

## How to import
1. Open n8n → **Workflows** → **Import from File** and select the workflow file.
2. In **Run Hotel & Stay Price Comparison**, add a Bearer Auth credential with your Apify API token.
3. Adjust the JSON body in the same node. It starts with a working example. Apify bills each run, so keep limits low at first.
4. Run the workflow, check the output, then connect the next node, such as Slack or Google Sheets.

## Sample Input
```json
{
  "destination": "Lisbon, Portugal",
  "checkIn": "2026-09-12",
  "checkOut": "2026-09-15",
  "guests": 2,
  "rooms": 1,
  "accommodationTypes": [
    "hotel",
    "aparthotel",
    "guesthouse",
    "short_term_rental"
  ],
  "maxTotalPrice": 1000,
  "requiredAmenities": [],
  "preferredAmenities": [],
  "maxResults": 1
}
```
