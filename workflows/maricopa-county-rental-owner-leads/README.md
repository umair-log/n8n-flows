# Maricopa County Rental Property Owner Leads (Apify → Google Sheets)

![Workflow](workflow.png)

Fill in a short form and get a list of Phoenix-area rental owners (Arizona legal class 4), out-of-state landlords or long-term owners with built-in equity, appended straight to Google Sheets. Built for real-estate investors, wholesalers and direct-mail campaigns in Phoenix, AZ.

## How it works

1. **Lead Search Form.** An n8n form asks for **ZIP codes**, **Lead type**, **Property type**, **Owner name contains**, **Max properties**.
2. **Scrape Maricopa County Properties (Apify).** Calls the [Maricopa County Property Scraper](https://apify.com/umair.log/maricopa-county-property-scraper) synchronously. The lead type is turned into the scraper's own filters, so only matching properties come back (one item per property).
3. **Format Leads.** A Code node turns each property into a clean spreadsheet row and adds **Years Owned** since the last sale.
4. **Append Leads to Google Sheets.** Writes the leads to your sheet, creating the columns automatically.

### Lead types

- **Rentals (Arizona rental class)**
- **Out-of-state owners**
- **Long-term owners (15+ years)**

### Output columns

`Parcel`, `Property Address`, `City`, `ZIP`, `Owner Name`, `Mailing Address`, `Mailing City`, `Mailing State`, `Mailing ZIP`, `Out of State Owner`, `Occupancy`, `Property Type`, `Year Built`, `Living Area (sqft)`, `Full Cash Value`, `Last Sale Date`, `Last Sale Price`, `Years Owned`, `Assessor Link`

## Setup

1. Import [`workflow.json`](workflow.json) into n8n.
2. **Apify credential.** In the *Scrape Maricopa County Properties* node, create a **Header Auth** credential:
   - Name: `Authorization`
   - Value: `Bearer <YOUR_APIFY_TOKEN>` (Apify Console → Settings → API & Integrations)
3. **Google Sheets.** In the last node, connect your Google account, pick a spreadsheet and set the sheet name (default `Sheet1`).
4. Activate the workflow and open the form's production URL.

## Cost

The scraper is pay-per-result, **$1.80 per 1,000 properties**. A 200-property search costs about $0.36. The workflow itself has no other paid steps.

## Customize

- Add `"absenteeOwnersOnly": true` to the body to require a different mailing ZIP too.
- Use `"city": "SCOTTSDALE"` instead of ZIP codes to search a whole city.
- Replace the form with a **Schedule Trigger** to refresh a list of ZIPs every week.
- See all scraper filters on the [Actor page](https://apify.com/umair.log/maricopa-county-property-scraper).
