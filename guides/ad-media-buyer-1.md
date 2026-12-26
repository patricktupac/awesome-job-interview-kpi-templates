# 2026 Paid Media Buyer Interview Score & Net-ROAS Bonus Excel Template

> **中文对照 / Chinese Edition**: [2026 千川信息流投手面试评分与净ROI提成 Excel 模板](https://hr.aichart.work/compare/ad-media-buyer-1)  
> **Industry Hub**: [English Directory](https://hiring.aichart.work/industry/ad-media-buyer/) · [中文行业目录](https://hr.aichart.work/industry/ad-media-buyer) · **Updated**: `2026-12-26`

## Quick Links & Free Excel Playbooks

- **Full Interactive Comparison & Prompt Matrix (EN)**: https://hiring.aichart.work/compare/ad-media-buyer-1/
- **Direct Download — English Excel Workbook + SOP (`.zip`)**: https://hiring.aichart.work/files/ad-media-buyer-1-en-pack.zip
- **中文完整对比 + 夸克网盘 / Excel 业务底表包（31 条指令）**: https://hr.aichart.work/compare/ad-media-buyer-1

## 1. Workflow Bottleneck & Cost-Saving Verdict

Most SMBs hire media buyers on gut feel and pay bonuses on gross spend, so inflated resumes pass and loss-making accounts still earn commission. Enterprise recruiting SaaS costs tens of thousands a year yet cannot be reshaped to match ad-ops bonus logic, pushing teams back to error-prone manual spreadsheets.

**Recommended Stack**: Three linked sheets: an interview scorecard weighting 32 criteria via SUMPRODUCT with IF grading; a net-ROAS bonus sheet gating tiered commission on net GMV divided by ad spend using IFS or VLOOKUP; and a 30/60/90-day KPI sheet with IFERROR zero-division guards and auto retention verdicts.

**中文选型结论**：三张联动表：①面试评分表按32项细则加权，用SUMPRODUCT算总分并IF分级；②净ROI提成表以净ROI=净GMV/广告费为门槛，阶梯提成用IFS或VLOOKUP查表；③KPI考核表用IFERROR防除零，30/60/90天自动判定留用。

## 2. Verified Paid SaaS vs. Free & Open-Source Alternatives

| Tool | Tier | License / Plan | Monthly Cost | Best For | Key Trade-off |
| :--- | :--- | :--- | :--- | :--- | :--- |
| [北森招聘绩效云](https://www.beisen.com) | `PaidSaaS` | Enterprise annual subscription priced by modules and headcount, typically tens of thousands RMB per year for recruiting plus performance | Approx. RMB 3,000–15,000 per month for a 50-person team | Companies with 50+ staff needing multi-role recruiting pipelines linked to performance reviews | Overkill and costly for small teams; ad-ops net-ROAS bonus logic needs custom development and formulas stay opaque |
| [Moka 智能招聘](https://www.mokahr.com) | `PaidSaaS` | Annual subscription by recruiter seats, standard plan roughly RMB 10,000–30,000 per year | Approx. RMB 800–2,500 per month | Growing teams with steady hiring volume needing resume parsing and interview workflow collaboration | Strong on recruiting workflow but lacks net-ROAS bonus and probation KPI calculation, requiring a separate spreadsheet |
| [Microsoft Excel 网页免费版](https://www.microsoft.com/zh-cn/microsoft-365/free-office-online-for-the-web) | `FreeAlternative` | Free with a Microsoft account online, including common functions and conditional formatting | RMB 0 | Teams needing SUMPRODUCT, IFS and IFERROR with existing Excel habits | Web version lacks some advanced features and macros; large files collaborate more slowly |
| [WPS 表格](https://www.wps.cn) | `FreeAlternative` | Free personal edition with common formulas, pivot tables and templates | RMB 0 (premium features extra) | Local Chinese SMB teams; high formula compatibility with Excel for distributing scorecards | Some newer functions differ by version; cross-device collaboration is weaker than online docs |
| [飞书多维表格](https://www.feishu.cn/product/base) | `FreeAlternative` | Free plan supports multi-dimensional tables, formula fields and automation within seat limits | RMB 0 | Multi-interviewer scoring collaboration, auto roll-up and bonus dashboards | Formula syntax differs from Excel; complex tiered commission must be rewritten as formula fields |
| [Google Sheets](https://workspace.google.com/products/sheets/) | `FreeAlternative` | Free with full functions including SUMPRODUCT, IFS, IFERROR and QUERY | RMB 0 | Cross-border ad teams and overseas collaboration with high Excel formula compatibility | Access in China needs network conditions; enterprise permission control requires paid Workspace |

## 3. Sample Production Prompt — Interview Scorecard Weighted Total & Hiring Grade

```text
In the Interview Scorecard sheet, column A holds candidate names, columns B–F hold weighted scores from five interviewers across 32 criteria (0–5 each), and row 1 holds weights. Use H2=SUMPRODUCT(B2:F2,$B$1:$F$1)/SUM($B$1:$F$1)*20 to convert the 5-point scale into a 100-point total, then I2=IF(H2>=80,"Hire",IF(H2>=65,"Second Round","Reject")). Wrap the total in IFERROR(...,0) to prevent #DIV/0! when the weight row is blank, and lock the weight row with absolute references so copied formulas never drift.
```

*Get all **31 fill-in-the-blank prompts** and **3 editable Excel business worksheets** in the [free `.zip` pack](https://hiring.aichart.work/files/ad-media-buyer-1-en-pack.zip) or on [https://hr.aichart.work/compare/ad-media-buyer-1](https://hr.aichart.work/compare/ad-media-buyer-1).*
