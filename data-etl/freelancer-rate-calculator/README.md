# Calculate freelance hourly, daily, and retainer rates with n8n

A starter workflow that runs **Freelancer Rate Calculator - Hourly, Daily & Retainer** (`trovevault/freelancer-rate-calculator`) from n8n and returns its results. Connect your own destination to it.

- **Vertical:** Data Validation & Stateless ETL
- **Target Personas:** Data Engineers, Backend Developers, Automation Architects
- **Actor Store Page:** https://apify.com/trovevault/freelancer-rate-calculator?utm_source=n8n-template&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=freelancer-rate-calculator

## How to import
1. Open n8n → **Workflows** → **Import from File** and select the workflow file.
2. In **Run Freelancer Rate Calculator - Hourly, Daily & Retainer**, add a Bearer Auth credential with your Apify API token.
3. Adjust the JSON body in the same node. It starts with a working example. Apify bills each run, so keep limits low at first.
4. Run the workflow, check the output, then connect the next node, such as Slack or Google Sheets.

## Sample Input
```json
{
  "desiredAnnualIncome": 60000,
  "countries": [
    "United States"
  ],
  "billingModels": [
    "Hourly",
    "Daily (8h)",
    "Weekly",
    "Monthly Retainer",
    "Project Minimum (5 days)"
  ],
  "currency": "USD",
  "weeklyWorkingHours": 40,
  "billableTimePercent": 65,
  "annualVacationDays": 20,
  "annualOverheadCosts": 5000,
  "desiredProfitMargin": 15
}
```

**Video:** [Ask Your AI Assistant for More Days Off](https://www.youtube.com/shorts/cjLHUgrflp0)
