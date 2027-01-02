# Track movie box office revenue with n8n

A starter workflow that runs **Movie Box Office Tracker** (`trovevault/movie-box-office-tracker`) from n8n and returns its results. Connect your own destination to it.

- **Vertical:** Specialized Scrapers & Market Intelligence
- **Target Personas:** Market Researchers, E-Commerce Analysts, Growth Teams
- **Actor Store Page:** https://apify.com/trovevault/movie-box-office-tracker?utm_source=n8n-template&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=movie-box-office-tracker

## How to import
1. Open n8n → **Workflows** → **Import from File** and select the workflow file.
2. In **Run Movie Box Office Tracker**, add a Bearer Auth credential with your Apify API token.
3. Adjust the JSON body in the same node. It starts with a working example. Apify bills each run, so keep limits low at first.
4. Run the workflow, check the output, then connect the next node, such as Slack or Google Sheets.

## Sample Input
```json
{
  "movies": [
    "Interstellar",
    "The Dark Knight",
    "tt0816692"
  ]
}
```

**Video:** [Box Office Numbers for Any List of Films](https://www.youtube.com/shorts/3Rsp8dXFqrw)
