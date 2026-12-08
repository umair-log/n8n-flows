# Cook County Absentee Owner Leads (Apify → Google Sheets)

![Workflow](workflow.png)

Enter a ZIP code in Cook County, Illinois (Chicago, Evanston, Cicero and more). The workflow pulls every property in that ZIP, keeps the **absentee-owned** ones (the owner's mailing address is somewhere else) and appends them to Google Sheets. The result is a ready-to-use list for real-estate investors, wholesalers and direct-mail campaigns.

## How it works

1. **Lead Search Form.** An n8n form asks for the ZIP code, an optional owner-name filter (e.g. `LLC`) and the max number of properties.
2. **Scrape Cook County Properties (Apify).** Calls the [Cook County Property Records Scraper](https://apify.com/umair.log/cook-county-property-scraper) synchronously and gets one item per property: owner, mailing address, assessed values and last sale.
3. **Find Absentee Owners.** A Code node keeps properties whose owner mailing address has a different house number or ZIP. It also flags out-of-state owners and estimates market value for residential properties (Cook County assesses residential at 10% of market value).
4. **Append Leads to Google Sheets.** Writes the leads to your sheet, creating the columns automatically.

### Output columns

`PIN`, `Property Address`, `City`, `ZIP`, `Owner Name`, `Mailing Address`, `Mailing City`, `Mailing State`, `Mailing ZIP`, `Out of State Owner`, `Property Class`, `Assessed Value`, `Est. Market Value`, `Last Sale Date`, `Last Sale Price`, `Assessor Link`

In a test on ZIP `60614` (Lincoln Park), 1,000 properties produced 491 absentee-owner leads, 276 of them out-of-state.

## Setup

1. Import [`workflow.json`](workflow.json) into n8n.
2. **Apify credential.** In the *Scrape Cook County Properties* node, create a **Header Auth** credential:
   - Name: `Authorization`
   - Value: `Bearer <YOUR_APIFY_TOKEN>` (Apify Console → Settings → API & Integrations)
3. **Google Sheets.** In the last node, connect your Google account, pick a spreadsheet and set the sheet name (default `Sheet1`).
4. Activate the workflow and open the form's production URL.

## Cost

The scraper is pay-per-result, **$1.50 per 1,000 properties**. A 200-property ZIP search costs about $0.30. The workflow itself has no other paid steps.

## Customize

- Remove the absentee filter (`if (!isAbsentee) continue;` in the Code node) to export every property.
- Set `includeCharacteristics: true` in the HTTP node body to add year built, sqft, beds and baths.
- Replace the form with a **Schedule Trigger** to refresh a list of ZIPs every week.
