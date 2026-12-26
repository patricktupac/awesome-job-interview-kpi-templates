# 2026 Live-Stream Host & Operations Interview Scorecard & GMV KPI Excel Template

> **中文对照 / Chinese Edition**: [2026 带货主播与直播运营岗面试评分与KPI考核 Excel 模板](https://hr.aichart.work/compare/live-stream-anchor-1)  
> **Industry Hub**: [English Directory](https://hiring.aichart.work/industry/live-stream-anchor/) · [中文行业目录](https://hr.aichart.work/industry/live-stream-anchor) · **Updated**: `2026-12-26`

## Quick Links & Free Excel Playbooks

- **Full Interactive Comparison & Prompt Matrix (EN)**: https://hiring.aichart.work/compare/live-stream-anchor-1/
- **Direct Download — English Excel Workbook + SOP (`.zip`)**: https://hiring.aichart.work/files/live-stream-anchor-1-en-pack.zip
- **中文完整对比 + 夸克网盘 / Excel 业务底表包（30 条指令）**: https://hr.aichart.work/compare/live-stream-anchor-1

## 1. Workflow Bottleneck & Cost-Saving Verdict

Hosts and operators are hired on gut feel, audition feedback lives in WeChat voice notes, and probation GMV targets are guessed, so commission math is redone by hand and disputed monthly. Enterprise SaaS like Beisen or Moka costs tens of thousands per year with bloated fields that small live-commerce teams never configure.

**Recommended Stack**: Three linked sheets: an audition weighted scorecard (6 dimensions, SUMPRODUCT total, IF hiring tiers), a probation GMV commission KPI pack (nested IF tiered commission, IFERROR guards, 30/60/90-day attainment), and a formula dictionary with SOP. Shared field names let VLOOKUP/INDEX-MATCH pull scores across sheets so changing weights recalculates everything.

**中文选型结论**：用3张联动表落地：①试播镜头感逼单加权评分表（6维度权重、SUMPRODUCT加权总分、IF分级录用）；②试用期GMV提成考核包（阶梯提成IF嵌套、IFERROR防错、30/60/90天KPI达成率）；③公式字典与SOP。字段统一命名，跨表用VLOOKUP/INDEX-MATCH引用，改权重即全表联动。

## 2. Verified Paid SaaS vs. Free & Open-Source Alternatives

| Tool | Tier | License / Plan | Monthly Cost | Best For | Key Trade-off |
| :--- | :--- | :--- | :--- | :--- | :--- |
| [北森招聘绩效云](https://www.beisen.com) | `PaidSaaS` | Enterprise modules quoted per headcount; recruitment + performance bundles typically start at RMB 30k–80k/year | Approx. RMB 2,500–7,000/month for a 20-person team | 50+ headcount firms with dedicated HR and standardized hiring/performance processes | Live-commerce fields such as audition scoring and tiered GMV commission need custom configuration; long rollout and heavy annual cost for small teams |
| [Moka 智能招聘](https://www.mokahr.com) | `PaidSaaS` | Subscription by recruiter seats and feature packs, typically RMB 20k–60k/year | Approx. RMB 1,700–5,000/month | Mid-size firms with high hiring volume needing resume parsing and interview workflow collaboration | Strong on recruiting funnel but probation GMV commission and host weighted scoring must live in external spreadsheets |
| [Microsoft Excel 网页免费版](https://www.microsoft.com/zh-cn/microsoft-365/free-office-online-for-the-web) | `FreeAlternative` | Free with a Microsoft account, browser-based | RMB 0 | Full formula coverage (SUMPRODUCT, IFERROR, VLOOKUP) and cross-sheet references for scorecards and commission models | Limited advanced pivot and macros online; large files load slowly |
| [WPS 表格](https://www.wps.cn) | `FreeAlternative` | Free personal edition with cloud docs and core functions | RMB 0 (personal edition) | Domestic teams needing Chinese-friendly function hints and quick distribution of host scorecards | Some advanced and array functions require membership; concurrent cross-sheet edits can conflict |
| [飞书多维表格](https://www.feishu.cn/product/base) | `FreeAlternative` | Free tier supports multi-dimensional tables, automation and kanban views | RMB 0 (free tier) | Multi-person audition scoring with auto-aggregated weighted totals and interview verdict push | Tiered commission needs nested formula fields; exported Excel formulas require re-checking |
| [Google Sheets](https://workspace.google.com/products/sheets/) | `FreeAlternative` | Free with a Google account, online collaboration and version history | RMB 0 | Cross-border live teams using QUERY and ARRAYFORMULA for commission rollups | Unstable access in mainland China; function syntax differs from Excel and needs conversion |

## 3. Sample Production Prompt — Audition weighted scoring and hiring tier

```text
In the Audition Scorecard sheet, B2:G2 hold six 0–100 scores (camera presence, script pacing, closing conversion, floor control, product explanation, interaction retention) and H2:M2 hold their weights summing to 100%. Weighted total: =IFERROR(ROUND(SUMPRODUCT(B2:G2,$H$2:$M$2),1),0). Verdict in O2: =IF(N2>=80,"建议录用",IF(N2>=65,"待复试","淘汰")). Guardrails: validate =SUM($H$2:$M$2)=1 with conditional formatting turning red otherwise, and wrap in IFERROR so blank scores never produce #VALUE! that corrupts the verdict.
```

*Get all **30 fill-in-the-blank prompts** and **3 editable Excel business worksheets** in the [free `.zip` pack](https://hiring.aichart.work/files/live-stream-anchor-1-en-pack.zip) or on [https://hr.aichart.work/compare/live-stream-anchor-1](https://hr.aichart.work/compare/live-stream-anchor-1).*
