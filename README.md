
# 📈 数字广告营销活动 A/B Testing 数据分析与决策系统

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/)
[![Data-Analysis](https://img.shields.io/badge/Pipeline-A/B%20Testing-orange.svg)]()
[![License](https://img.shields.io/badge/License-MIT-green.svg)]()

## 📌 项目背景与核心价值
在互联网流量红利见顶的时代，精准营销与广告策略优化是提升平台营收的核心引擎。本项目基于真实的互联网数字广告投放数据（包含 58.8 万条用户行为样本），旨在通过严谨的 A/B 测试（A/B Testing）框架，评估新型广告策略对用户购买转化率（Conversion Rate）的实际影响。

亮点：
* 流量审计：主动引入 SRM（Sample Ratio Mismatch，样本比例错配）检验，排除分流系统 Bug。
* 统计学方法优化：针对离散型布尔值变量，舍弃不够严谨的 T 检验，采用卡方独立性检验（Chi-Square Test）进行显著性推断。
* 多维业务下钻：突破“实验是否显著”的单一结论，从投放时间（星期/小时）与广告暴露频次（Total Ads）维度进行多维下钻分析，挖掘黄金投放期。

---

## 📊 数据集结构概览 (Data Audit)
项目基于 `marketing_AB.csv` 数据集，包含 **588,101** 条无缺失值的真实样本：

| 字段名称 (Column) | 数据类型 (Dtype) | 业务含义 (Description) |
| :--- | :--- | :--- |
| `test group` | `str` | 实验分组：`ad` (广告组，实验组) / `psa` (公共服务宣导，对照组) |
| `converted` | `bool` -> `int` | 是否转化：`True (1)` 代表购买，`False (0)` 代表未购买 |
| `total ads` | `int` | 该用户看过该广告的总次数（暴露频次） |
| `most ads day` | `str` | 该用户看过广告次数最多的一周内某天（星期几） |
| `most ads hour` | `int` | 该用户看过广告次数最多的一天内某小时（0-23时） |

---

## 🛠️ A/B 测试分析流水线 (Pipeline)

### 第一阶段：数据清洗与类型转换
1. **特征剪裁**：移除与实验无关的无效特征（如递增索引与用户 ID）。
2. **类型优化**：将标签列 `converted` 从 `bool` 转换为 `int64`（0/1），便于计算平均值与矩阵运营。

### 第二阶段：核心流量审计 (SRM 检查)
在真实工业界中，分流系统的 Bug 会直接导致实验数据失效。该实验官方理论分流比例为 **96% (ad) : 4% (psa)**。
* **方法**：采用卡方拟合优度检验（`scipy.stats.chisquare`）验证实际样本量分布。
* **结论**：未检测到 SRM 错配（P > 0.05），证明分流引擎运行完好，实验数据具备高可信度**。

### 第三阶段：转化率推断性统计检验
* **方法**：由于转化结果为二分类离散变量，构建了 2 \times 2 列联表，采用卡方独立性检验（Chi-Square Contingency Test）代替常规 T 检验。
* **实验结果**：
  * 广告组 (ad) 转化率显著高于 PSA 对照组，相对提升度（Relative Lift）明显。
  * 卡方检验 $P \text{-value} < 0.05$（实际趋近于 0），拒绝原假设，广告策略带来了显著的购买拉动效应。

### 第四阶段：多维业务下钻 (ANOVA 多组均值检验)
为了进一步提升预算投放效率，本项目对非实验变量进行了 **单因素方差分析 (ANOVA)**：
1. 黄金投放日 (Most Ads Day)：不同星期之间的转化率存在显著差异 ($P < 0.05$)。周五表现最为强劲，是营销预算的核心倾斜对象。
2. 黄金投放时段 (Most Ads Hour)：24小时的转化率具备显著统计学差异 ($P < 0.05$)。高峰期集中在白天 10:00 - 15:00，深夜与凌晨转化效率极低。
3. **边际效益递减与广告疲劳 (Total Ads Binned)：将看广告次数进行分箱（`0-1`, `2-5`, `6-10`, `11-20`, `21-30`...）并跑 ANOVA 检验：
   * 关键洞察：用户转化率随着广告暴露次数的增加而上升，但当暴露次数超过特定阈值后，转化率增速趋缓，出现**广告疲劳（Ad Fatigue）**与边际效益递减现象。

---

## 📈 核心可视化成果
项目中包含了多个核心可视化图表（存储于 `notebooks/` 内）：
* **广告暴露次数与转化率折线图**：清晰展现转化率的上升曲线与饱和转折点。
* **一周/24小时转化率分布柱状图**：直观定位高价值与低价值的营销时段。

---

## 💡 数据驱动的商业决策建议 (Actionable Insights)

1. **全面推行新广告策略**：鉴于卡方检验极为显著，建议立刻结束实验，将全量（100%）流量切换为新型广告策略。
2. 精準时段预算动态调整（Time-based Bidding）：
   * 提高周五以及每日 **10:00 - 15:00** 之间的竞价预算（Bid Shifting），最大化捕捉高转化流量。
   * 收紧或暂停凌晨 0:00 - 6:00 的预算投放，避免无效曝光。
3. **引入频次控制（Frequency Capping）**：基于总暴露次数的分箱分析，建议对单一用户设定广告展示上限（例如每人每天不超过 20 次），防止用户产生视觉疲劳，同时优化广告主的 ROI。

---

## 🚀 项目结构
```text
├── data/
│   └── raw/
│       └── marketing_AB.csv         # 原始数据集 (58.8万行)
├── notebooks/
│   └── ab_test_analysis.ipynb       # 完整的数据清洗、统计检验、下钻分析 Notebook
└── README.md                        # 项目说明文档

```

## 🛠_ 环境配置与运行指引

1. 克隆本仓库：
```bash
git clone [https://github.com/yourusername/ab-test-analytics.git](https://github.com/yourusername/ab-test-analytics.git)
cd ab-test-analytics

```


2. 安装核心依赖库：
```bash
pip install pandas numpy scipy matplotlib seaborn

```


3. 打开 VS Code 或 Jupyter Notebook 运行 `notebooks/ab_test_analysis.ipynb`。
