# Methodology

How the 2026-10-24 collection was read, matched, excluded and checked. The two articles built on it are [Peptide prices in Canada](https://voltapeptides.com/blog/affordable-peptides-canada) and [Peptide prices in the USA](https://voltapeptides.com/blog/peptide-prices-usa).

**No supplier cost, cost multiple or margin was read or produced.** The dataset answers one question: what a researcher pays for a vial, as listed.

## Collection

153 storefront domains were named for the study. Each was read in up to four passes, in order:

1. The storefront's own catalogue API (a Shopify `products.json` or a WooCommerce Store API), which is the source its pages render from.
2. A retry with a browser-like TLS fingerprint and alternate REST paths, for storefronts that refused the first request.
3. A sitemap-driven read of each product page's structured data (JSON-LD).
4. An HTML product crawl, and finally a real browser for storefronts behind a JavaScript challenge or a bot block.

58 domains still produced no machine-readable price: some have no DNS record, and the rest publish none.

## What counts as one comparable price

A listed price for one lyophilised vial of a named compound at a stated fill. Listings were dropped when they had no identifiable compound, no stated fill, or no price, and when the format was not a vial: capsules and tablets, nasal sprays, pens, topical products, premixed solutions, supplies, merchandise, services, and volume or wholesale-only listings.

## Matching rules

Each of these corrected a wrong figure before it became a rule.

- **"5mg / 10mg / 20mg" on a single compound means a choice, not a sum.** Summing it would invent a 35mg vial, so a price is kept only when it attaches to one fill.
- **A blend may state its parts and its total.** If one figure equals the sum of the others it is the total, not another ingredient.
- **A blend is keyed as the blend, never as one of its ingredients.** Otherwise a BPC-157 + TB-500 vial would be filed under BPC-157 and move that median.
- **Blends are named by composition** (for example BPC-157 + GHK-Cu + TB-500), which also merges listings that call the same blend by different names.
- **A specific compound name suppresses the generic one it contains**, so "CJC-1295 No DAC + Ipamorelin" is a two-compound blend, not three.
- **A listing described as a stack is not always a box of several vials.** Where the listing states one vial holding two compounds, it is one vial. The verdict waits until the fill is known.
- **Pack sizes are read from the title or the variant**, and the vial-count pattern does not require a word boundary, because some catalogues write a kit as `500mgx10vials` with no space.
- **Unit patterns are explicit.** A capsule count written as `100caps` has no word boundary between the digits and the letters, and `mg` is matched as itself rather than by a character class that also matches mcg.

## Packs and kits

**A pack rate is divided by its stated vial count, labelled in the `offer` column, and excluded from every single-vial statistic** (minimum, quartiles, median, maximum). A storefront that sells only multi-vial kits would otherwise appear as the cheapest retail price for a fill when it sells no single vial at all. **A kit with no stated vial count is refused outright**, because an unqualified kit price is not a vial price and cannot be divided.

## Verification

The catalogue-API lane is the storefront's own render source. In a sample of 58 product pages, 54 showed the recorded figure, and the 4 misses showed no price at all to an anonymous visitor.

The page-markup lane is checked against the rendered page, and half of it failed: some storefronts publish a structured-data price that their own page does not charge. 8 storefronts were excluded on that basis. The check samples products with no variant, because a variable product's page shows its default variant, and a check that ignored this gave the same storefront two different scores on two runs.

## Market assignment

A storefront's market is assigned from evidence on its own pages, never from its domain ending: the currency its catalogue publishes, a published address, a province or state, the carrier named in its shipping copy, and explicit dispatch statements.

Company location, dispatch location and destination served are three different questions. A Canada-facing storefront of a company pricing in another currency is reported as an import route and appears in neither market table. Every storefront in the Canadian table prices in CAD and every storefront in the US table prices in USD, so **no figure in either market table is converted**.

## Statistics

- Minimum, maximum and median are computed over single-vial observations only.
- The 25th and 75th percentiles are reported only where a fill has four or more observations, and left blank otherwise rather than computed from two or three numbers.
- The max-to-min ratio is not a robust measure of spread on its own, so the interquartile ratio is published beside it. Nothing is excluded for being an outlier.

## Limits

One collection day. Prices change, and a listed price is not a checkout total: shipping, tax, discounts and stock are not modelled. A storefront that publishes no machine-readable price is absent, not cheaper or dearer.

For research use only. Nothing here is medical advice.
