# Classify search intent from Google results with n8n

A starter workflow that runs **SERP Intent Extractor - Search Intent Classifier** (`trovevault/ai-serp-intent-extractor---search-intent-classifier`) from n8n and returns its results. Connect your own destination to it.

- **Vertical:** Sales Ops & Revenue Intelligence
- **Target Personas:** RevOps Engineers, SDR/BDR Leads, Growth Marketers
- **Actor Store Page:** https://apify.com/trovevault/ai-serp-intent-extractor---search-intent-classifier?utm_source=n8n-template&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=ai-serp-intent-extractor---search-intent-classifier

## How to import
1. Open n8n → **Workflows** → **Import from File** and select the workflow file.
2. In **Run SERP Intent Extractor - Search Intent Classifier**, add a Bearer Auth credential with your Apify API token.
3. Adjust the JSON body in the same node. It starts with a working example. Apify bills each run, so keep limits low at first.
4. Run the workflow, check the output, then connect the next node, such as Slack or Google Sheets.

## Sample Input
```json
{
  "keywords": [
    "best robot vacuum cleaner",
    "how to clean carpet",
    "buy dyson v15",
    "coffee shops near me"
  ]
}
```

**Video:** [What Does a Google Search Really Mean?](https://www.youtube.com/shorts/huaV9qC69NY)
