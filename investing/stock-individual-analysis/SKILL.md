---
name: stock-individual-analysis
description: Individual stock deep-dive for thematic investing — verify concept membership, analyze multi-year financials, compare peers, distinguish "true beneficiaries" from "concept riders", and produce tiered trading recommendations with specific price levels. Use this when the user asks "研究一下这个股票", "分析一下我的持仓", "是否是真正的受益企业", "帮我看看这只票".
---

# Individual Stock Deep-Dive Analysis

## When to Use

Use this skill when the user:
- Asks to research an individual stock ("研究一下XX", "帮我分析一下XX")
- Wants to verify whether a stock is a genuine beneficiary of a thematic concept ("是否是真正的受益企业")
- Wants to compare holdings with sector peers
- Asks for trading strategy with specific entry/exit levels
- Has a portfolio of stocks they want reviewed for thematic coherence

**Not for**: large-scale screening (use `stock-screening-b1`), industry chain mapping (use `ashare-industry-chain-mapping`), or quick data queries (use `tushare` directly).

**Two analysis modes**: Thematic stocks (robotics, AI chips, new energy) need concept verification + supply chain analysis. Non-thematic stocks (consumer goods, financials, traditional industries) skip concept verification and emphasize macro context + peer comparison + technical analysis instead. The user will typically request "宏观+微观+技术面都要有" for the latter.

## Core Methodology: Thematic Authenticity Verification

The key differentiator of a stock deep-dive is answering: **"Is this company a real beneficiary of the theme, or just a concept rider?"**

### Step 1: Concept Membership Verification (MANDATORY)

Do NOT trust surface-level concept labels. Always cross-verify:

```
1. Check Tushare concept_detail (TS tags)
2. Check EastMoney concept membership (dc_member for BK*.DC codes)
3. Check if the stock appears in specific thematic indices (人形机器人 BK1184, 创新药 BK1106, etc.)
```

**Red flag pattern**: A stock bought as a "robotics play" that doesn't appear in any robotics concept index → it's a halo effect from adjacent themes (e.g., Tesla supplier ≠ robot supplier).

### Step 2: Multi-Year Financial History

Pull financial data spanning multiple years, not just the latest quarter:

- `fina_indicator` with `start_date` going back 3-4 years
- Key fields: eps, roe, netprofit_margin, or_yoy, netprofit_yoy, bps, debt_to_assets, gross_margin
- Look for cyclical patterns (R&D investment → profit harvest cycles in pharma; capacity expansion → margin pressure in manufacturing)

**The multi-year view reveals whether performance is sustainable or one-time surges (e.g., from asset sales or license deals rather than core operations).**

**Red flag pattern**: Revenue growth < 5% but net profit growth > 500% → almost certainly one-time gains. The 153% net margin test: any margin > 100% means non-operating income dominates.

### Step 3: Peer Comparison on Uniform Metrics

Compare the target stock against 5-8 sector peers using the same Q1 metrics:

| Dimension | Key Fields |
|-----------|------------|
| Profitability | eps, roe, netprofit_margin |
| Growth | or_yoy, netprofit_yoy |
| Balance sheet | debt_to_assets, bps |
| Valuation | PB (compute from current price / bps) |

**The peer table reveals outliers**: a stock with all red metrics among all-green peers is a sector laggard, not a recovery play.

### Step 4: Thematic Authenticity Judgment

Classify each stock into one of four tiers:

| Tier | Label | Criteria |
|------|-------|----------|
| 🟢 TRUE beneficiary | Core supply chain | In concept index + revenue from theme + competitive moat |
| 🟡 HALO beneficiary | Adjacent beneficiary | Tesla/customer overlap but no direct theme revenue |
| 🟠 WEAK concept | Thin connection | In concept index but declining fundamentals + weak competitive position |
| 🔴 ZERO relevance | Unrelated | Not in any theme concept index; wrong sector entirely |

### Step 5: Strategy Recommendation with Specific Levels

For each stock, give:
- Action (hold / add / reduce / exit)
- Specific price levels for action triggers
- Risk scenarios and stop conditions
- Position sizing relative to portfolio

## Data Gathering Checklist

For each stock in the analysis, gather in parallel:

**Core (all stocks):**
```
[ ] stock_basic — company name, industry, listed date, enterprise type
[ ] stock_company — business description, employees, main business
[ ] fina_indicator (multi-year, 3-4 years back) — eps, roe, margins, growth, bps, debt
[ ] daily (recent 12 months) — price trend, volatility, volume patterns
[ ] daily_basic (recent month) — PE, PB, turnover rate, volume ratio
[ ] stk_factor (recent month) — MACD, KDJ, RSI, BOLL, CCI
[ ] research_report (recent 3 months) — analyst coverage and catalysts
```

**Thematic stocks add:**
```
[ ] concept_detail — Tushare concept tags
[ ] dc_member (for theme BK codes) — EastMoney concept membership
```

**Non-thematic stocks add (especially consumer/financial):**
```
[ ] cn_cpi — recent CPI trend for macro context
[ ] cn_pmi — manufacturing & consumer PMI sub-indices
```

**For the sector/peers:**
```
[ ] fina_indicator for 5-8 peer stocks, same period (same quarterly end_date)
[ ] dc_index or sw_daily for the sector concept board
```

## Output Format

**For thematic stocks** (concept verification needed), structure the analysis in this order:

```
1. Quick-look table: all stocks with price/cost/P&L/concept status/key metrics
2. Per-stock deep dive:
   a. Why it's (or isn't) in the theme
   b. Financial trajectory with data evidence
   c. Peer positioning
   d. Thematic authenticity judgment with tier
3. Portfolio diagnosis: what % is true theme vs. halo vs. unrelated
4. Strategy: per-stock action with specific levels
5. Optional: suggested replacements if user wants to rebalance
```

**For non-thematic stocks** (consumer, financial, traditional industries), use this structure:

```
1. 公司概况 — brief company profile table
2. 宏观环境 — sector-relevant macro (CPI/PMI for consumer, policy for financial)
3. 微观财务分析 — multi-year financial table + key findings + peer comparison table
4. 技术分析 — long-term trend (weekly), current indicators table, key price levels
5. 机构观点汇总 — recent analyst reports summary
6. 核心逻辑与风险 — bull/bear case
7. 投资策略建议 — entry/add/stop levels with specific prices
```

**Delivery:** Send a compact preview summary to WeChat (key numbers + verdict + technical signal) and attach the full markdown report as a file. This lets the user scan the gist quickly and read the full report later.

## Pitfalls

1. **Trusting labels blindly**: Tushare `concept_detail` tags are incomplete. Always cross-verify with EastMoney `dc_member` for the specific theme concept board. A stock can have "industrial 4.0" in Tushare but not appear in "人形机器人" on EastMoney → it's not a robotics play.

2. **Single-quarter myopia**: One quarter of explosive growth (e.g., +2338% net profit) often means a one-time licensing deal, not operational improvement. Always check multi-year history to distinguish structural vs. event-driven profit.

3. **Ignoring revenue when margin explodes**: Net margin > 100% in any quarter means non-operating income is the driver. Combined with flat revenue growth, this is a massive red flag for earnings quality.

4. **Stock code errors**: Users sometimes provide wrong codes (e.g., 300600 for 300660). If a stock's company profile makes no sense for the claimed theme (shipbuilding company in "robotics"?), flag it and ask the user to verify the code — don't force-fit an analysis.

5. **Missing the peer table**: Analysis without peer comparison is just a company profile, not investment research. Always include at least 5 peers on the same metrics.

6. **Vague recommendations**: "Buy on dips" is useless. Say "accumulate at 85-92 range, stop-loss below 78, target 110-120 in 6 months."

7. **Insurance companies need `comp_type="3"`**: When querying insurance stocks (601319, 601318, 601601, 601628) on Tushare `fina_indicator` or `income`, always pass `comp_type="3"` (保险). Without it, field names map to general-industry columns and `prem_income`/insurance-specific fields will be missing or wrong. Note that insurance income statements have null `prem_income` in Tushare — the premium breakdown is only in subsidiary solvency reports, not in any structured database (see `insurance-data-research` skill).

8. **WeChat file delivery quirks**: Two issues have been observed when sending report files to WeChat via `send_message`:
   - **Spaces in paths** cause "No such file or directory" errors (e.g., `/mnt/e/HERMES DOC/`). Always `cp` to `/tmp/` first, then send from there.
   - **`.md` extension may not deliver** — `.md` files sometimes fail to appear as attachments on WeChat. When this happens, send with `.txt` extension instead (`cp report.md /tmp/report.txt`). The user has expressed frustration when multiple .md send attempts fail before switching to .txt — **always use .txt on the first send attempt for WeChat file delivery**. Never retry .md multiple times before trying .txt.

9. **Quarterly data can mask full-year trends**: When analyzing consumer/industrial stocks, quarterly reports can be misleading if you don't check the full-year data. Example: 百润股份 Q1 2026 showed +8.5% revenue growth, giving a "turnaround" impression, but 2025 full-year was actually -3.4% revenue and -11.4% net profit decline. Always pull the most recent full-year (年报) data alongside the latest quarter to see the complete picture before declaring a "turnaround."

10. **Bing search is unreliable for Chinese financial research**: cn.bing.com frequently returns completely irrelevant results (e.g., US insurance ads for Japanese harmonic drive queries, game pages for Chinese insurance queries). Do NOT rely on browser-based Bing search for Chinese market data. Use Tushare MCP tools first; if data isn't in Tushare (e.g., insurance subsidiary solvency reports), be honest with the user about the limitation rather than burning iterations on failing searches.

11. **Insurance P&C solvency report data does not exist in any structured database**: Subsidiary P&C insurer solvency reports (偿付能力报告) with line-of-business signed premium data (车险签单保费) are only available as PDF documents on each insurer's website. Tushare only has parent-company consolidated financials where `prem_income` is null. NFRA.gov.cn uses JS rendering that curl cannot extract. Do not spend iterations trying to find this data programmatically — tell the user to download the PDFs and offer to extract data from them.

## Reference Files

- `references/robot-sector-classification.md` — Pre-built classification of 61 A-share robotics stocks by supply chain position (核心本体/核心零部件/感知AI/系统集成/消费机器人/泛自动化), with Japanese counterpart mapping. Use this when the user asks about robot/AI sector stocks to quickly categorize and filter without re-discovering the layers each time.

## Relationship to Other Skills

- `tushare`: Provides the data access layer. Load it if the user's request starts from raw data needs.
- `stock-screening-b1`: For broad screening; use `stock-individual-analysis` for the deep dive on screening results.
- `ashare-industry-chain-mapping`: For mapping entire supply chains; use this skill when drilling into specific stocks within that map.
