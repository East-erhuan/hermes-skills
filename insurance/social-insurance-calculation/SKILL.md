---
name: social-insurance-calculation
description: Calculate 五险一金 (social insurance + housing fund) contributions for Chinese employees. Use when the user needs to compute monthly social insurance payments, do retroactive contribution estimation (社保补缴测算), or build contribution projection models from salary data.
---

# Social Insurance Calculation (五险一金测算)

## When to use
- User asks to calculate 五险一金 from salary data
- User needs 社保补缴测算 (retroactive contribution estimation)
- User needs to verify if historical contributions were correct against regional base amounts
- User wants to project future social insurance costs

## Core formula

```
缴费基数 = clamp(应发工资, 当地下限, 当地上限)
单险种缴费 = 缴费基数 × 缴费比例
```

### Contribution rates — MUST use per-province rates, NOT a single national table

**CRITICAL**: There is no single "national standard" rate table. Key differences by province:

| 省份 | 养老(企) | 医疗(企) | 失业(企/个) | 工伤(企) | 特殊说明 |
|------|:------:|:------:|:------:|:------:|------|
| **浙江/宁波** | **14%** | 9.5%/9% | 0.5%/0.5% | 0.4% | ⚠️ 养老全国最低,不是16% |
| 北京 | 16% | 9.8% | 0.5%/0.5% | 0.4% | 2023年医疗从10.8%降至9.8% |
| 天津 | 16% | 10% | 0.5%/0.5% | 0.4% | |
| 内蒙古 | 16% | 7.5% | 0.5%/0.5% | 0.4% | 医疗全国较低 |
| 四川 | 16% | 8% | **0.6%/0.4%** | 0.4% | 失业比例独特 |
| 山东/山西/河北/河南/陕西 | 16% | 8% | **0.7%/0.3%** | 0.4% | 失业个人0.3%非0.5% |
| 青岛(计划单列) | 16% | 8.5% | 0.7%/0.3% | 0.4% | 医疗独立于山东 |
| 江苏 | 16% | 8% | 0.5%/0.5% | 0.4% | |
| 住房公积金 | 个人=公司 | 5~12% | — | — | 单位选定比例,各地上下限不同 |

**生育保险**: 全国各省2020年前后已全部并入职工医保,费率=0。

**工伤保险**: 保险行业通常按二类行业,基准约0.4%。部分省份有阶段性降费(在基准上打折)。

**失业保险**: 全国执行阶段性降费总费率1%,延续至2025年底。但企业/个人分摊比例各省不同:
- 0.7%/0.3%: 山东/山西/河北/河南/陕西/青岛
- 0.6%/0.4%: 四川
- 0.5%/0.5%: 北京/天津/内蒙古/江苏/浙江/宁波

Full verified rate table: see `references/contribution-rates.md`.

### Base amount determination

Each province/city publishes annual 缴费基数上下限 (upper/lower limits). Key rule: **基数调整通常在每年7月,上半年沿用旧基数,下半年用新基数**. The year-month mapping:

| 薪酬月份 | 适用基数 |
|----------|---------|
| YYYY-01 ~ YYYY-06 | (YYYY-1)年度基数 |
| YYYY-07 ~ YYYY-12 | YYYY年度基数 |

Some provinces adjust in different months (e.g., 山东 in September, 江苏 in October, 浙江 in October). Always check the actual adjustment month for each province.

### Five insurances may have DIFFERENT bases

In many provinces, 医疗保险 and 生育保险 have independent base amounts that differ from 养老/失业/工伤. This is a critical pitfall — do NOT assume all five insurances share one base. At minimum track:
- 养老/失业/工伤 share one base (全省全口径社平工资 × 60%~300%)
- 医疗/生育 may have a separate base (often city-level, not provincial)
- 公积金 has its own independent base (lower = minimum wage, upper = 3× average wage)

## Workflow

### Step 1: Identify regions and time range from salary data
- Extract unique 二级机构 (province) and 三级机构 (city) from the salary file
- Extract date range (薪酬月份 column)
- Count rows and verify column mappings

### Step 2: Build base table
- Collect annual social insurance bases for each province/city from 人社厅 announcements
- Structure: `{province: {year: [(start_month, end_month, 养老下限, 养老上限, 医疗下限, 医疗上限, 失业下限, 失业上限, 公积金下限, 公积金上限), ...]}}`
- Mark 预估 (estimated) entries clearly for future years not yet announced
- For plan-specific cities (计划单列市: 青岛, 宁波, 厦门, 深圳, 大连), treat as separate entities

### Step 3: Run calculation
- For each salary row, parse 年月 from 薪酬月份
- Look up the correct base period by matching month to the (start, end) range
- Clamp 应发工资 to [下限, 上限] for each insurance type independently
- Apply rates to each calculated base
- Output both 个人 and 公司 portions

### Step 4: Generate output

Append calculation columns to the right of original data in Excel. **Default output structure MUST separate 五险 from 公积金**, like this:

```
BL-BO  基数（养老/医疗/失业/公积金）
BP-BR  个人明细（养老/医疗/失业）
BS     个人五险小计（养老+医疗+失业）
BT     公积金个人
BU     个人合计（BS+BT）
BV-BZ  公司明细（养老/医疗/失业/工伤/生育）
CA     公司五险小计（养老+医疗+失业+工伤+生育）
CB     公积金公司
CC     公司合计（CA+CB）
CD     五险一金合计（BU+CC）
CE     备注
```

If the user previously received a merged-format version（五险+公积金合在一起）, save the new split-format version to a **different filename** — never overwrite the old one, as the user needs it for cross-checking.

- Provide per-province summary statistics with four sub-figures: 个人五险, 个人公积金, 公司五险, 公司公积金
- Flag rows with anomalies (zero salary, missing region data, estimated bases)

## Pitfalls

### Pitfall 1: Same 7-month split does NOT apply to all provinces
Different provinces adjust bases in different months. 山东 adjusts in August/September, 江苏 in October, 浙江 in October, etc. Always check the specific province's announcement.

### Pitfall 2: Medical insurance base ≠ pension base
Many cities publish separate medical insurance bases. Using the pension base for medical calculations will produce incorrect results. Always look up both.

### Pitfall 3: Housing fund base is independent
公积金上限 = 上年度职工月均工资 × 3倍, but the specific average wage used may differ from the social insurance average wage. 公积金下限 = 当地最低工资, not 60% of average wage.

### Pitfall 4: 2025-2026 data is estimates
As of May 2026, most provinces have NOT published their 2025 July H2 adjustment yet, and all of 2026 is estimate. Always flag these clearly.

### Pitfall 5: 计划单列市 have independent bases
青岛, 宁波, 厦门, 深圳, 大连 often publish their own social insurance bases that differ from their parent province. Treat them as separate entities in the base table.

### Pitfall 6: BJ-domiciled stocks are NOT Shanghai stocks
When writing any script that maps stock codes to exchanges, stocks starting with 92 (e.g., 920808) are 北交所, not 上海. Use market code `0` for 通达信, `BJ` for 同花顺.

### Pitfall 7: Never overwrite old output when changing format
When the user asks to change the output column structure (e.g., from merged 五险+公积金 to split), save the new version to a **different filename**. Users typically want the old data for cross-checking. If unsure, ask.

## Reference files
- `references/contribution-rates.md` — **Verified per-province contribution rate breakdown** (养老/医疗/失业/工伤/生育) for all 13 provinces/municipalities. Includes the critical finding that 浙江/宁波 养老保险 is 14% (not 16%).
- `references/base-table-example.md` — Example of the base table data structure with 山东 and 北京 as worked examples
- `references/output-column-structure.md` — **Standard Excel output column layout** (19 columns: base→personal detail→personal subtotals→company detail→company subtotals→grand total). Use this as the template when appending calculation results to a salary spreadsheet.
- `scripts/social-insurance-calculator.py` — Reusable calculator function with embedded rate tables. Import `calculate_row()` to process individual salary rows.
