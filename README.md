# Native Seed Mix & PLS Calculator

A free, standalone HTML calculator. Open index.html locally or use the [GitHub Pages site](https://crking92.github.io/Seed-Calculator/). No external scripts, account or server required. Version 1.1.

## Calculation methods

- Relative live seed shares: normalize positive shares to the target live seeds/ft².
- Direct viable seed density: specify live seeds/ft² independently for each species.
- Full-stand fractions: multiply a published standalone PLS lb/acre rate by each species' percentage of full rate; fractions must total >0 and ≤100%. Not normalized; the multiplier scales the entire mix.
- Bulk rate audit: reverse-calculate viable seed density from bulk lb/acre.

PLS fraction = purity × (germination + separately reported viable dormant/hard seed), with each percentage converted to a fraction. Avoid counting viability twice. Bulk lb = PLS lb / PLS fraction. A PLS seed-density estimate is not an emerged plant density.

## Data provenance (2026-12-10)

- 96 reference entries, including distinct seed processing forms; 79 from [USDA NRCS Texas TX-PM-12-02, November 2011, pages 5–9](https://www.nrcs.usda.gov/plantmaterials/etpmctn10736.pdf) and 17 from [USDA NRCS Midsouth Vol. 11 No. 3, October 1995, PDF pages 4–5](https://www.nrcs.usda.gov/plantmaterials/mspmctn9503.pdf).
- Texas counts are historical pure-seed counts. Midsouth counts have unspecified purity basis, so they are planning estimates and require clean-seed count confirmation. The Midsouth planting rates are not imported as PLS recommendations.
- Common/scientific names are not a completed taxonomic audit. Distinct processing forms are retained and named cultivar/selection-specific rows are not added as species-wide values. Known introduced entries from source tables are omitted from the initial library.
- County-level native distribution and seed provenance remain unverified. Check [BONAP](https://bonap.net/Napa/Genus/Traditional/County) for the planting county. The library is geographically flexible, not a Central Texas approved species list.
- Actual lot purity, germination, viable dormant seed and prices must be entered from supplier information. The four-row example uses hypothetical values.
- Published standalone rates should be supplied by the user for the specific species, seed material, region and practice; no universal defaults are inferred from counts.

## Method references

- [Texas Native Seeds general guidelines](https://www.ckwri.tamuk.edu/sites/default/files/pdf-attachment/20160518_general_guidelines_for_native_seeding_in_south_texas.pdf), printed pages 6–7: full-stand fractions and bulk conversion.
- [Native American Seed 2021 catalog](https://seedsource.com/content/2021springcatalog/inc/html/76.html): seed count and competition considerations; not a replication of proprietary recipes.
- [TxDOT pure live seed](https://www.txdot.gov/about/campaigns-outreach/bluebonnets-wildflowers/pure-live-seed.html).

## Reference check

Texas Native Seeds' three-species example (full rates 2, 8, 2 PLS lb/ac and fractions 25%, 50%, 25%) yields 0.5, 4 and 0.5 PLS lb/ac, total 5. With hypothetical PLS fractions 0.5, 0.5 and 0.75, bulk total is 9.6666667 lb/ac. The calculated live seed density depends on selected seed form.

## Next work

Verify source names against taxonomy and county distributions; collect species/seed-form-specific standalone rates and source context; add regional filter, competition-aware planning and calibration. Avoid representing seed density or percentages as guaranteed mature cover.
