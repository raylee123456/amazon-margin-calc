# Amazon Margin Calc

A free, static margin calculator for online sellers, published with GitHub Pages at
<https://raylee123456.github.io/amazon-margin-calc/>.

The calculator runs entirely in the browser: no build step, no server, no dependencies,
no analytics. It models Amazon referral and fulfillment fees for the US marketplace and
compares the same product across Amazon FBA, Amazon FBM, Shopify, Etsy and eBay.

## What is in here

```
index.html                     Calculator (platform presets, copy summary, product comparison)
404.html                       Not-found page (GitHub Pages serves this automatically)
about.html                     Methodology, fee sources, independence
contact.html                   How to report a fee change or an error
privacy.html                   Privacy policy (localStorage, no tracking, ad disclosure)
robots.txt                     Crawl rules + sitemap reference
sitemap.xml                    All indexable URLs
assets/style.css               Shared design tokens, navigation, article styles
guides/index.html              Guide hub
guides/*.html                  Ten seller guides (fees, margins, pricing, accounting)
```

## Features

- **Forward mode** — price to net profit, margin, ROI and break-even ACoS.
- **Reverse mode** — target profit to the selling price that delivers it (respects the
  $0.30 referral minimum, rounds up to the cent).
- **Platform presets** — Amazon FBA/FBM (referral rate by category), Shopify (2.9% + $0.30),
  Etsy (9.5% + $0.45), eBay (13.6% + $0.40). Every preset is editable.
- **Platform comparison** — the same product priced across all five channels at once.
- **Copy summary** — a plain-text breakdown to the clipboard.
- **Product comparison table** — save products to a table kept in `localStorage`.

## Fee sources

- Amazon US selling fees: <https://sell.amazon.com/pricing>
- Etsy fee basics: <https://help.etsy.com/hc/en-us/articles/360035902374-Etsy-Fee-Basics>
- eBay selling fees: <https://www.ebay.com/sellercenter/selling/fees>
- Shopify pricing: <https://www.shopify.com/pricing>

All figures were checked on **21 December 2026**. Amazon changed US fulfillment fees on
15 January 2026, added a 3.5% fuel and logistics surcharge from 17 April 2026, and applies
2026 holiday peak rates from 15 October 2026 to 14 January 2027.

Amazon announced its 2027 US fee update on **5 November 2026**:

- From **15 January 2027**: new US FBA fulfillment rate card (average +$0.19 per unit,
  3.5% fuel and logistics surcharge unchanged; small standard $10–$50 +$0.40, large standard
  $10–$50 +$0.12), bulky/oversize tiers restructured (4 bulky, 6 oversize), Low-Price FBA
  narrowed for five fee categories, standard-size inbound regions 3 → 2, new promotion fees.
- From **1 February 2027**: storage utilization surcharge eliminated; aged inventory
  surcharge merged with monthly storage into one age-based unified monthly storage fee
  (standard size off-peak: $0.78 up to 180 days, $2.78 at 181–270 days, $6.68 at 271–365
  days); low-inventory-level fee test uses 28 days before and after the assessment date.
- From **1 March 2027**: AWD storage fees become age-based.
- Referral fees for existing categories are unchanged; 3D Printers has its own rate
  (12% up to $200, 5% above) from 5 November 2026, and Amazon Renewed gets a promotional
  10% rate through 18 October 2027.

When fees change, update:

- the referral fee table in `guides/how-amazon-referral-fees-work.html`
- the preset rates in `CHANNELS` inside `index.html`
- the fee-change timeline in `guides/fba-fee-changes-2026.html`
- the storage tables in `guides/hidden-storage-return-fees.html`
- the settlement line list in `guides/settlement-report-fees.html`
- the checked date in `about.html`, `guides/index.html`, the calculator and `sitemap.xml`

Next scheduled check: January 2027, when the 2027 rate card and unified storage fee take effect.

## Local preview

```bash
python3 -m http.server 8000
# then open http://localhost:8000/
```

## Deployment

Static hosting on GitHub Pages from the `main` branch, root folder. Push to `main`; no
build step is required.

## Advertising

The site carries no ad code. Each page has an HTML comment marking where a Google AdSense
verification script and ad units would go once a publisher ID exists. The privacy policy
already contains the disclosure text that applies if advertising is enabled.

## Licence and disclaimer

Original text and code in this repository are provided for use with this site. Amazon,
Fulfillment by Amazon, Shopify, Etsy and eBay are trademarks of their respective owners;
this project is independent and not affiliated with or endorsed by any of them. Fee
figures are estimates — confirm current fees in each platform's seller dashboard before
making purchasing or pricing decisions. Nothing here is financial, tax or legal advice.
