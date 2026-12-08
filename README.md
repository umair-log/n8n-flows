# n8n Flows

Ready-to-import [n8n](https://n8n.io) workflows. Each folder in [`workflows/`](workflows) has the workflow JSON, a picture of the flow and a short setup guide.

## Workflows

| Workflow | What it does | Apps |
|---|---|---|
| [Cook County Absentee Owner Leads](workflows/cook-county-absentee-owner-leads) | Turns a Chicago-area ZIP code into a Google Sheet of absentee-owned properties with owner mailing addresses, assessed values and last sale | Form, Apify, Code, Google Sheets |

## How to import

1. Open the workflow folder and download `workflow.json`.
2. In n8n: **Workflows → Import from File** (or paste the JSON onto the canvas).
3. Follow the setup steps in that workflow's README (credentials etc.).
