# 📦 电商备货预测分析系统

基于 **Facebook Prophet** 时间序列模型，对电商平台多 SKU 历史销售数据进行建模分析，自动生成未来7天销售预测及库存管理建议。

---

## 🌟 项目亮点

- **多 SKU 批量建模**：一次性为 21 个商品品类自动训练独立 Prophet 模型
- **趋势 + 季节性分解**：捕捉周季节性与年季节性，识别真实销售规律
- **风险分级评估**：将 SKU 划分为低/中/高风险，辅助决策优先级排序
- **智能库存建议**：基于预测偏差自动生成增货/减货操作建议
- **丰富可视化**：每个 SKU 生成预测曲线图 + 趋势分解图，汇总仪表盘

---

## 📁 目录结构

```
inventory-forecast/
├── Prophet电商销售预测分析.ipynb   # 主分析 Notebook
├── data/
│   └── 电商销售数据.xlsx           # 原始销售数据
├── images/
│   ├── inventory_analysis_summary.png          # 总览汇总图
│   ├── prophet_analysis/                        # 各 SKU 预测曲线图
│   │   └── prophet_analysis_<SKU名>.png
│   └── prophet_components/                      # 各 SKU 趋势分解图
│       └── prophet_components_<SKU名>.png
├── requirements.txt                # Python 依赖
└── README.md
```

---

## 🚀 快速开始

### 1. 克隆仓库

```bash
git clone https://github.com/huhu1123213/inventory-forecast.git
cd inventory-forecast
```

### 2. 安装依赖

```bash
pip install -r requirements.txt
```

> **注意**：Prophet 在 Windows 上安装需要先安装 `pystan`，建议使用 conda 环境：
> ```bash
> conda install -c conda-forge prophet
> ```

### 3. 运行分析

```bash
jupyter notebook Prophet电商销售预测分析.ipynb
```

按顺序执行所有 Cell 即可完成完整分析流程。

---

## 📊 分析流程

```
步骤1: 数据加载与探索分析
    ↓
步骤2: 数据预处理（格式转换 / 异常值清洗）
    ↓
步骤3: Prophet 模型构建（每个 SKU 独立建模）
    ↓
步骤4: 可视化分析（预测图 + 分解图）
    ↓
步骤5: 预测结果深度分析（趋势 / 风险 / 置信区间）
    ↓
步骤6: 库存管理建议（增货 / 减货 / 安全库存）
```

---

## 📈 数据说明

| 字段 | 说明 |
|------|------|
| Date | 销售日期 |
| SKU  | 商品名称（如：iPhone 14、华为P50 等） |
| Sales | 当日销售数量 |

数据覆盖 **21 个商品 SKU**，包括手机、平板、耳机、充电器、电脑等品类。

---

## 🔍 核心 SKU 列表

| 品牌 | 商品 |
|------|------|
| 苹果 | iPhone 14、iPad Air、苹果手表、苹果充电器、苹果数据线 |
| 华为 | 华为P50、华为平板、华为手表、华为耳机、华为充电器、华为数据线 |
| 小米 | 小米手机、小米手环、小米耳机、小米充电器 |
| 联想/戴尔 | 联想笔记本、戴尔电脑 |
| 通用配件 | 蓝牙耳机、机械键盘、无线鼠标 |

---

## 🛠 技术栈

| 技术 | 版本 | 用途 |
|------|------|------|
| Python | 3.8+ | 主要语言 |
| Prophet | 1.1+ | 时间序列预测模型 |
| Pandas | 1.5+ | 数据处理 |
| Matplotlib | 3.6+ | 静态可视化 |
| Seaborn | 0.12+ | 统计图表 |
| Plotly | 5.10+ | 交互式图表 |
| Jupyter | - | 分析环境 |

---

## 📋 输出结果示例

### 预测趋势图
每个 SKU 生成包含历史数据、预测值和95%置信区间的完整趋势图：

![inventory_analysis_summary](images/inventory_analysis_summary.png)

### 分析结论
- **风险分布**：低风险 / 中风险 / 高风险 SKU 占比
- **趋势分布**：上升趋势 vs 下降趋势 SKU 数量
- **库存建议**：针对每个 SKU 的具体增减货操作建议
- **异常预警**：趋势变化超过 50% 的 SKU 自动预警

---

## 📄 License

MIT License © 2026
