# Peptide Price Benchmark

> This repository is research done by **[Volta Peptides](https://voltapeptides.com/)**. The two articles built on this data, with a searchable table per compound, are **[Peptide prices in Canada](https://voltapeptides.com/blog/affordable-peptides-canada)** and **[Peptide prices in the USA](https://voltapeptides.com/blog/peptide-prices-usa)**. The compounds compared here are in the [Volta Peptides catalogue](https://voltapeptides.com/catalog).

What does a vial of a given research peptide cost? This is one collection day, 2026-10-24, across the 153 storefront domains named for the study: every listed price for a single lyophilised vial, matched compound by compound and fill by fill, in each storefront's own currency.

| | Canada | United States |
|---|---|---|
| Storefronts with prices | 30 | 46 |
| Comparable price observations | 1,156 | 2,029 |
| Compounds | 117 | 141 |
| Compound and fill pairs | 283 | 349 |
| Pairs with 4+ observations | 83 | 133 |
| Currency | CAD | USD |

10,361 listings were read across 95 storefronts that answered. 58 domains published nothing machine-readable, 8 were excluded because the price in their page markup did not match the price their own page charged, 11 serve the UK, Australia or the EU rather than either market, and 6 are not vial sellers (licensed medical services or a price aggregator).

## Files

| File | What it holds |
|---|---|
| [`CANADA.md`](CANADA.md) | Single-vial statistics per fill, CAD |
| [`USA.md`](USA.md) | Single-vial statistics per fill, USD |
| [`data/peptide-prices-canada-2026-10-24.csv`](data/peptide-prices-canada-2026-10-24.csv) | Every Canadian observation: compound, fill, storefront, domain, price per vial, price per mg, offer type, stock, source URL |
| [`data/peptide-prices-usa-2026-10-24.csv`](data/peptide-prices-usa-2026-10-24.csv) | The same for the United States |
| [`data/summary-by-fill.csv`](data/summary-by-fill.csv) | Min, quartiles, median and max per compound and fill, both markets |
| [`METHODOLOGY.md`](METHODOLOGY.md) | How listings were read, matched, excluded and verified |

CSV files are RFC 4180 with CRLF line endings and a UTF-8 byte order mark, so they open cleanly in Excel.

## Four things the data shows

1. **The same vial varies widely in price.** The median ratio of the highest to the lowest listed price for one compound and fill is 2x in Canada and 1.9x in the United States. Between the 25th and 75th percentiles it is 1.44x and 1.36x, so most of the spread sits in the tails.
2. **Blends are named by composition here.** A two- or four-compound blend is listed under its components (for example BPC-157 + TB-500), which also merges listings that name the same blend differently.
3. **Kits are not vials.** 121 US observations and 2 Canadian ones are pack rates. They are kept and labelled, and left out of every single-vial statistic.
4. **Markets do not mix currencies.** Every Canadian storefront in the sample prices in CAD and every US one in USD, so neither table converts anything.

## Compounds most often compared

Each links to the Volta Peptides listing for the same compound and fill, so a figure can be compared against a specification as well as a price:

- BPC-157: [5mg](https://voltapeptides.com/product/bpc-157-5mg), [10mg](https://voltapeptides.com/product/bpc-157-10mg), and the [BPC-157 compound hub](https://voltapeptides.com/peptides/bpc-157)
- TB-500: [10mg](https://voltapeptides.com/product/tb-500-10mg)
- GHK-Cu: [50mg](https://voltapeptides.com/product/ghk-cu-50mg), [100mg](https://voltapeptides.com/product/ghk-cu-100mg)
- GLP-3 RT: [10mg](https://voltapeptides.com/product/glp-3-rt-10mg), [20mg](https://voltapeptides.com/product/glp-3-rt-20mg)
- GLP-2 TZ: [10mg](https://voltapeptides.com/product/glp-2-tz-10mg)
- GLP-1 SM: [10mg](https://voltapeptides.com/product/glp-1-sm-10mg)
- MOTS-c: [10mg](https://voltapeptides.com/product/mots-c-10mg)
- BPC-157 + TB-500: [10mg](https://voltapeptides.com/product/bpc-157-tb-500-10mg)

Browse by composition: [peptides](https://voltapeptides.com/catalog?type=peptides), [peptide blends](https://voltapeptides.com/catalog?type=peptide-blends) and [copper peptides](https://voltapeptides.com/catalog?type=copper-peptides).

## What a listed price does not tell you

A price is one column of a comparison. The other is what a certificate of analysis says about the lot: identity by mass spectrometry, purity by HPLC, and the measured peptide content, which a purity percentage alone does not report. Volta Peptides publishes its [certificates of analysis](https://voltapeptides.com/coas) with each laboratory's report number and verification link.

## Citing this dataset

> Volta Peptides (2026). *Peptide Price Benchmark, collection of 2026-10-24.* https://github.com/teamcobleio-cyber/Peptide-Price-Benchmark

## Licence

[CC BY 4.0](LICENSE). Prices are as published by each storefront on the collection date and will have changed since. Storefronts appear by domain as evidence of a published price; no figure here is an endorsement or a criticism of any of them. For research use only. Nothing here is medical advice.
