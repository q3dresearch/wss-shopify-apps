# Data shape

*Generated 2026-12-16T16:18:37Z by `wss schema` from the derived rows. Do not hand-edit — regenerate after any derive.*

**You should not need to download anything to read this.**

- **1,256,606 observations** across 4 partition(s), in **1 series**
  - `shopify.appstore.listings` — 1,256,606 rows, **60840 entities**
- Raw: 50 file(s), 6,038,886 bytes on disk, 13 capture date(s), 2026-09-24 → 2026-12-16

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
| `kind` | shopify.appstore.listings | 628,303 | 60840 | text |  | 4 | `app`, `category`, `category_feature` |
| `listed` | shopify.appstore.listings | 628,303 | 60840 | bool | count | 1 | `1` |

## Partitions

- `derived/observations/2026-09.csv.gz`
- `derived/observations/2026-10.csv.gz`
- `derived/observations/2026-11.csv.gz`
- `derived/observations/2026-12.csv.gz`
