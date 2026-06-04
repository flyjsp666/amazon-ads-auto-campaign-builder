---
name: amazon-ads-auto-campaign-builder
description: Build Amazon Ads Sponsored Products bulk upload Excel files only for batch creating new automatic campaigns. Use when Codex needs to create one or many new automatic Sponsored Products campaigns from SKU lists, with one SKU per campaign by default, fixed bids, close-match targeting only, FBA/FBM separation, budgets, ad groups, product ads, product targeting rows, and review workbooks. Do not use for manual keyword campaigns, automatic plus manual builds, campaign optimization, bid updates, negatives, or existing-campaign edits.
---

# Amazon Ads Auto Campaign Builder

Use this skill only to batch create new Sponsored Products automatic campaigns.

Do not use this skill for:

- Manual keyword campaigns.
- Automatic plus manual campaign builds.
- Keyword rows.
- Negative keyword rows.
- Bid/budget optimization.
- Pausing, archiving, or editing existing campaigns.

Use the optimization skill or another workflow for those tasks.

## Operator Intake

Collect only fields needed to create automatic campaigns. Give ordinary operators this form:

```text
1. SKU 列表：
2. 发货类型：FBA / FBM自发货
3. 广告组合：名称或ID；没有就留空
4. 每个SKU日预算：默认 $5
5. 默认竞价：FBM自发货默认 $0.25；FBA默认 $0.30
6. 开始日期：美国站默认使用美国日期，不用中国/香港当前日期
7. 建广告结构：默认每个SKU单独一个广告活动
8. 广告活动命名规则：默认 <FBA/FBM>-<SKU或产品系列>-自动紧密-<MMDD>
9. 广告组命名规则：默认 <SKU>-广告组
10. 命名备注：例如产品系列、用途、节日词；没有就按SKU命名
```

If the user asks for manual ads, keywords, or automatic+manual, stop and say this skill only creates automatic campaigns.

If the user gives only SKUs, use these defaults and state them:

- Campaign type: automatic only.
- Batch structure: one SKU per campaign by default.
- Automatic targeting: create only `close-match` / 紧密匹配.
- Do not create `loose-match`, `substitutes`, or `complements`.
- Daily budget: `$5`.
- Default bid: `$0.25` for FBM self-fulfilled, `$0.30` for FBA.
- Bidding strategy: fixed bids / `固定竞价`.
- Status: enabled / `已启用`.
- Start date: current US marketplace date, not China/Hong Kong local date.
- Campaign naming rule: `<FBA/FBM>-<SKU>-自动紧密-<MMDD>`.
- Ad group naming rule: `<SKU>-广告组`.
- Output location: current working directory.

## Batch Creation

This skill supports batch creating automatic campaigns for multiple SKUs.

Default batch rule:

- Create one separate automatic campaign per SKU.
- Create one ad group per campaign.
- Create one product ad per SKU.
- Create one `close-match` product targeting row per SKU.
- Use the same portfolio, daily budget, bid, bidding strategy, date rule, and targeting rule for every SKU unless the user provides per-SKU values.

Accepted batch input formats:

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

```text
SKU | 发货类型 | 广告组合 | 日预算 | 默认竞价 | 产品系列/备注
SKU-A | FBM自发货 | FBM-自发货组合 | 5 | 0.25 | custom garden hook
SKU-B | FBM自发货 | FBM-自发货组合 | 5 | 0.25 | custom wall hook
```

For N SKUs, validate that the upload workbook has exactly `N * 4` create rows.

## Bulk File Source

Prefer a freshly downloaded Amazon Ads bulk file from the same account. It is the best source for sheet names, localized headers, valid values, portfolio IDs, and current account format.

Tell the user to download it here:

```text
Amazon Ads 后台
-> 左侧菜单“广告活动”
-> 广告活动页面左侧菜单“批量操作”
-> 下载广告活动
```

Recommended download settings:

- Date range: recent 30 days.
- Product filter: Sponsored Products / `商品推广`.
- Campaign status: enabled and paused.
- Include Sponsored Products data and guide. Search term data is optional for this creation-only skill.

If the user does not have a current bulk file, still generate when enough information exists by using a previously successful upload workbook, recent account bulk file, or official seller template. Label confidence:

- High confidence: current downloaded account bulk file.
- Medium confidence: same-account successful upload workbook or recent bulk file.
- Lower confidence: official generic seller template only.

For medium/lower confidence files, tell the user to upload through Amazon Ads bulk preview and check status before applying.

## Bulk Operation UI Prompt

When the user cannot find the page, use this prompt:

```text
下载现有 bulk 广告文件：
1. 进入 Amazon Ads 后台，确认国家/地区是“美国”。
2. 左侧菜单点击“广告活动”。
3. 在广告活动页面左侧菜单点击“批量操作”。
4. 点击黑色按钮“下载广告活动”。
5. 下载完成后，在历史列表找到 Status=Success、Action=Download 的记录。
6. 点击右侧 Download 保存文件。

上传生成的 Excel：
1. 进入同一个“批量操作”页面。
2. 点击“上传广告活动”。
3. 选择上传 workbook，不要选择 review/复核 workbook。
4. 如果 Status=Failed，下载错误报告发回来。
5. 如果 Status=Success，下载最新 bulk 检查创建结果。
```

## Build Rules

For every new automatic campaign:

- Create one campaign row.
- Create one ad group row.
- Create one product ad row.
- Create exactly one product targeting row: `close-match`.
- Do not create keyword rows.
- Do not create negative keyword rows.
- Do not create `loose-match`, `substitutes`, or `complements`.
- Do not create placement bidding adjustment rows unless the user explicitly asks.
- Use `固定竞价`.

## Marketplace Date Rules

Use the marketplace date for campaign start dates and naming suffixes.

For Amazon US:

- Do not use China/Hong Kong local date directly.
- Prefer America/Los_Angeles as the conservative default if account timezone is unknown.
- If China date is June 4 but US date is still June 3, use:
  - `开始日期 = 20260603`
  - date suffix `0603`
- Record the date assumption in the review workbook.

## Temporary ID Rules

When creating a campaign and child rows in the same upload, connect them with temporary IDs. Do not rely on names alone.

Required pattern:

```text
Campaign row:
  广告活动编号 = tmp-campaign-<SKU>-<MMDD>
  广告组编号 = blank

Ad group row:
  广告活动编号 = same tmp-campaign-<SKU>-<MMDD>
  广告组编号 = tmp-adgroup-<SKU>-<MMDD>

Product ad row:
  广告活动编号 = same tmp-campaign-<SKU>-<MMDD>
  广告组编号 = same tmp-adgroup-<SKU>-<MMDD>

Product targeting close-match row:
  广告活动编号 = same tmp-campaign-<SKU>-<MMDD>
  广告组编号 = same tmp-adgroup-<SKU>-<MMDD>
```

This prevents Amazon's `缺少父实体编号` error.

## Excel Output

Always create two separate files in the current working directory unless the user gives another output folder:

1. Upload workbook:
   - Upload this to Amazon Ads.
   - Contains only Amazon-accepted bulk sheets.
   - No review, analysis, search term, candidate, or explanation sheets.
2. Review workbook:
   - Do not upload this.
   - Summarizes SKU, campaign name, ad group name, portfolio, budget, bid, start date, close-match targeting, temporary IDs, confidence level, and upload steps.

Final response must include:

- Full path of the upload workbook.
- Full path of the review workbook.
- Clear instruction: which file to upload and which file not to upload.
- Confidence level and any upload-preview warning.

## Validation

Before final response, verify:

- Upload workbook has no custom sheets.
- All create rows are intended new automatic campaign rows.
- Each SKU has exactly:
  - one campaign row,
  - one ad group row,
  - one product ad row,
  - one `close-match` product targeting row.
- Campaign rows use `固定竞价`.
- Campaign start date and naming suffix use the US marketplace date.
- Ad group/product ad/product targeting rows have temporary parent `广告活动编号` and `广告组编号`.
- No `loose-match`, `substitutes`, `complements`, keyword, negative keyword, or manual campaign rows exist.

## References

Read [references/bulk-campaign-build-rules.md](references/bulk-campaign-build-rules.md) before generating automatic campaign creation Excel files.
