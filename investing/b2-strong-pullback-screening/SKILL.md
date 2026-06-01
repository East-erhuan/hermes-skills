---
name: b2-strong-pullback-screening
description: "B2 强势回调选股策略：在牛市中寻找上升趋势股的回调买点。趋势确认→回调识别→支撑企稳→综合评分。与 B1（底部反转）互补。"
version: 1.0.0
author: Hermes Agent
metadata:
  hermes:
    tags: [stock, A股, screening, B2, 强势回调, 牛市策略]
    related_skills: [b1-screening-workflow, eastmoney-stock-data]
---

# B2 强势回调选股策略

在强势市场（上升趋势）中，寻找正在缩量回调、回踩均线支撑的强势股。

## 核心理念

> **在上升趋势的股票中，找到正在缩量回调、回踩均线支撑的标的，顺势买入。**

## B1 vs B2 对比

| 维度 | B1（弱势/震荡市） | B2（强势市） |
|------|:--:|:--:|
| 价格位置 | 低位 ≤65%分位 | 中高位 >60%分位 |
| 趋势方向 | 底部放量启动 | 上升趋势中的正常回调 |
| 核心逻辑 | 抄底反转 | 顺势低吸 |
| 量能特征 | 放量 3x 启动 | 缩量回调企稳 |
| 止损参考 | 起涨点 | MA60 均线 |

## 四层筛选逻辑

### 第1层：趋势确认（30分）
- 收盘价 > MA60（中期多头）
- MA20 > MA60（均线多头排列）
- 120日价格位阶 > 60%

### 第2层：回调识别（25分）
- 近30日高点回调幅度：5% ~ 18%
- 回调天数 ≥ 3 天（加分）
- 回调期成交量萎缩

### 第3层：支撑企稳（25分）
- 当前价 ≈ MA20（±3%以内，10分）
- 近3日单日跌幅 < 3%（8分）
- 当日成交量 < 20日均量（7分）

### 第4层：综合评分
- 趋势强度 30% + 回调质量 25% + 支撑力度 25% + 连跌加分 5%
- ≥70分：推荐；≥80分：强烈推荐

## 完整工作流

```
Step 1: 用 bak_daily 分批获取全量快照（每批200只）
Step 2: 初筛：非ST、vol>0、turn_over>3%、total_mv>30亿
Step 3: 对候选股批量获取日K线（~120日，每次5-8只）
Step 4: 运行 B2 算法（趋势+回调+支撑+评分）
Step 5: 按评分排序输出
```

## B2 算法核心代码

```python
def analyze_b2(code, klines):
    closes = [k['close'] for k in klines]
    vols = [k['vol'] for k in klines]
    pcts = [k['pct_chg'] for k in klines]
    
    # 计算均线
    ma20 = compute_ma(closes, 20)
    ma60 = compute_ma(closes, 60)
    
    c = closes[-1]; m20 = ma20[-1]; m60 = ma60[-1]
    trend = m60 and m20 and c > m60 and m20 > m60
    
    # 120日价格位阶
    c120 = closes[-120:]
    pos = (c - min(c120)) / (max(c120) - min(c120)) * 100
    
    # 30日回调幅度
    hi30 = max(closes[-30:])
    pb = (hi30 - c) / hi30 * 100
    
    # 量比、MA20距离、近期最大跌幅、连跌天数
    vr = vols[-1] / (sum(vols[-20:]) / 20)
    m20d = abs(c - m20) / m20 * 100
    md = max([abs(x) for x in pcts[-3:] if x < 0] or [0])
    dd = 连续下跌天数
    
    # 评分
    score = 0
    if trend: score += 30
    if pos > 60: score += 15
    if 5 <= pb <= 18: score += 25
    if m20d <= 3: score += 10
    if md < 3: score += 8
    if vr < 1: score += 7
    if dd >= 3: score += 5
    return score
```

## 已验证结果（2026-05-08）

| 排名 | 代码 | 评分 | 回调 | 核心亮点 |
|:--:|------|:--:|------|------|
| ⭐1 | 000688.SZ | 85 | -11.6% | 紧贴MA20(0.9%), 连跌3天 |
| 2 | 000973.SZ | 77 | -6.6% | 缩量(0.89), 位阶88% |
| 3 | 000534.SZ | 70 | -14.3% | 深回调, 位阶71% |

## 常见问题

1. **B2 vs B1 如何选择** — 强势市用 B2，震荡/弱市用 B1
2. **回调幅度过深** — >18% 可能趋势已破坏，降分处理
3. **量比偏高** — 放量下跌需警惕，缩量回调才是健康信号
4. **贴近 MA20** — 这是最关键的支撑确认信号
