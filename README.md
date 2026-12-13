**[Tax Delinquent Property Leads](https://apify.com/dz_omar/tax-delinquent-properties-scraper?fpr=smcx63)** finds **properties with unpaid property taxes** in any US state, county, city or ZIP code — the **year taxes went unpaid, amount billed, assessed and market value**, plus **owner names, mailing address, equity and open loans**. Filter by how long the taxes have been overdue.

Perfect for **real estate investors**, **wholesalers**, **tax-lien and deed buyers** and **direct-mail marketers** who target owners behind on property taxes.

## What does Tax Delinquent Property Leads do?

- **Tax delinquency filter** — only properties with unpaid taxes going back to the year you choose.
- **The numbers** — tax billed, tax year, assessed value, market value and the delinquent year.
- **The owner** — names and type, mailing address, years owned and portfolio.
- **Equity and loans** — estimated value and equity, open loans with balance and rate.
- **Combine with other signals** — absentee owners, high equity, long ownership, property type, value range.
- **Only new leads** — schedule it and get just the properties that are new or changed.

### What data can you extract from Propwire?

| Category | Fields |
|---|---|
| Tax | tax delinquent year, tax billed and year, assessed value, market value |
| Owner | owner names and type, mailing address, years owned, owner portfolio |
| Property | address, parcel number, coordinates, property type, bedrooms, size, year built |
| Value & loans | estimated value and equity, open loans, total balance, combined loan-to-value, first loan details |
| Sale | last sale date and price |

Each result has three parts: `search` and `details` are Propwire's own objects, exactly as returned (original keys and nesting, nothing dropped, renamed or corrected), and `_meta` is what this Actor adds — typed, flat fields read from them (owner, mailing address, loans, foreclosure, tax, listing agent…), data-quality notes, and the source and time. Fields a property does not have are `null`, never invented.

### Why use Tax Delinquent Property Leads on Apify?

Running it on Apify gives you **API access**, **scheduling**, **monitoring**, **integrations** (Make, Zapier, n8n, Google Sheets, webhooks) and **proxy rotation** without managing any infrastructure. A 100-result run costs about **$0.13** on the FREE plan.

## How to scrape Propwire

1. Open Tax Delinquent Property Leads in Apify Console.
2. Pick a **state**, **county**, **city** or **ZIP code**.
3. Set **Taxes unpaid since (year)** and any other filter (start small: **Maximum results** `25`).
4. Click **Start** and wait for the run to finish.
5. Download the results as JSON, CSV or Excel, or fetch them over the API.

## How much does it cost to scrape Propwire?

Pay only for what you get. Prices per event by Apify plan:

| Event | FREE | BRONZE | SILVER | GOLD+ |
|---|---|---|---|---|
| Tax delinquent lead | $0.0013 | $0.00115 | $0.00105 | $0.00095 |
| Run start (per GB of memory) | $0.002 | $0.002 | $0.0015 | $0.0015 |

- **1,000 tax delinquent properties** cost about **$1.30** on FREE and **$0.95** on GOLD (plus the start fee).
- With **only new or changed** turned on, unchanged properties are neither returned nor billed.
- Inputs that cannot be run (a bad link, an address that matches nothing) are never charged. Set **Max cost per run** to cap spending; the Actor stops at the cap and delivers only what was charged.
- Test with `maxItems: 10` first.

## Input and output examples

### Input

```json
{
    "states": [
        "TX"
    ],
    "taxDelinquentSince": 2022,
    "propertyTypes": [
        "sfr"
    ],
    "minEquityPercent": 50,
    "maxItems": 25
}
```

| Input | What it does |
|---|---|
| `taxDelinquentSince` | Earliest year with unpaid taxes. A lower year means longer overdue. |
| `minEquityPercent`, `minYearsOwned`, `leadTypes` | Combine delinquency with equity, ownership length or lead types such as absentee owner. |

### Output

A real result, `_meta` only (`search` and `details` hold Propwire's own objects and are not repeated here):

```json
{
    "_meta": {
        "property_id": "308669",
        "url": "https://propwire.com/realestate/2640-Lakeland-Dr/308669/property-details",
        "address": "2640 Lakeland Dr, Dallas, TX, 75228",
        "property_type": "SFR",
        "estimated_value": 364711,
        "estimated_equity": 216824,
        "estimated_equity_percent": 59,
        "lead_types": [
            "absentee_owner",
            "flipped_property",
            "mls_active",
            "tired_landlord"
        ],
        "owner_names": [
            "Purchasing Fund 2021-1 Llc"
        ],
        "owner_types": [
            "COMPANY"
        ],
        "owner_mailing_address": "1007 S Congress Ave, Austin, TX 78704",
        "owner_mailing_differs": true,
        "absentee_owner": true,
        "ownership_years": 22,
        "portfolio_properties_owned": 46,
        "loans_active": 1,
        "loans_total_balance": 122559.32,
        "combined_ltv_percent": 33.6,
        "first_loan_lender": "HOUSEMAX FNDG LLC",
        "first_loan_rate": 6.3,
        "last_sold_date": "2026-04-17",
        "last_sold_price": 361100,
        "tax_billed_amount": 6234.7,
        "tax_delinquent_year": 2025,
        "tax_assessed_value": 410020,
        "tax_market_value": 410020,
        "tax_year": 2025,
        "detail_status": "ok",
        "data_notes": [
            "owner_portfolio_details.properties_purchased_last_6_months is a placeholder in the source (\"NEED TO MAP\"), not a value",
            "owner_portfolio_details.properties_purchased_last_12_months is a placeholder in the source (\"NEED TO MAP\"), not a value"
        ],
        "scraped_at": "2026-12-13T12:09:27.275Z",
        "source": "tax_delinquent_properties_scraper"
    }
}
```

## Other Actors you might need


<!-- RECOMMENDED:START (generated by apify-actor-forge/tools/recommend.py; edits inside are overwritten) -->

| Actor | What it adds |
|---|---|
| **[Realtor.com Scraper](https://apify.com/dz_omar/realtor-scraper?fpr=smcx63)** | Sold, Rentals & Risk Data |
| **[Zillow Scraper](https://apify.com/dz_omar/zillow-scraper?fpr=smcx63)** | No Result Cap, Full Photos & Zestimates |
| **[Crexi Scraper](https://apify.com/dz_omar/crexi-scraper?fpr=smcx63)** | Cap Rate, NOI, OM Status & Broker Emails |
| **[Keller Williams Scraper](https://apify.com/dz_omar/kw-scraper?fpr=smcx63)** | kw.com Sale, Rent & Sold Listings |
| **[Rent.com Scraper](https://apify.com/dz_omar/rent-com-scraper?fpr=smcx63)** | Floor Plans, Photos & Availability |

<!-- RECOMMENDED:END -->

## Frequently asked questions

### Is it legal to scrape Propwire?

The Actor collects publicly available property-record and listing data. Laws and Propwire's terms of use vary by country and use, and owner names and addresses are personal data in some jurisdictions — check your obligations before you contact owners or build a database. This is not legal advice.

### What does "tax delinquent since" mean?

The earliest year for which the property's taxes are recorded as unpaid. Setting 2022 returns properties delinquent since 2022 or later.

### Does it include the amount owed?

It includes the tax **billed** (`tax_billed_amount`, with its tax year) and the delinquent year. The total owed with penalties is set by the county and is not part of the record.

### Is this the same as a tax lien list?

No. These are properties with unpaid taxes on record. Tax-lien certificates are a separate county process and are not included.

### Do I need a Propwire account?

No. Everything is collected without a Propwire login, cookies or API key — just tell the Actor what to look for.

### Does it return phone numbers or emails for property owners?

No. Owner contact data from skip tracing is not part of what this Actor collects. You get owner names and types, the **mailing address** and the owner's whole portfolio, which is what direct mail and list-matching need. Listing agents' business phone and email are included on actively listed properties, as the listing publishes them.

### How many leads can one run return?

Propwire shows at most 9,999 properties per search, and the Actor reads bigger searches in estimated-value bands. Every lead is a full property record (one more read from Propwire), so records are the slow part: in testing on Apify (December 2026), **1,000 leads across all of Florida took about 2.5 minutes**. With the default 1-hour run timeout, that is well over 10,000 leads per run; raise the timeout in the run options for more. A run stops shortly before its timeout and keeps everything it delivered, and you pay only for the leads delivered. For a big market, you can also run one county or ZIP code at a time.

### Why did my run return fewer results than I asked for?

The search had fewer matches, a filter removed some, a result was already delivered by another of your areas or links, your max cost per run was reached, the run came close to its timeout (it stops a little early so that every charged result is delivered; raise the timeout in the run options for more), or Propwire did not answer part of a very large search ("Finished with gaps" — nothing is charged for that part). The run's status line and log say which, and a run with no results writes a `NO_RESULTS` record that explains why.

### What happens to unmatched addresses or invalid input?

They produce a guidance row that says what was wrong. Nothing is charged for input that could not be run.

### What if Propwire changes its data?

`search` and `details` are passed through exactly as Propwire returns them, so new or renamed fields appear under Propwire's own names — nothing silently turns empty. Source values that are placeholders rather than data (Propwire sends the text `NEED TO MAP` in some portfolio fields) are left untouched and listed in `_meta.data_notes`.

### Can I use it in Make, Zapier, n8n or my own code?

Yes — through Apify's integrations, the Apify API and the client libraries for JavaScript and Python.

### What happens if a run is interrupted?

It saves progress and resumes where it left off, without delivering or charging the same result twice.

## Support

- 🌐 **Website:** [flowextractapi.com](https://flowextractapi.com)
- 📧 **Email:** [support@flowextractapi.com](mailto:support@flowextractapi.com)
- 💬 **GitHub:** [FlowExtractAPI](https://github.com/FlowExtractAPI)
- 💼 **LinkedIn:** [flowextract-api](https://www.linkedin.com/in/flowextract-api/)
- 🐦 **X (Twitter):** [@FlowExtractAPI](https://x.com/FlowExtractAPI)
- 📱 **Facebook:** [flowextractapi](https://www.facebook.com/flowextractapi)
- 🎵 **TikTok:** [@flowextractapi](https://www.tiktok.com/@flowextractapi)

## Legal & compliance

- **Public data only** — processes publicly available property records and listing data.
- **Rate limiting** — respects source-service limits and terms of use.
- **Data protection** — owner names and mailing addresses are public-record data about property owners; you are responsible for using them lawfully (for example under CCPA, GDPR, TCPA and CAN-SPAM, and your local do-not-mail rules).
- **Commercial use** — suitable for business intelligence and research.
- No affiliation with or endorsement by Propwire is implied.

---

*Tax Delinquent Property Leads — by FlowExtract API. Turn any website into structured data.*
