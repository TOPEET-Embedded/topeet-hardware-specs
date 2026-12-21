# TOPEET Hardware Catalog

[Browse the table](topeet-catalog.csv) · [Open JSON](topeet-catalog.json) · [Product pages](https://www.topeet.com/collections/all) · [Technical resources](https://github.com/TOPEET-Embedded/topeet-embedded-docs)

Compare **81 unique listings** from Beijing TOPEET Electronics Co.,Ltd. by processor, form factor and advertised USD price. Start with the form factor, then check the connector, memory and board revision on the product page before choosing a part.

| Single-board computers | Systems on modules | Displays and HMI | Systems | Modules and accessories |
| ---: | ---: | ---: | ---: | ---: |
| 22 | 19 | 12 | 5 | 23 |

## Find a board

Open the CSV above and search for a processor such as RK3568. For a local comparison, run this from the repository root with Python 3.

```python
import json
from decimal import Decimal
from pathlib import Path

products = json.loads(Path("topeet-catalog.json").read_text(encoding="utf-8"))
boards = [p for p in products if p["form_factor"] == "SBC" and "RK3568" in p["soc_or_sensor"]]
for p in sorted(boards, key=lambda row: Decimal(row["price_usd_from"])):
    print(p["product"], p["price_type"], p["price_usd_from"], "USD", p["product_url"])
```

## Reading the prices

The two files contain the same records. Each row is a **product listing**, which may offer multiple configurations. A 4G kit, 5G kit and base board can have separate URLs. The collection card shows a starting price or a sale price. Check the exact configuration at checkout for availability, shipping and tax. For volume pricing, [request a quote](https://www.topeet.com/pages/contact).

| Field | Meaning |
| --- | --- |
| handle, product_url | Unique storefront handle and direct product link |
| product, form_factor | Short English name and product type |
| silicon_family, soc_or_sensor | Platform group and chip or sensor where identified |
| price_usd_from | Current advertised USD amount as a decimal string. Use price_type to interpret it. |
| price_type | **from** for a starting price across options or **sale** for a displayed sale price |
| regular_price_usd | Regular price shown on the same listing. A range may span different configurations. Avoid calculating a per-variant discount from these fields. |
| price_checked_on | Date of the published check in Beijing time (YYYY-MM-DD) |

## Data maintenance

The daily check compares eight storefront categories by canonical URL and handle. Duplicate listings count once. Changes are checked against product pages before publication. Unresolved entries retain their previous values and dates. An unchanged check does not create a new commit.

The 2026-12-20 snapshot adds the [RK3576 LGA module](https://www.topeet.com/products/itop-rk3576-lga-som) and separates advertised and regular prices. Earlier snapshots mixed these amounts. Use caution when comparing historical data.

The 2026-12-21 check covers all 81 unique listings: [RK3562 SBC](https://www.topeet.com/products/itop-rk3562-sbc) now starts at USD 173.92 (regular USD 197.75); the [7-inch HMI panel](https://www.topeet.com/products/7-inch-capacitive-hmi-panel-non-4g) starts at USD 299.15 (regular USD 332.39). Counts are unchanged.

## License

Data is available under [CC BY 4.0](LICENSE.txt). Credit [TOPEET](https://www.topeet.com) and indicate changes.

Some original catalog content was generated with Doubao AI.
