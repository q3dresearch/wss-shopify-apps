# Data shape

*Generated 2026-12-09T19:25:30Z by `wss schema` from the derived rows. Do not hand-edit — regenerate after any derive.*

**You should not need to download anything to read this.**

- **1,159,838 observations** across 4 partition(s), in **1 series**
  - `shopify.appstore.listings` — 1,159,838 rows, **59279 entities**
- Raw: 46 file(s), 5,544,699 bytes on disk, 12 capture date(s), 2026-09-24 → 2026-12-09

## Sources

| source | cadence | endpoints | storage | personal data | licence |
| --- | --- | ---: | --- | --- | --- |
| `shopify.appstore.listings` | weekly | 4 | git | none | NOT ESTABLISHED (checked 2026-09-25). apps.shopify.com/robot |

## Columns

```
series_id, entity_id, observed_at, captured_at, metric, value, unit, source_id, raw_ref, parser_version
```

`entity_id` looks like: **shopify.appstore.listings** `app:011bq-product-swatcher`, `app:0rto-cod-form-upsells-otp`, `app:1-all-in-one-image-optimizer`

## Metrics

| metric | series | rows | entities | type | unit | distinct | range / samples |
| --- | --- | ---: | ---: | --- | --- | ---: | --- |
| `kind` | shopify.appstore.listings | 579,919 | 59279 | text |  | 4 | `app`, `category`, `category_feature` |
| `listed` | shopify.appstore.listings | 579,919 | 59279 | bool | count | 1 | `1` |

## Partitions

- `derived/observations/2026-09.csv.gz`
- `derived/observations/2026-10.csv.gz`
- `derived/observations/2026-11.csv.gz`
- `derived/observations/2026-12.csv.gz`
