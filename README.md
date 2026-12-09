# n8n Flows

Ready-to-import [n8n](https://n8n.io) workflows. Each folder in [`workflows/`](workflows) has the workflow JSON, a picture of the flow and a short setup guide.

## Workflows

| Workflow | What it does | Apps |
|---|---|---|
| [Cook County Absentee Owner Leads](workflows/cook-county-absentee-owner-leads) | Turns a Chicago-area ZIP code into a Google Sheet of absentee-owned properties with owner mailing addresses, assessed values and last sale | Form, Apify, Code, Google Sheets |
| [Harris County Absentee Owner Leads](workflows/harris-county-absentee-owner-leads) | Turns Houston-area ZIP codes into a Google Sheet of absentee or out-of-state owned properties with mailing addresses, market value and years owned | Form, Apify, Code, Google Sheets |
| [Maricopa County Rental Property Owner Leads](workflows/maricopa-county-rental-owner-leads) | Phoenix-area rentals (Arizona rental class), out-of-state owners or 15+ year owners, with mailing addresses, value and last sale | Form, Apify, Code, Google Sheets |
| [Philadelphia Distressed Property Leads](workflows/philadelphia-distressed-property-leads) | Vacant / sealed Philadelphia properties, likely rentals or out-of-state owned homes, with owner mailing address and condition | Form, Apify, Code, Google Sheets |
| [Detroit Absentee Landlord Leads](workflows/detroit-absentee-landlord-leads) | Detroit landlords (no principal residence exemption), absentee or out-of-state owners of taxable residential parcels | Form, Apify, Code, Google Sheets |
| [Baltimore Vacant Property Leads](workflows/baltimore-vacant-property-leads) | Privately owned Baltimore vacant buildings (city vacant notice), vacant lots or rentals, with owner mailing address | Form, Apify, Code, Google Sheets |
| [Miami-Dade Foreign & Out-of-State Owner Leads](workflows/miami-dade-foreign-owner-leads) | Miami condos and homes owned by foreign or out-of-state owners or investors, with full mailing address and country | Form, Apify, Code, Google Sheets |
| [Palm Beach County Snowbird & Investor Owner Leads](workflows/palm-beach-snowbird-investor-leads) | Boca Raton / Palm Beach second homes, out-of-state and Canadian owners, or long-time homestead owners | Form, Apify, Code, Google Sheets |

## How to import

1. Open the workflow folder and download `workflow.json`.
2. In n8n: **Workflows → Import from File** (or paste the JSON onto the canvas).
3. Follow the setup steps in that workflow's README (credentials etc.).
