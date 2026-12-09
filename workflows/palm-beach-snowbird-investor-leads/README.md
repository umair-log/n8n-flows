# Palm Beach County Snowbird & Investor Owner Leads (Apify → Google Sheets)

![Workflow](workflow.png)

Fill in a short form and get a list of Boca Raton / Palm Beach second homes and rentals, snowbird owners, or long-time homestead owners with lots of equity, appended straight to Google Sheets. Built for real-estate investors, wholesalers and direct-mail campaigns in Boca Raton, FL.

## How it works

1. **Lead Search Form.** An n8n form asks for **Cities**, **Lead type**, **Property type**, **Owner name contains**, **Max properties**.
2. **Scrape Palm Beach County Properties (Apify).** Calls the [Palm Beach County Property Scraper](https://apify.com/umair.log/palm-beach-property-scraper) synchronously. The lead type is turned into the scraper's own filters, so only matching properties come back (one item per property).
3. **Format Leads.** A Code node turns each property into a clean spreadsheet row (including the owner's country for Canadian owners) and adds **Years Owned** since the last sale.
4. **Append Leads to Google Sheets.** Writes the leads to your sheet, creating the columns automatically.

### Lead types

- **Non-owner-occupied homes**
- **Out-of-state owners**
- **Foreign (mostly Canadian) owners**
- **Long-time homestead owners (20+ years)**

### Output columns

`PCN`, `Property Address`, `City`, `Subdivision`, `Owner Name`, `Owner Name 2`, `Mailing Address`, `Mailing City`, `Mailing State`, `Mailing ZIP`, `Mailing Country`, `Homestead`, `Out of State Owner`, `Foreign Owner`, `Property Use`, `Market Value`, `Taxable Value`, `Last Sale Date`, `Last Sale Price`, `Years Owned`, `Appraiser Link`

## Setup

1. Import [`workflow.json`](workflow.json) into n8n.
2. **Apify credential.** In the *Scrape Palm Beach County Properties* node, create a **Header Auth** credential:
   - Name: `Authorization`
   - Value: `Bearer <YOUR_APIFY_TOKEN>` (Apify Console → Settings → API & Integrations)
3. **Google Sheets.** In the last node, connect your Google account, pick a spreadsheet and set the sheet name (default `Sheet1`).
4. Activate the workflow and open the form's production URL.

## Cost

The scraper is pay-per-result, **$2.30 per 1,000 properties**. A 200-property search costs about $0.46. The workflow itself has no other paid steps.

## Customize

- Add `"minMarketValue": 500000` to the body to focus on higher-value homes.
- Add `"subdivision": "BOCA WEST"` to the body to target one community.
- Replace the form with a **Schedule Trigger** to refresh the list every week.
- See all scraper filters on the [Actor page](https://apify.com/umair.log/palm-beach-property-scraper).
