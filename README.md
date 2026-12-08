# Adapty Subscription Localizer

**Live: https://hansy.github.io/adapty-subscription-localizer/**

Convert US subscription prices into local prices for 64 countries, based on what App Store users in each country actually pay.

Edit the US row and every country's weekly, monthly and annual price updates. Filter by country or region, sort by how far each country sits from the US, round to .99, and copy the table as CSV.

The interface is available in English, Spanish, Portuguese, French, German, Italian, Japanese, Korean, Simplified Chinese and Russian. Country names, prices and percentages are formatted for the chosen language.

## Data

From the [Adapty Pricing Index](https://uploads.adapty.io/adapty_pricing_index.pdf) (September 2025) by [Adapty](https://adapty.io):

- Anonymized App Store subscription transactions (new purchases and renewals) from 11,000+ apps and $1.9B in revenue, 2024–25.
- Gross end-user prices, including VAT and Apple's commission, converted to USD at the exchange rate on the day of purchase.
- Transaction-weighted median price per country and plan. Index = country median ÷ US median ($6.99 weekly, $12.99 monthly, $39.99 annual).

The report publishes its figures only as chart labels; they were transcribed into [`data/adapty-pricing-index.csv`](data/adapty-pricing-index.csv). Where the report's percentage chart and price chart disagree (Japan monthly: −57% vs $6.68), the price chart is used.

All prices are in USD. To set App Store prices, pick the local-currency price point closest to each converted amount.

## Run it

It's a single static file: open `index.html` in a browser. It loads Tailwind CSS and Alpine.js from public CDNs.

---

Built by [@laxbrownie](https://x.com/laxbrownie). Not affiliated with Adapty.
