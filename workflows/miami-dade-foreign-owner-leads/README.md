# Miami-Dade Foreign & Out-of-State Owner Leads (Apify → Google Sheets)

![Workflow](workflow.png)

Fill in a short form and get a list of Miami condos and homes owned by buyers abroad, out-of-state owners or investors, with full mailing addresses, appended straight to Google Sheets. Built for real-estate investors, wholesalers and direct-mail campaigns in Miami, FL.

## How it works

1. **Lead Search Form.** An n8n form asks for **ZIP codes**, **Lead type**, **Property type**, **Owner name contains**, **Max properties**.
2. **Scrape Miami-Dade County Properties (Apify).** Calls the [Miami-Dade Property Scraper](https://apify.com/umair.log/miami-dade-property-scraper) synchronously. The lead type is turned into the scraper's own filters, so only matching properties come back (one item per property).
3. **Format Leads.** A Code node turns each property into a clean spreadsheet row (including the owner's country) and adds **Years Owned** since the last sale.
4. **Append Leads to Google Sheets.** Writes the leads to your sheet, creating the columns automatically.

### Lead types

- **Foreign owners**
- **Out-of-state owners**
- **Non-owner-occupied homes**

### Output columns

`Folio`, `Property Address`, `City`, `ZIP`, `Owner Name`, `Care Of`, `Mailing Address`, `Mailing City`, `Mailing State`, `Mailing ZIP`, `Mailing Country`, `Foreign Owner`, `Out of State Owner`, `Land Use`, `Beds`, `Baths`, `Living Area (sqft)`, `Year Built`, `Assessed Value`, `Last Sale Date`, `Last Sale Price`, `Years Owned`

## Setup

1. Import [`workflow.json`](workflow.json) into n8n.
2. **Apify credential.** In the *Scrape Miami-Dade County Properties* node, create a **Header Auth** credential:
   - Name: `Authorization`
   - Value: `Bearer <YOUR_APIFY_TOKEN>` (Apify Console → Settings → API & Integrations)
3. **Google Sheets.** In the last node, connect your Google account, pick a spreadsheet and set the sheet name (default `Sheet1`).
4. Activate the workflow and open the form's production URL.

## Cost

The scraper is pay-per-result, **$2.40 per 1,000 properties**. A 200-property search costs about $0.48. The workflow itself has no other paid steps.

## Customize

- Add `"soldAfter": "2025-01-01"` to the body to target recent buyers.
- Use `"cities": ["MIAMI BEACH"]` instead of ZIP codes to search a whole city.
- Replace the form with a **Schedule Trigger** to refresh a list of ZIPs every week.
- See all scraper filters on the [Actor page](https://apify.com/umair.log/miami-dade-property-scraper).
