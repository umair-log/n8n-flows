# Baltimore Vacant Property Leads (Apify → Google Sheets)

![Workflow](workflow.png)

Fill in a short form and get a list of Baltimore's privately owned vacant buildings (city Vacant Building Notice), vacant lots or likely rentals, with the owner's mailing address, appended straight to Google Sheets. Built for real-estate investors, wholesalers and direct-mail campaigns in Baltimore, MD.

## How it works

1. **Lead Search Form.** An n8n form asks for **ZIP codes**, **Neighborhood**, **Lead type**, **Owner name contains**, **Max properties**.
2. **Scrape Baltimore Properties (Apify).** Calls the [Baltimore Property Scraper](https://apify.com/umair.log/baltimore-property-scraper) synchronously. The lead type is turned into the scraper's own filters, so only matching properties come back (one item per property).
3. **Format Leads.** A Code node turns each property into a clean spreadsheet row and adds **Years Owned** since the last transfer.
4. **Append Leads to Google Sheets.** Writes the leads to your sheet, creating the columns automatically.

### Lead types

- **Vacant buildings (city vacant notice)**
- **Vacant lots**
- **Rentals (no homestead)**

### Output columns

`Block / Lot`, `Property Address`, `ZIP`, `Neighborhood`, `Owner Name`, `Mailing Address`, `Mailing State`, `Mailing ZIP`, `Full Mailing Address`, `Owner Occupied`, `Out of State Owner`, `Vacant Building Notice`, `Vacant Lot`, `Use`, `Year Built`, `Assessed Value`, `Annual Property Tax`, `Last Sale Date`, `Last Sale Price`, `Years Owned`

## Setup

1. Import [`workflow.json`](workflow.json) into n8n.
2. **Apify credential.** In the *Scrape Baltimore Properties* node, create a **Header Auth** credential:
   - Name: `Authorization`
   - Value: `Bearer <YOUR_APIFY_TOKEN>` (Apify Console → Settings → API & Integrations)
3. **Google Sheets.** In the last node, connect your Google account, pick a spreadsheet and set the sheet name (default `Sheet1`).
4. Activate the workflow and open the form's production URL.

## Cost

The scraper is pay-per-result, **$2.45 per 1,000 properties**. A 200-property search costs about $0.49. The workflow itself has no other paid steps.

## Customize

- Add `"outOfStateOwnersOnly": true` to the body to keep only out-of-state owners.
- Add `"propertyTypes": ["RESIDENTIAL"]` to skip commercial buildings.
- Replace the form with a **Schedule Trigger** to refresh a list of ZIPs every week.
- See all scraper filters on the [Actor page](https://apify.com/umair.log/baltimore-property-scraper).
