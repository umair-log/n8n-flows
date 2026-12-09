# Detroit Absentee Landlord Leads (Apify → Google Sheets)

![Workflow](workflow.png)

Fill in a short form and get a list of Detroit landlords: taxable residential parcels without a Principal Residence Exemption, or owned from out of state, appended straight to Google Sheets. Built for real-estate investors, wholesalers and direct-mail campaigns in Detroit, MI.

## How it works

1. **Lead Search Form.** An n8n form asks for **ZIP codes**, **Neighborhood**, **Lead type**, **Owner name contains**, **Max properties**.
2. **Scrape Detroit Properties (Apify).** Calls the [Detroit Property Scraper](https://apify.com/umair.log/detroit-property-scraper) synchronously. The lead type is turned into the scraper's own filters, so only matching properties come back (one item per property).
3. **Format Leads.** A Code node turns each parcel into a clean spreadsheet row and adds **Years Owned** since the last sale.
4. **Append Leads to Google Sheets.** Writes the leads to your sheet, creating the columns automatically.

### Lead types

- **Rentals (no principal residence exemption)**
- **Out-of-state owners**
- **Absentee owners**

### Output columns

`Parcel`, `Property Address`, `ZIP`, `Neighborhood`, `Owner Name`, `Mailing Address`, `Mailing City`, `Mailing State`, `Mailing ZIP`, `Owner Occupied`, `Out of State Owner`, `Use`, `Year Built`, `Living Area (sqft)`, `Est. Market Value`, `Last Sale Date`, `Last Sale Price`, `Years Owned`, `Tax Status`

## Setup

1. Import [`workflow.json`](workflow.json) into n8n.
2. **Apify credential.** In the *Scrape Detroit Properties* node, create a **Header Auth** credential:
   - Name: `Authorization`
   - Value: `Bearer <YOUR_APIFY_TOKEN>` (Apify Console → Settings → API & Integrations)
3. **Google Sheets.** In the last node, connect your Google account, pick a spreadsheet and set the sheet name (default `Sheet1`).
4. Activate the workflow and open the form's production URL.

## Cost

The scraper is pay-per-result, **$1.90 per 1,000 properties**. A 200-property search costs about $0.38. The workflow itself has no other paid steps.

## Customize

- Remove `"taxableOnly": true` to include Land Bank and other tax-exempt parcels.
- Change `"propertyTypes"` to `["VACANT_RESIDENTIAL"]` to find vacant lots.
- Replace the form with a **Schedule Trigger** to refresh a list of ZIPs every week.
- See all scraper filters on the [Actor page](https://apify.com/umair.log/detroit-property-scraper).
