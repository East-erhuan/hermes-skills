# 财产保险公司偿付能力数据获取

## 核心发现

**车险签单保费等分险种明细数据不在任何公开的结构化数据库中**。以下来源均无法获取：

| 数据源 | 能获取什么 | 不能获取什么 |
|--------|-----------|-------------|
| Tushare `income` / `fina_indicator` | 保险集团合并报表（母公司层面） | 子公司P&C的分险种签单保费 |
| Tushare `balancesheet` | 保险资产负债表 | 偿付能力指标 |
| 东海财富/新浪财经 | 保费收入公告摘要 | 偿付能力报告明细 |
| NFRA官网 | 行业汇总统计 | 单家公司分险种明细 |

## 唯一可行方式

各财险公司官网 → 公开信息披露 → 偿付能力信息 → 下载Q1 PDF报告 → 人工/OCR提取。

前五大财险公司偿付能力报告位置：

| 公司 | 官网 |
|------|------|
| 人保财险 | property.picc.com |
| 平安财险 | property.pingan.com |
| 太保财险 | property.cpic.com.cn |
| 国寿财险 | chinalife-p.com.cn |
| 中华联合 | property.cic.cn |
| 大地财险 | ccic-net.com.cn |

## 保险股Tushare查询备忘

保险上市公司查询 `income` 或 `fina_indicator` 时必须传 `comp_type="3"`，否则字段不匹配。但即使传了，`prem_income` 字段也通常是 null——Tushare 不存储保险公司的分保费明细。
