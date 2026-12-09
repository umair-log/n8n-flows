# Harris County Absentee Owner Leads (Apify → Google Sheets)

![Workflow](workflow.png)

Fill in a short form and get a list of landlords and investors who own Houston-area homes but live elsewhere, appended straight to Google Sheets. Built for real-estate investors, wholesalers and direct-mail campaigns in Houston, TX.

## How it works

1. **Lead Search Form.** An n8n form asks for **ZIP codes**, **Lead type**, **Property type**, **Owner name contains**, **Max properties**.
2. **Scrape Harris County Properties (Apify).** Calls the [Harris County Property Scraper](https://apify.com/umair.log/harris-county-property-scraper) synchronously. The lead type is turned into the scraper's own filters, so only matching properties come back (one item per property).
3. **Format Leads.** A Code node turns each property into a clean spreadsheet row and adds **Years Owned** (from the date the current owner took title). Long-held absentee properties are often the most motivated sellers.
4. **Append Leads to Google Sheets.** Writes the leads to your sheet, creating the columns automatically.

### Lead types

- **Absentee owners**
- **Out-of-state owners**

### Output columns

`Account`, `Property Address`, `City`, `ZIP`, `Owner Name`, `Owner Name 2`, `Mailing Address`, `Mailing City`, `Mailing State`, `Mailing ZIP`, `Out of State Owner`, `Property Type`, `Market Value`, `Owner Since`, `Years Owned`

## Setup

1. Import [`workflow.json`](workflow.json) into n8n.
2. **Apify credential.** In the *Scrape Harris County Properties* node, create a **Header Auth** credential:
   - Name: `Authorization`
   - Value: `Bearer <YOUR_APIFY_TOKEN>` (Apify Console → Settings → API & Integrations)
3. **Google Sheets.** In the last node, connect your Google account, pick a spreadsheet and set the sheet name (default `Sheet1`).
4. Activate the workflow and open the form's production URL.

## Cost

The scraper is pay-per-result, **$1.70 per 1,000 properties**. A 200-property search costs about $0.34. The workflow itself has no other paid steps.

## Customize

- Set `minMarketValue` / `maxMarketValue` in the HTTP node body to target a price range.
- Add `"ownerSinceAfter": "2024-01-01"` to the body to get recent buyers instead.
- Replace the form with a **Schedule Trigger** to refresh a list of ZIPs every week.
- See all scraper filters on the [Actor page](https://apify.com/umair.log/harris-county-property-scraper).
