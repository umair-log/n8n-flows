# Philadelphia Distressed Property Leads (Apify → Google Sheets)

![Workflow](workflow.png)

Fill in a short form and get a list of vacant or structurally compromised Philadelphia rowhomes (rated by the city's Office of Property Assessment), likely rentals or out-of-state owned homes, appended straight to Google Sheets. Built for real-estate investors, wholesalers and direct-mail campaigns in Philadelphia, PA.

## How it works

1. **Lead Search Form.** An n8n form asks for **ZIP codes**, **Lead type**, **Property type**, **Owner name contains**, **Max properties**.
2. **Scrape Philadelphia Properties (Apify).** Calls the [Philadelphia Property Scraper](https://apify.com/umair.log/philadelphia-property-scraper) synchronously. The lead type is turned into the scraper's own filters, so only matching properties come back (one item per property).
3. **Format Leads.** A Code node turns each property into a clean spreadsheet row with the city's condition note and **Years Owned** since the last sale.
4. **Append Leads to Google Sheets.** Writes the leads to your sheet, creating the columns automatically.

### Lead types

- **Vacant / distressed properties**
- **Rentals (no homestead exemption)**
- **Out-of-state owners**

### Output columns

`OPA Account`, `Property Address`, `ZIP`, `Owner Name`, `Mailing Address`, `Mailing City`, `Mailing State`, `Mailing ZIP`, `Owner Occupied`, `Out of State Owner`, `Category`, `Distressed`, `Condition Note`, `Bedrooms`, `Living Area (sqft)`, `Year Built`, `Market Value`, `Last Sale Date`, `Last Sale Price`, `Years Owned`, `Property Link`

## Setup

1. Import [`workflow.json`](workflow.json) into n8n.
2. **Apify credential.** In the *Scrape Philadelphia Properties* node, create a **Header Auth** credential:
   - Name: `Authorization`
   - Value: `Bearer <YOUR_APIFY_TOKEN>` (Apify Console → Settings → API & Integrations)
3. **Google Sheets.** In the last node, connect your Google account, pick a spreadsheet and set the sheet name (default `Sheet1`).
4. Activate the workflow and open the form's production URL.

## Cost

The scraper is pay-per-result, **$2.00 per 1,000 properties**. A 200-property search costs about $0.40. The workflow itself has no other paid steps.

## Customize

- Add `"absenteeOwnersOnly": true` to the body to keep only owners who live elsewhere.
- Add `"maxMarketValue": 150000` to the body to focus on cheaper properties.
- Replace the form with a **Schedule Trigger** to refresh a list of ZIPs every week.
- See all scraper filters on the [Actor page](https://apify.com/umair.log/philadelphia-property-scraper).
