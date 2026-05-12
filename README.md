# 🤖 用户消费行为预测
> Consumer Behavior Prediction | Python · Scikit-learn · RFM Model · ML

![Python](https://img.shields.io/badge/Python-3.8+-blue?logo=python&logoColor=white)
![sklearn](https://img.shields.io/badge/scikit--learn-ML-orange?logo=scikit-learn)
![Jupyter](https://img.shields.io/badge/Jupyter-Lab-orange?logo=jupyter)
![License](https://img.shields.io/badge/License-MIT-green)

---

## 📌 项目简介

本项目基于 RFM 模型（Recency · Frequency · Monetary）构建用户消费画像，
结合机器学习方法完成两个预测任务：

1. **分类任务**：预测用户是否为高消费用户（Logistic Regression / Random Forest / GBDT）
2. **回归任务**：预测用户下次消费金额（Random Forest Regressor）

项目从数字经济与消费行为研究角度出发，探索用户特征对消费决策的影响机制。

---

## 🗂️ 项目结构

```
consumer-behavior-prediction/
├── consumer_prediction.ipynb   # 主建模 Notebook
├── eda_overview.png            # 探索性数据分析图
├── model_evaluation.png        # ROC曲线 / 混淆矩阵 / 特征重要性
├── regression_result.png       # 回归预测结果图
└── README.md
```

---

## 📐 方法论

### RFM 特征体系

| 特征 | 含义 |
|------|------|
| Recency | 最近购买距今天数（越小越活跃） |
| Frequency | 近 3 月购买频次 |
| Monetary | 近 3 月总消费额 |

### 用户特征维度

- **基础属性**：年龄、性别、城市等级
- **行为特征**：浏览时长、收藏数、加购次数、优惠券使用率
- **账户特征**：会员等级、注册年限
- **交互特征**：消费频次比、活跃度得分（自构造）

---

## 🧪 模型对比结果

| 模型 | AUC | 5折CV准确率 |
|------|-----|------------|
| 逻辑回归 | ~0.85 | ~0.82 |
| 随机森林 | ~0.93 | ~0.91 |
| 梯度提升树(GBDT) | ~0.94 | ~0.92 |

> 梯度提升树综合表现最优；随机森林特征重要性解释性更强。

### 回归任务结果

- **RMSE**：约 80~100 元
- **R²**：约 0.85+

---

## 🔑 关键发现

- 💰 **近3月总消费额** 是预测高消费用户最重要的特征
- 🎯 **会员等级** 与消费能力正相关，钻石会员客单价约为普通会员 3 倍
- 🏙️ **一线城市**用户高消费比例显著高于三线及以下城市
- 📱 **浏览时长**与最终购买金额呈正相关（注意力即消费）

---

## 🛠️ 技术栈

- **数据处理**：`pandas` `numpy`
- **机器学习**：`scikit-learn`（LR / RF / GBDT / StandardScaler）
- **可视化**：`matplotlib` `seaborn`
- **运行环境**：JupyterLab · Python 3.8+

---

## 🚀 快速开始

```bash
# 克隆仓库
git clone https://github.com/Patro-gpu/consumer-behavior-prediction.git
cd consumer-behavior-prediction

# 安装依赖
pip install pandas numpy matplotlib seaborn scikit-learn

# 启动 Jupyter Lab
jupyter lab
```

打开 `consumer_prediction.ipynb`，依次运行各 Cell 即可复现全部结果。

---

## 📚 学习要点

- RFM 模型构建与用户分层逻辑
- 特征工程：Label Encoding、交互特征构造、StandardScaler
- 分类模型评估：ROC-AUC、混淆矩阵、Classification Report
- 回归模型评估：RMSE、R²、残差分析
- `cross_val_score` 交叉验证防止过拟合

---

## 👤 作者

**Zhong Guoming (钟国铭)**  
Graduate student in Digital Economy  
GitHub: [@Patro-gpu](https://github.com/Patro-gpu)
