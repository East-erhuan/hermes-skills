# A股日报生成工作流

## 触发条件

用户说"A股日报"、"今日盘面"、"市场简报"、"今天市场怎么样"、"日报"等时触发。

## 数据获取（并行调用）

以下4个 Tushare MCP 调用一次性并行发出（trade_date 用当前日期 YYYYMMDD）：

```python
# 1. 概念板块行情
dc_index(idx_type="概念板块", trade_date="20260528")

# 2. 行业板块行情
dc_index(idx_type="行业板块", trade_date="20260528")

# 3. 行业资金流向
moneyflow_ind_dc(content_type="行业", trade_date="20260528")

# 4. 全市场资金 + 指数涨跌
moneyflow_mkt_dc(trade_date="20260528")
```

可选（频率限制允许时）：
```python
# 5. 涨停数据（1次/天限制，优先用）
limit_list_d(trade_date="20260528")

# 6. 备用涨停数据（limit_list_d用尽时）
kpl_list(tag="涨停", trade_date="20260528")
```

## 数据处理

### JSON双重编码处理

DC 端点返回的数据是双重编码的 JSON：
```python
import json
with open('result.txt') as f:
    content = f.read()
outer = json.loads(content)          # MCP 响应包装
data = json.loads(outer['result'])   # 真正的数据数组
```

### 概念板块过滤

排除无意义标签，只保留有投资分析价值的概念板块：
```python
exclude_kw = ['年报', '季报', '昨日', '连板', '涨停', '跌停', '破发', '破净', 
              '百日', '百元', '预增', '预减', '扭亏', '预亏', '新股', '次新']
concept_filtered = [c for c in concept_data 
                    if not any(kw in c['name'] for kw in exclude_kw)]
```

### 关键字段映射

| 字段 | 含义 | 来源 |
|------|------|------|
| `pct_change` | 涨跌幅(%) | dc_index |
| `leading` | 领涨股 | dc_index |
| `up_num` / `down_num` | 涨跌家数 | dc_index |
| `total_mv` | 总市值 | dc_index |
| `turnover_rate` | 换手率 | dc_index |
| `net_amount` | 主力净流入(元) | moneyflow_ind_dc |
| `net_amount_rate` | 净流入占比(%) | moneyflow_ind_dc |
| `close_sh` / `pct_change_sh` | 上证收盘/涨幅 | moneyflow_mkt_dc |
| `close_sz` / `pct_change_sz` | 深成指收盘/涨幅 | moneyflow_mkt_dc |

## 报告模板

报告结构（六段式）：

### 一、盘面全景
- 一句话定性描述
- 指数涨跌（上证、深成指）
- 全市场资金情况（主力净流出/入、超大单/大单/中单/小单分布）
- 概念板块涨跌比

### 二、主线板块分析（2-3条主线）
- 每条主线：涨幅 + 资金流向 + 领涨股 + 逻辑解读
- 用表格呈现关键数据
- 说明板块内部结构（如"通信设备是唯一百亿级流入行业"）

### 三、冷门板块
- 逆势下跌的板块及其逻辑
- 如有"昨日热点今日领跌"的情况，特别标注（反映轮动速度）

### 四、资金流向信号
- 3个最大流入行业 + 3个最大流出行业
- 解释资金流向背后的含义（如"半导体整体资金净流出但板块涨，说明内部切换"）

### 五、主题赛道速览
- 覆盖用户关注的核心赛道（CPO、半导体、机器人、算力、AI、新能源、军工、创新药等）
- 按涨跌幅排序的表格：赛道名、涨跌幅、涨跌比、领涨股、定性（🔥强/⬆偏强/→中性/↓弱）

### 六、综合判断
- 一句话定性
- 2-3个值得注意的变化或信号
- 不预测明天，只描述当下状态和风格切换迹象

## 交付方式

1. 完整版保存为 `E:\HERMES DOC\A股日报_YYYYMMDD.md`
2. 精简版通过微信发送（send_message target=weixin）
3. 微信版控制在 1500 字以内，突出主线 + 关键信号，省略详细表格

## 常见坑

1. **index_daily 当天返回空**：直接用 moneyflow_mkt_dc 里的指数数据
2. **limit_list_d 每天1次**：优先用它，用完用 kpl_list，都拿不到则标注"数据未获取"
3. **dc_index 数据量很大**（400+概念板块）：输出到临时文件后用 Python 处理，不要直接在对话中操作
4. **微信发送可能限流**：遇到 rate limited 错误等 3-5 秒重试
5. **moneyflow_mkt_dc 的 net_amount 单位是元**：除以 1e8 转亿
