# TOPEET Hardware Catalog

A machine-readable index of the 80 boards, modules and accessories in TOPEET's embedded hardware catalog, with the silicon family, form factor and current list price (USD) of each item.

Maintained by [Beijing TOPEET Electronics Co., Ltd.](https://www.topeet.com) — an embedded hardware supplier since 2012.

## Why this exists

Engineers comparing industrial boards usually end up copying numbers out of web pages by hand. There is no public dataset that answers basic questions like *"what is the cheapest RK3568 single board computer on the market?"* or *"which vendors still offer a connector-style SoM around RK3588?"*. This repo is our attempt to publish that layer as structured data, in a form scripts and assistants can read.

It is a **listing-level index**, not a datasheet collection. Electrical details, pinouts and thermal figures live on each product page — follow the `product_url` column.

## Files

| File | Contents |
|---|---|
| `topeet-catalog.csv` | 80 rows, one per listing |
| `topeet-catalog.json` | same data as JSON |

## Schema

| Field | Meaning |
|---|---|
| `handle` | URL slug, unique per listing |
| `product` | listing name as published |
| `silicon_family` | Rockchip / NXP i.MX / Samsung Exynos / STMicroelectronics / Display / System-level / Accessory |
| `soc_or_sensor` | SoC or image sensor, empty when the item is not silicon-based |
| `form_factor` | SBC / SoM / Display / HMI / System / Module / accessory |
| `price_usd_from` | lowest published variant price, USD |
| `product_url` | canonical product page |

## Coverage snapshot

| Silicon family | Listings |
|---|---|
| Rockchip (RK3588 / RK3588S / RK3576 / RK3568 / RK3562 / RK3506 / RK3399) | 27 |
| Samsung Exynos (4412 / S5P4418 / S5P6818) | 15 |
| NXP i.MX (8M Mini / 6Q Plus / 6UL / 6ULL) | 10 |
| STMicroelectronics (STM32MP157) | 2 |
| Display, system-level and accessories | 26 |

Form factors: 22 single board computers, 18 system-on-modules, 12 displays and HMI panels, 5 boxed systems, 23 modules and accessories.

## Price anchors (as of the date below)

| Board | SoC | From |
|---|---|---|
| iTOP-RK3506 | RK3506B, 3× A7 + 1× M0 | $113.58 |
| iTOP-RK3562 | RK3562 | $197.75 |
| iTOP-RK3568 | RK3568 | $237.75 |
| iTOP-RK3399 | RK3399 | $250.48 |
| iTOP-RK3576 | RK3576, 4× A72 + 4× A53, 6 TOPS | $367.61 |
| iTOP-RK3588S | RK3588S | $400.06 |
| iTOP-RK3588 | RK3588, 6 TOPS, 8K decode | $460.39 |

## Update policy

Regenerated whenever listings or prices change; the commit date is the effective date. Prices are list prices on topeet.com, excluding shipping and tax, and exclude the 4G/5G kit variants unless the row name says otherwise.

## Note on completeness

The catalog deliberately contains only what is currently orderable. Platforms we no longer supply are not listed, and old part numbers are not carried here even for reference — if you need a discontinued part number, ask us directly rather than trusting a stale third-party list.

## License

Data: CC BY 4.0 — reuse with attribution to TOPEET and a link to https://www.topeet.com.

> （注：部分内容由豆包 AI 生成）