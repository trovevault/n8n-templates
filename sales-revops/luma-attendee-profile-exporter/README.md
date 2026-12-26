# n8n Workflow Template: Luma Attendee Profile Exporter

A starter workflow that runs **Luma Attendee Profile Exporter** (`trovevault/luma-attendee-profile-exporter`) from n8n and returns its results. Connect your own destination to it.

- **Vertical:** Sales Ops & Revenue Intelligence
- **Target Personas:** RevOps Engineers, SDR/BDR Leads, Growth Marketers
- **Actor Store Page:** https://apify.com/trovevault/luma-attendee-profile-exporter?utm_source=n8n-template&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=luma-attendee-profile-exporter

## How to import
1. Open n8n → **Workflows** → **Import from File** and select the workflow file.
2. In **Run Luma Attendee Profile Exporter**, add a Bearer Auth credential with your Apify API token.
3. Adjust the JSON body in the same node. It starts with a working example. Apify bills each run, so keep limits low at first.
4. Run the workflow, check the output, then connect the next node, such as Slack or Google Sheets.

## Sample Input
```json
{
  "guestStatuses": [
    "approved"
  ],
  "maxGuests": 500
}
```
