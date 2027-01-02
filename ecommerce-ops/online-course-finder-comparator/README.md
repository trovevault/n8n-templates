# Compare Coursera and Skillshare courses by topic with n8n

A starter workflow that runs **Online Course Finder & Comparator** (`trovevault/online-course-finder-comparator`) from n8n and returns its results. Connect your own destination to it.

- **Vertical:** E-Commerce Ops, Catalog & Margin
- **Target Personas:** E-Commerce Managers, Merchandising Ops, Pricing Analysts
- **Actor Store Page:** https://apify.com/trovevault/online-course-finder-comparator?utm_source=n8n-template&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=online-course-finder-comparator

## How to import
1. Open n8n → **Workflows** → **Import from File** and select the workflow file.
2. In **Run Online Course Finder & Comparator**, add a Bearer Auth credential with your Apify API token.
3. Adjust the JSON body in the same node. It starts with a working example. Apify bills each run, so keep limits low at first.
4. Run the workflow, check the output, then connect the next node, such as Slack or Google Sheets.

## Sample Input
```json
{
  "topic": "AI agents",
  "learnerGoal": "Learn to build practical AI agent workflows for business automation",
  "platforms": [
    "coursera",
    "skillshare"
  ],
  "mustHaveCriteria": [
    "hands-on projects"
  ],
  "maxCoursesPerPlatform": 5
}
```
