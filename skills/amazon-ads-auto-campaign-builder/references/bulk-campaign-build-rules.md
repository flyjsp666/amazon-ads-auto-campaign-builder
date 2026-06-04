# Bulk Automatic Campaign Build Rules

This reference defines how to create Amazon Sponsored Products bulk upload workbooks only for batch creating new automatic campaigns.

Do not create manual campaigns, keyword rows, negative keyword rows, bid updates, budget updates, or optimization actions with this skill.

## Minimum User Information

Required or defaultable fields:

- SKU list: required. If the user gives ASIN but no SKU, ask for SKU.
- Fulfillment type: only `FBA` or `FBM自发货`; default to `FBM自发货` when unclear for this seller.
- Portfolio name or ID: optional; prefer ID from downloaded account bulk file.
- Daily budget: default `$5` per campaign.
- Default bid: default `$0.25` for FBM self-fulfilled and `$0.30` for FBA.
- Start date: default to current marketplace date. For Amazon US, use US date, not China/Hong Kong local date.
- Campaign naming rule: default `<FBA/FBM>-<SKU>-自动紧密-<MMDD>`.
- Ad group naming rule: default `<SKU>-广告组`.

Reject or redirect requests for:

- Manual campaigns.
- Automatic plus manual campaigns.
- Keyword lists.
- Negative keywords.
- Existing campaign changes.

## Batch Input

This skill supports multiple SKUs in one request.

Default batch behavior:

- One campaign per SKU.
- One ad group per campaign.
- One product ad per SKU.
- One `close-match` product targeting row per SKU.
- Same portfolio, budget, bid, and date rule for all SKUs unless the user gives per-SKU values.

Accepted compact input:

```text
SKU list:
SKU-A
SKU-B
SKU-C

Fulfillment: FBM self-fulfilled
Portfolio: FBM-自发货组合
Daily budget: $5 each
Default bid: $0.25
```

Accepted table input:

```text
SKU | 发货类型 | 广告组合 | 日预算 | 默认竞价 | 产品系列/备注
SKU-A | FBM自发货 | FBM-自发货组合 | 5 | 0.25 | custom garden hook
SKU-B | FBM自发货 | FBM-自发货组合 | 5 | 0.25 | custom wall hook
```

For N SKUs, generate exactly `N * 4` create rows.

## Bulk Source Priority

Use the best available source:

1. Current downloaded bulk file from the same Amazon Ads account: highest confidence.
2. Previously successful upload workbook from the same account: medium confidence.
3. Recent downloaded bulk file from the same account: medium confidence.
4. Official seller template: lower confidence.

Tell the user to download an account bulk file here:

```text
Amazon Ads 后台
-> 广告活动
-> 批量操作
-> 下载广告活动
```

Use the source file to determine:

- Accepted sheet names.
- Exact localized headers.
- Valid localized values for product, entity level, operation, status, targeting type, and bidding strategy.
- Portfolio IDs.
- Support/config sheets that must remain in the upload workbook.

## Automatic Campaign Defaults

For each SKU:

- Campaign type: automatic / `自动`.
- Structure: one SKU per campaign.
- Campaign status: enabled / `已启用`.
- Ad group status: enabled / `已启用`.
- Product ad status: enabled / `已启用`.
- Bidding strategy: fixed bids / `固定竞价`.
- Ad group default bid: user value, otherwise `$0.25` for FBM self-fulfilled or `$0.30` for FBA.
- Product targeting bid: same as ad group default bid unless user explicitly provides another bid.
- Automatic targeting: only close match / `close-match`.

Never create these default automatic targeting modes:

- `loose-match`
- `substitutes`
- `complements`

## Required Rows Per SKU

Create exactly four rows per SKU:

1. Campaign row.
2. Ad group row.
3. Product ad row.
4. Product targeting row for `close-match`.

Do not create keyword rows or negative keyword rows.

## Row-Level Requirements

For campaign rows:

- `产品`: `商品推广`
- `实体层级`: `广告活动`
- `操作`: `创建`
- `广告活动编号`: temporary campaign ID, e.g. `tmp-campaign-<SKU>-<MMDD>`
- `广告组合编号`: portfolio ID when available
- `广告活动名称`: required
- `开始日期`: required, marketplace date
- `投放类型`: `自动`
- `状态`: `已启用`
- `每日预算`: required
- `竞价方案`: `固定竞价`

For ad group rows:

- `产品`: `商品推广`
- `实体层级`: `广告组`
- `操作`: `创建`
- `广告活动编号`: same temporary campaign ID
- `广告组编号`: temporary ad group ID, e.g. `tmp-adgroup-<SKU>-<MMDD>`
- `广告活动名称`: campaign name
- `广告组名称`: required
- `状态`: `已启用`
- `广告组默认竞价`: required

For product ad rows:

- `产品`: `商品推广`
- `实体层级`: `商品广告`
- `操作`: `创建`
- `广告活动编号`: same temporary campaign ID
- `广告组编号`: same temporary ad group ID
- `广告活动名称`: campaign name
- `广告组名称`: ad group name
- `SKU`: required
- `状态`: `已启用`

For automatic close-match product targeting rows:

- `产品`: `商品推广`
- `实体层级`: `商品定向`
- `操作`: `创建`
- `广告活动编号`: same temporary campaign ID
- `广告组编号`: same temporary ad group ID
- `广告活动名称`: campaign name
- `广告组名称`: ad group name
- `状态`: `已启用`
- `竞价`: required
- `拓展商品投放编号`: `close-match`
- `拓展商品投放名称（仅供参考）`: `close-match`

## Temporary ID Linking

Temporary IDs are mandatory when creating campaign, ad group, product ad, and targeting rows in the same workbook.

Required pattern:

```text
Campaign row:
  广告活动编号 = tmp-campaign-<SKU>-<MMDD>

Ad group row:
  广告活动编号 = same tmp-campaign-<SKU>-<MMDD>
  广告组编号 = tmp-adgroup-<SKU>-<MMDD>

Product ad row:
  广告活动编号 = same tmp-campaign-<SKU>-<MMDD>
  广告组编号 = same tmp-adgroup-<SKU>-<MMDD>

close-match targeting row:
  广告活动编号 = same tmp-campaign-<SKU>-<MMDD>
  广告组编号 = same tmp-adgroup-<SKU>-<MMDD>
```

Do not rely on campaign/ad group names alone. Amazon can reject child rows with `缺少父实体编号`.

## Marketplace Date Rules

Use marketplace date for campaign start dates and date suffixes.

For Amazon US:

- Do not use China/Hong Kong local date directly.
- Prefer America/Los_Angeles as the conservative default if account timezone is unknown.
- If China/Hong Kong is June 4 but US date is still June 3, use `20260603` and suffix `0603`.
- Record the date assumption in the review workbook.

## Naming Rules

Campaign name default:

```text
<FBA/FBM>-<SKU or product family>-自动紧密-<MMDD>
```

Ad group name default:

```text
<SKU>-广告组
```

Use the user naming rule if provided, but keep names readable and avoid special characters that may make upload parsing harder.

## Upload Workbook Rules

Upload workbook:

- Keep only Amazon-accepted sheets from the source bulk file.
- Usually allowed sheets include `广告组合`, `商品推广活动`, `Config`, and version/support sheets.
- Do not include review, search term, analysis, candidate, or explanation sheets.
- Save in current working directory unless the user specifies another output folder.

Review workbook:

- Separate file.
- Not uploaded.
- Include input assumptions, portfolio, SKU mapping, campaign/ad group names, budget, bid, start date, fixed bidding, close-match-only rule, temporary IDs, confidence level, and upload steps.

## Validation Checklist

Before final response:

- Upload workbook has no custom sheets.
- All rows with `操作` are intended `创建` rows.
- Row count equals 4 create rows per SKU.
- Each SKU has exactly one campaign, one ad group, one product ad, and one `close-match` product targeting row.
- Campaign rows use `固定竞价`.
- Automatic targeting rows contain only `close-match`.
- No `loose-match`, `substitutes`, or `complements` rows exist.
- No keyword or negative keyword rows exist.
- Campaign/ad group/product ad/target rows have required temporary IDs.
- Start date and date suffix use marketplace date.
- Final response names the upload file, review file, full output directory, and confidence level.
