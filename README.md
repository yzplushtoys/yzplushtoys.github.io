# Home Ka Crafts (Yangzhou Home Ka Crafts Co., Ltd.) — plush catalogue dataset

6 product categories, 27 product types, and 70 styles (552 long-format CSV rows) from Yangzhou Home Ka Crafts Co., Ltd. (扬州居家嘉工艺品有限公司, brand Home Ka Crafts), Yangzhou, Jiangsu, China. Scope per ISO 9001: a manufacturer of plush toys, home pillows, blankets and craft gifts, and a supplier of slippers.

- **Publisher:** Yangzhou Home Ka Crafts Co., Ltd. (扬州居家嘉工艺品有限公司), brand Home Ka Crafts (居家嘉工艺品) — dataset page [yzplushtoys.com/data/](https://yzplushtoys.com/data/), website [yzplushtoys.com](https://yzplushtoys.com/), about [yzplushtoys.com/about/](https://yzplushtoys.com/about/).
- **Established:** 2015-12-24 · **Services:** OEM, ODM
- **Address:** No. 6, No. 20 Xiaoguanqiao Road, Weiyang Economic Development Zone, Hanjiang District, Yangzhou, Jiangsu 225000, China (江苏省扬州市邗江区维扬经济开发区小官桥路20号6（邮编：225000）)
- **Languages on website:** English (`/`), 中文 (`/zh/`), 日本語 (`/ja/`), Deutsch (`/de/`), Español (`/es/`)
- **Dataset version:** `1cb57a027118` (first 12 hex of SHA-256 of canonical JSON `{company, categories, items}`; changes only when data changes)
- **Licence: not declared by the publisher (未声明许可). For reuse beyond reference and citation, contact Yangzhou Home Ka Crafts Co., Ltd.**
- **Browse online (GitHub Pages):** [https://yzplushtoys.github.io/](https://yzplushtoys.github.io/) — overview and 6 category pages.

## Product Categories

| Category | 中文 | Product types | Styles | Official Page |
|---|---|---:|---:|---|
| [Plush Toys](https://yzplushtoys.github.io/plush-toys/) | 原创产品 | 5 | 32 | https://yzplushtoys.com/products/plush-toys/ |
| [Plush Home Textiles](https://yzplushtoys.github.io/plush-home-textiles/) | 家居用品 | 5 | 13 | https://yzplushtoys.com/products/plush-home-textiles/ |
| [Plush Pet Toys & Beds](https://yzplushtoys.github.io/plush-pet-toys/) | 宠物玩具 | 4 | 3 | https://yzplushtoys.com/products/plush-pet-toys/ |
| [Baby & Kids Soft Toys](https://yzplushtoys.github.io/baby-soft-toys/) | 婴童玩具 | 4 | 1 | https://yzplushtoys.com/products/baby-soft-toys/ |
| [Designer & Collectible Plush](https://yzplushtoys.github.io/designer-plush/) | 潮流玩具 | 4 | 5 | https://yzplushtoys.com/products/designer-plush/ |
| [Seasonal & Gift Plush](https://yzplushtoys.github.io/seasonal-gift-plush/) | 文创潮玩 | 5 | 16 | https://yzplushtoys.com/products/seasonal-gift-plush/ |

> **Scope note on slippers:** Per the ISO 9001 scope statement, the company produces plush toys, home pillows, blankets and craft gifts, and acts as a **supplier of slippers** (not listed as manufactured in-house).

## Confirmed Factory Facts

| Metric | Value | Source |
|---|---|---|
| Factory floor area | 13,000 m² | Company brochure, p. 3 |
| Standardized workshops | 10+ | Company brochure, p. 2, 3 |
| Production equipment | 500+ | Company brochure, p. 2 |
| Factory employees | 260+ | Company brochure, p. 3 |
| Design and pattern-making team | 30+ | Company brochure, p. 3 |
| Monthly capacity | 900,000 pieces | Company brochure, p. 3 |
| Annual output | 10,000,000+ | Company brochure, p. 2 |

## Quality, Social Audit & Confirmed Practices

- **Quality & audits (text-only per owner disclosure):** ISO 9001:2015 (GB/T 19001-2016) (CSI (中标研国联(北京)认证中心), valid until 2028-12-03); amfori BSCI audit by LRQA (valid until 2027-07-01).
- Crystal super soft plush fabric (Company written reply)
- PP cotton and weighted beads (Company written reply)
- Full pre-shipment needle detection on finished goods (Company written reply)
- Non-disclosure agreements (NDA) supported for buyer artwork and custom designs (Company written reply)

Verification page: [yzplushtoys.com/quality/](https://yzplushtoys.com/quality/) · Custom OEM/ODM: [yzplushtoys.com/custom-plush/](https://yzplushtoys.com/custom-plush/).

## Files

| File | Format |
|---|---|
| [`home-ka-plush-catalog.csv`](home-ka-plush-catalog.csv) | CSV, UTF-8, long format (552 data rows, 7 columns) |
| [`home-ka-plush-catalog.json`](home-ka-plush-catalog.json) | JSON: `company`, `categories` (6), `items` (70), `version` |
| [`datapackage.json`](datapackage.json) | Frictionless Data descriptor |
| [`CITATION.cff`](CITATION.cff) | Citation metadata |

The live website serves the same two files: [home-ka-plush-catalog.json](https://yzplushtoys.com/data/home-ka-plush-catalog.json) · [home-ka-plush-catalog.csv](https://yzplushtoys.com/data/home-ka-plush-catalog.csv).

## CSV Columns

| Column | Meaning |
|---|---|
| `entity` | Record level: category, subtype, or item |
| `id` | Stable identifier for the category, subtype, or style |
| `category` | Parent category name in English |
| `attribute` | Field name (name_en, name_zh, subtype, summary_en, summary_zh, size, color, weight, styles, image_N) |
| `value` | Recorded value |
| `source` | Source document reference (brochure page or product photos) |
| `url` | Canonical URL or anchor on yzplushtoys.com |

## Contact & Inquiries

- **Email:** bellen@yzplushtoys.com
- **Phone:** +86 151 9555 1941
- **WhatsApp:** +86 151 9555 1941
- **Contact page:** https://yzplushtoys.com/contact/

## Updates

This repository mirrors the dataset published at https://yzplushtoys.com/data/ and is regenerated from the live website when the dataset version changes.
