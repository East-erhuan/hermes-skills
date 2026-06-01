---
name: eastmoney-stock-data
description: "通过东方财富/腾讯财经API获取A股实时行情、日K线历史数据、概念板块成分股、公司基本信息。"
version: 1.0.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [stock, A股, data, finance, 东方财富, 腾讯, API, K线, 行情]
---

# 东方财富A股实时数据获取

通过东方财富公开的HTTP API获取A股实时行情、概念板块成分股和公司基本信息。无需API密钥，直接curl即可。

## 核心接口

### 1. 概念板块成分股（按市值排序）

```bash
# BK0963 = 商业航天板块（按需替换）
# f20 = 总市值，po=1 降序排列
curl -s -L --max-time 30 \
  -H "User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) Chrome/120.0.0.0" \
  -H "Referer: https://www.eastmoney.com/" \
  "https://push2.eastmoney.com/api/qt/clist/get?cb=&fid=f20&po=1&pz=50&pn=1&np=1&fltt=2&invt=2&fs=b:BK0963&fields=f2,f3,f12,f14,f20"
```

**参数说明：**

| 参数 | 含义 | 可选值 |
|------|------|--------|
| `fs` | 筛选条件 | `b:BK0963` = 板块成分股, `m:0+t:6` = 沪市A股, `m:0+t:13` = 深市A股 |
| `fid` | 排序字段 | `f20`=总市值, `f2`=现价, `f3`=涨跌幅, `f12`=代码 |
| `po` | 排序方向 | `0`=升序, `1`=降序 |
| `pz` | 每页条数 | 最大建议50 |
| `pn` | 页码 | 从1开始 |

**关键fields字段：**

| field | 含义 | field | 含义 |
|-------|------|-------|------|
| `f2` | 现价 | `f3` | 涨跌幅(%) |
| `f4` | 涨跌额 | `f12` | 股票代码 |
| `f14` | 股票名称 | `f15` | 最高价 |
| `f16` | 最低价 | `f17` | 开盘价 |
| `f18` | 昨收价 | `f20` | 总市值 |

**返回JSON结构：**
```json
{
  "rc": 0,
  "data": {
    "total": 298,
    "diff": [
      {"f2": 38.10, "f3": 0.71, "f12": "601698", "f14": "中国卫通", "f20": 160950000000}
    ]
  }
}
```

### 2. 公司基本信息（F10）

```bash
# SH = 上海交易所, SZ = 深圳交易所
curl -s -L --max-time 15 \
  -H "User-Agent: Mozilla/5.0" \
  "https://emweb.securities.eastmoney.com/PC_HSF10/CompanySurvey/CompanySurveyAjax?code=SH601698"
```

返回公司名称、英文名、曾用名、A股代码等基本信息。
注意：该接口可能不返回主营业务描述，如需业务详情可尝试其他F10子页面。

### 3. 搜索概念板块代码

用百度搜索 `东方财富 商业航天板块 BK` 然后在结果中提取 `BK\d{4}` 即可找到板块代码。

### 4. 搜索F10新版接口（详细信息）

```bash
# 新版F10接口，含主营业务
curl -s -L --max-time 15 \
  -H "User-Agent: Mozilla/5.0" \
  "https://emweb.securities.eastmoney.com/pc_hsf10/pages/index.html?type=web&code=SH601698&color=r#/gsjj"
```

## Python调用模板

```python
import subprocess, json

def safefloat(v):
    """安全转换，处理停牌股'-'"""
    try:
        return float(v) if v and v != '-' else 0.0
    except:
        return 0.0

def get_board_stocks(board_code="BK0963", sort_by="f20", desc=True, page_size=50):
    """获取概念板块成分股"""
    url = (
        f"https://push2.eastmoney.com/api/qt/clist/get?"
        f"cb=&fid={sort_by}&po={1 if desc else 0}"
        f"&pz={page_size}&pn=1&np=1&fltt=2&invt=2"
        f"&fs=b:{board_code}"
        f"&fields=f2,f3,f12,f14,f20"
    )
    
    result = subprocess.run(
        ["curl", "-s", "-L", "--max-time", "30",
         "-H", "User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) Chrome/120.0.0.0",
         "-H", "Referer: https://www.eastmoney.com/",
         url],
        capture_output=True, text=True, timeout=35
    )
    
    data = json.loads(result.stdout)
    stocks = []
    for s in data['data']['diff']:
        stocks.append({
            'code': str(s.get('f12', '')),
            'name': str(s.get('f14', '')),
            'price': safefloat(s.get('f2')),
            'chg_pct': safefloat(s.get('f3')),
            'market_cap': safefloat(s.get('f20'))
        })
    
    return stocks, data['data']['total']
```

## 常见坑

1. **停牌股处理**：停牌股票的 `f2`（现价）字段值为字符串 `"-"`，必须用 `safefloat()` 处理，否则直接 `float()` 会报 `ValueError`
2. **市值字段单位**：`f20` 返回值单位是**元**，要转为亿需除以 `1e8`
3. **请求头必备**：必须带 `Referer: https://www.eastmoney.com/` 和 User-Agent，否则可能被拒
4. **板块成分股数量变化**：总数 `total` 会随市场变化，分页时注意使用 `total` 值
7. **Tushare major_news 返回转义JSON**：`major_news` 返回的JSON中，`content` 字段内嵌的HTML使用多层 `\"` 转义（如 `\\\\\\\\\\\"`），Python的 `json.loads` 或 `ast.literal_eval` 难以直接解析。最佳处理方式：使用 terminal `grep -oP` 直接在原始输出文件中搜索中文关键词提取标题片段，比尝试完整解析JSON更高效可靠。
8. **北交所 920xxx 代码的市场判断**：北交所新版代码以 `92` 开头（如 920808 曙光数创），旧版以 `8` 开头。不能用 `code.startswith('9')` 判断上海市场，会错误地把 920xxx 归类为SH。正确做法：上海用 `startswith(('60', '68'))`，北交所用 `startswith(('8', '92'))`。

## 选股结果导出至交易软件

选股研究完成后，可将股票列表自动导出为通达信/同花顺可导入的文件。详见 `references/import-formats.md`。

脚本: `scripts/generate_import_files.py` — 从报告的 Markdown 表格中自动提取股票代码，生成 .blk / .xml / .txt 三套导入文件。

```bash
python3 generate_import_files.py 报告文件.md
```

## 选股报告 → 交易软件导入文件

当用户完成选股研究后，需要将股票列表导入通达信/同花顺时：

1. **格式规范** → 加载 `references/import-formats.md`（通达信 .blk 格式、同花顺 .txt 格式）
2. **自动生成** → 使用 `scripts/generate_import_files.py` 从 Markdown 报告中提取代码并生成导入文件

**关键 Pitfall**：同花顺自选股导入是 **TXT 格式**（纯6位代码，一行一个），不是 XML。曾被纠正过。

## 已知板块代码速查

| 板块名称 | 代码 | 成分股数(参考) |
|----------|------|---------------|
| **科技/AI** | | |
| 算力概念 | BK1134 | ~194 |
| 东数西算 | BK1072 | ~82 |
| AI芯片 | BK1099 | ~9 |
| 算力租赁 | BK1155 | ~103 |
| 液冷服务器 | BK1160 | ~74 |
| 信创 | BK1104 | ~245 |
| 半导体 | BK1036 | ~176 |
| 国产芯片 | BK0891 | ~375 |
| **机器人/汽车** | | |
| 机器人执行器 | BK1145 | ~35 |
| 人形机器人 | BK1184 | ~238 |
| 特斯拉概念 | BK0644 | ~213 |
| 新能源车 | BK0499 | ~189 |
| 汽车零部件 | BK0481 | ~272 |
| **航天** | | |
| 商业航天 | BK0963 | ~298 |
| 卫星互联网 | BK1002 | ~43 |
| 军工 | BK0596 | ~3773 |
| **贸易/消费** | | |
| 消费电子 | BK1009 | ~143 |
| 家电行业 | BK0456 | ~108 |
| 纺织服装 | BK0457 | ~140 |
| 光伏设备 | BK1031 | ~69 |
| **资源/避险** | | |
| 稀土永磁 | BK0539 | ~19 |
| 农业种植 | BK0501 | ~129 |
| **其他** | | |
| 茅指数 | BK0999 | — |

完整版（含更多板块及验证日期）见 `references/board-codes.md`。

## 备选数据源：腾讯财经API（日K线 + 实时行情）

当东方财富 push2 API 不可用时（如服务器环境被拦截），腾讯财经 API 是可靠的备选方案。无需认证，curl 即可。

### 日K线历史数据

```bash
# qfq = 前复权, lmt 后的数字为获取条数, 最多约 320 条
curl -s -L --max-time 15 -H "User-Agent: Mozilla/5.0" \
  "https://web.ifzq.gtimg.cn/appstock/app/fqkline/get?param=sh600276,day,,,120,qfq"
```

**返回JSON结构：**
```json
{
  "code": 0,
  "data": {
    "sh600276": {
      "qfqday": [
        ["2026-04-29", "54.830", "54.990", "55.080", "54.200", "591509.000"],
        ...
      ]
    }
  }
}
```

每条K线的字段：`[日期, 开盘, 收盘, 最高, 最低, 成交量(手)]`

**参数说明：**
- `param` 格式：`{market}{code},day,,,{条数},{复权}`
- `market`：上海用 `sh`，深圳用 `sz`
- `复权`：`qfq`=前复权，留空=不复权

### 实时行情报价

```bash
# 批量查询，逗号分隔
curl -s -L --max-time 15 -H "User-Agent: Mozilla/5.0" \
  "https://qt.gtimg.cn/q=sh600276,sz000001,sz300750"
```

返回 `v_sh600276="1~名称~代码~现价~昨收~开盘~成交量..."` 格式字符串，用 `~` 分隔。关键字段索引：

| 索引 | 含义 | 索引 | 含义 |
|------|------|------|------|
| 1 | 股票名称 | 3 | 股票代码 |
| 4 | 现价 | 5 | 昨收 |
| 6 | 开盘 | 7 | 成交量(手) |

### 代码前缀规则

| 交易所 | 市场 | 前缀 | 示例 |
|--------|------|------|------|
| 上海主板 | SH | `sh` | `sh600276` |
| 科创板 | SH | `sh` | `sh688981` |
| 深圳主板 | SZ | `sz` | `sz000001` |
| 创业板 | SZ | `sz` | `sz300750` |
| 北交所 | BJ | `bj` | `bj920808` |

### 常见坑

1. **腾讯K线API限制**：单次最多返回约320条日K线，如需更长周期需用周线(`week`)或月线(`month`)
2. **腾讯K线成交量单位**：返回值的单位是**手**（1手=100股），与东方财富一致
3. **腾讯API无CORS限制**：终端curl可直接使用，浏览器需注意跨域
4. **两种API选择策略**：先试东方财富 push2（概念板块、F10 信息更全），失败则用腾讯（K线更可靠）

## Python批量K线获取模板

```python
import subprocess, json

def get_kline_tencent(code, days=120):
    """通过腾讯API获取个股日K线（前复权）"""
    if code.startswith('6') or code.startswith('68'):
        market = 'sh'
    else:
        market = 'sz'
    
    url = f"https://web.ifzq.gtimg.cn/appstock/app/fqkline/get?param={market}{code},day,,,{days},qfq"
    
    result = subprocess.run(
        ["curl", "-s", "-L", "--max-time", "15",
         "-H", "User-Agent: Mozilla/5.0", url],
        capture_output=True, text=True, timeout=20
    )
    
    data = json.loads(result.stdout)
    stock_key = f"{market}{code}"
    klines = data.get('data', {}).get(stock_key, {}).get('qfqday', [])
    
    parsed = []
    for row in klines:
        parsed.append({
            'date': row[0],
            'open': float(row[1]),
            'close': float(row[2]),
            'high': float(row[3]),
            'low': float(row[4]),
            'volume': float(row[5])  # 手
        })
    return parsed
```
