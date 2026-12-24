# 2026 Amazon FBA Restock & Stockout Alert: Paid SaaS vs Free Tools

> **中文对照 / Chinese Edition**: [2026亚马逊FBA补货核算：付费SaaS与免费平替实测](https://hub.aichart.work/compare/cross-border-ecommerce-4)  
> **Industry Hub**: [English Directory](https://global.aichart.work/industry/cross-border-ecommerce/) · [中文行业目录](https://hub.aichart.work/industry/cross-border-ecommerce) · **Updated**: `2026-12-17`

## Quick Links & Free Excel Playbooks

- **Full Interactive Comparison & Prompt Matrix (EN)**: https://global.aichart.work/compare/cross-border-ecommerce-4/
- **Direct Download — English Excel Workbook + SOP (`.zip`)**: https://global.aichart.work/files/cross-border-ecommerce-4-en-pack.zip
- **中文完整对比 + 夸克网盘 / Excel 业务底表包（64 条指令）**: https://hub.aichart.work/compare/cross-border-ecommerce-4

## 1. Workflow Bottleneck & Cost-Saving Verdict

FBA restock math breaks down because sales velocity is distorted by promotions, stockouts, seasonality and Buy Box shifts, while lead time, factory production, inbound receiving delays and IPI storage limits stack on top. Vertical SaaS such as SoStocked and Forecastly often cost US$600–1,200 per year with SP-API authorization and tiered SKU pricing, so small teams pay for forecasting models and multi-warehouse transfers they never use. Free tools cap SKU counts and export frequency, forcing manual spreadsheet stitching.

**Recommended Stack**: Verdict: small teams should pull FBA inventory and sales data from Sellerboard Free or Helium 10 Free, then run a Google Sheets restock model with adjustable safety-stock days, lead time and factory production time. Upgrade to SoStocked or Forecastly only when SKU count exceeds 200 and multi-warehouse transfers or automated PO suggestions are needed. InventoryLab fits sellers already doing profit accounting. The key is codifying restock formulas and alert thresholds into worksheets, not paying for a forecasting black box.

**中文选型结论**：结论：小团队与单店卖家优先用Sellerboard免费版或Helium 10免费版拉取FBA库存与销量数据，配合Google Sheets自建补货模型，把安全库存天数、头程时效、工厂交期作为可调参数；当SKU超过200个、需要多仓调拨与自动PO建议时，再升级SoStocked或Forecastly。InventoryLab更适合已做利润核算的卖家顺带使用。核心是把补货公式与预警阈值沉淀到业务底表，而不是为预测黑盒付费。

## 2. Verified Paid SaaS vs. Free & Open-Source Alternatives

| Tool | Tier | License / Plan | Monthly Cost | Best For | Key Trade-off |
| :--- | :--- | :--- | :--- | :--- | :--- |
| [SoStocked](https://www.sostocked.com) | `PaidSaaS` | Commercial subscription | US$79/mo (reference, annual billing, 500 SKUs) | Multi-warehouse transfers and auto PO suggestions | Tiered SKU pricing is costly for small teams |
| [Forecastly](https://www.forecastly.com) | `PaidSaaS` | Commercial subscription | US$99/mo (reference, annual billing) | Demand forecasting and replenishment planning | Requires SP-API authorization, higher onboarding barrier |
| [InventoryLab](https://www.inventorylab.com) | `PaidSaaS` | Commercial subscription | US$59/mo (reference, annual billing) | Profit accounting linked to inventory cost | Restock forecasting is shallower than dedicated tools |
| [Sellerboard](https://sellerboard.com) | `FreeAlternative` | Free plan (basic profit and inventory dashboard) | US$0 free plan | FBA inventory and sales data export | Free plan limits SKUs and historical data window |
| [Helium 10](https://www.helium10.com) | `FreeAlternative` | Free plan (basic inventory and sales tools) | US$0 free plan | Sales trend and inventory turnover screening | Free plan caps queries and exports |
| [Jungle Scout](https://www.junglescout.com) | `FreeAlternative` | Free plan (inventory management and sales estimates) | US$0 free plan | Competitor sales estimates for restock reference | Free plan limits features and tracked SKUs |
| [Google Sheets](https://workspace.google.com/products/sheets/) | `FreeAlternative` | Free plan (with 15GB cloud storage) | US$0 free plan | Custom restock formulas and alert worksheets | Manual formula and data import maintenance |

## 3. Sample Production Prompt — Restock quantity and stockout date calculation

```text
Role: You are an Amazon FBA replenishment planner familiar with first-leg transit time, factory production time and IPI storage limits. Using the following data for [store name] and [SKU list], calculate restock quantity and stockout date: 30-day average daily sales [avg daily sales], last 7-day average daily sales [7-day avg], current FBA sellable inventory [sellable inventory], in-transit inventory [in-transit], factory production time [factory days], sea freight transit time [transit days], inbound receiving delay [receiving delay], target safety stock days [safety stock days], and replenishment cycle [cycle days]. Output a table with columns SKU, suggested restock quantity, projected stockout date, suggested order date, and risk level (high/medium/low). Explain calculation logic and assumptions. If the projected stockout date is earlier than the suggested order date, flag as high risk and give an expedite recommendation.
```

*Get all **64 fill-in-the-blank prompts** and **3 editable Excel business worksheets** in the [free `.zip` pack](https://global.aichart.work/files/cross-border-ecommerce-4-en-pack.zip) or on [https://hub.aichart.work/compare/cross-border-ecommerce-4](https://hub.aichart.work/compare/cross-border-ecommerce-4).*
