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
| price_usd_from | Current advertised USD amount as a decimal string for the named product. See configuration exceptions below; use price_type to interpret the amount. |
| price_type | **from** for a starting price across options or **sale** for a displayed sale price |
| regular_price_usd | Regular price shown on the same listing, or for the selected purchasable configuration where documented below. A range may span different configurations. Avoid calculating a per-variant discount from these fields. |
| price_checked_on | Date of the published check in Beijing time (YYYY-MM-DD) |

## Data maintenance

The daily check compares eight storefront categories by canonical URL and handle. Duplicate listings count once. Changes are checked against product pages before publication. Unresolved entries retain their previous values and dates. An unchanged check does not create a new commit.

The 2026-12-20 snapshot adds the [RK3576 LGA module](https://www.topeet.com/products/itop-rk3576-lga-som) and separates advertised and regular prices. Earlier snapshots mixed these amounts. Use caution when comparing historical data.

The 2026-12-21 check covers all 81 unique listings: [RK3562 SBC](https://www.topeet.com/products/itop-rk3562-sbc) now starts at USD 173.92 (regular USD 197.75); the [7-inch HMI panel](https://www.topeet.com/products/7-inch-capacitive-hmi-panel-non-4g) starts at USD 299.15 (regular USD 332.39). Counts are unchanged.

### Configuration and availability notes (2026-12-21)

A second check after storefront price reconciliation covered all 81 unique listings. The [iTOP-RK3568 stamp-hole SBC](https://www.topeet.com/products/itop-rk3568-stamp-hole-sbc) now starts at USD 278.62 (regular USD 328.06), confirmed for the commercial 4 GB + 32 GB board without display or add-ons. [10.1-inch GPS/4G HMI](https://www.topeet.com/products/10-1-inch-capacitive-hmi-panel-gps) (USD 425.92) and [eTOP 6UL industrial PC](https://www.topeet.com/products/etop-6ul-mannv10-industrial-pc) (USD 233.24) now use starting prices because power-supply/cable configurations are also offered.

- [iTOP-RK3576 Mini SBC](https://www.topeet.com/products/itop-rk3576-mini-sbc): the USD 8.87 collection-card minimum is for a case-only option, not an SBC. The catalog retains the 2 GB + 32 GB board price of USD 273.80 (regular USD 304.22).
- [iLeadE-588 AI edge video gateway](https://www.topeet.com/products/ai-edge-computing-box-video-gateway): the USD 126.76 minimum is for the 5G accessory kit, which ships only with the host. The catalog retains the standard host price of USD 605.41 (regular USD 672.68).
- [iTOP-4412 SCP SoM](https://www.topeet.com/products/itop-4412-som): the 1 GB + 8 GB configuration (collection-card minimum USD 182.54) is sold out. The catalog reports the purchasable 2 GB + 16 GB configuration at USD 199.77 (regular USD 221.97); it is not the separate POP module.
- [iTOP-RK3588 connector SoM](https://www.topeet.com/products/itop-rk3588-connector-som): the listed USD 709.86 price does not imply availability; the listing was sold out during the check. Confirm availability before ordering.

All prices are USD storefront references, not volume quotes. The storefront is authoritative; no availability, delivery, tax or bulk-price guarantee is implied.

## License

Data is available under [CC BY 4.0](LICENSE.txt). Credit [TOPEET](https://www.topeet.com) and indicate changes.

Some original catalog content was generated with Doubao AI.
