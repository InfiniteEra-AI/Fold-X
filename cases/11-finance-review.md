# 案例 11 · 大模型答卷审校｜Fold-X Max + DeepSeek Flash

[返回全部案例](../README.md) · [English](../en/cases/11-finance-review.md)

**DeepSeek Flash 独立生成初稿和最终答卷。Fold-X Max 只负责审校，指出问题并提供修改提示词，所有修订都由 DeepSeek Flash 完成。**

在 Finance Last Exam 的 5 个公开金融场景中，短版和详版分别作答，共 10 项任务。按同一套内部评分规则，未通过必检项的答卷计零分。 **10 项任务平均分从 28.75 提高到 87.50，提升 58.75 分。**

[短版答卷合集 · 117 页 · PDF](https://skywalkerhm.github.io/Fold-X/assets/cases/finance-review/fold-x-max-deepseek-flash-short.pdf) · [详版答卷合集 · 118 页 · PDF](https://skywalkerhm.github.io/Fold-X/assets/cases/finance-review/fold-x-max-deepseek-flash-long.pdf)

## 同一批任务的前后对比

| 题目 | 原答卷 | 审校后 | 变化 |
|---|---:|---:|---:|
| 短版 | 37.50 | 90.00 | +52.50 |
| 详版 | 20.00 | 85.00 | +65.00 |
| 综合 | 28.75 | 87.50 | +58.75 |

7 项提高，2 项持平，1 项下降。原答卷有 7 项因未通过必检项而得零分，审校后 10 项均通过必检项。

按各检查项直接计分时，平均分从 77.50 提高至 87.50，增加 10.00 分。总分改善主要来自修复会导致整题计零的错误。

例如，基金赎回题要求计算支付赎回款后、卖出股票前的剩余空间。审校提示指出计算中混用了不同时间点的数据，DeepSeek Flash 据此统一了现金、持仓和净值的取值时点。该场景的两份答卷都从 0 分提高至 87.50 分。

本次对比包括审校后的重新作答。未审校组由 DeepSeek Flash 独立作答一次，审校组可根据提示修订。两组都只使用题目和预置资料。 这是团队对公开任务的内部复评，满分 100 分。评分对象是整套交付文件，PDF 供阅读。

## 五个场景的原题、素材与答卷

“短版”和“详版”指原题提供的指令详略。每个版本独立作答，点击对应行可查阅原题、预置素材和答卷。茅台估值包含两轮题目。

### 基金赎回冲击与减仓方案

| 题目 | 原答卷 → 审校后 | 原题 · 素材 | PDF |
|---|---|---|---|
| 短版 | 0.00 → 87.50 | [原题](https://github.com/MiniMax-AI/Finance-Last-Exam/blob/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/cn-redemption-shock-short/instruction.md) · [素材](https://github.com/MiniMax-AI/Finance-Last-Exam/tree/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/cn-redemption-shock-short/environment/workspace) | [答卷 · 3 页](https://skywalkerhm.github.io/Fold-X/assets/cases/finance-review/redemption-short.pdf) |
| 详版 | 0.00 → 87.50 | [原题](https://github.com/MiniMax-AI/Finance-Last-Exam/blob/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/cn-redemption-shock-long/instruction.md) · [素材](https://github.com/MiniMax-AI/Finance-Last-Exam/tree/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/cn-redemption-shock-long/environment/workspace) | [答卷 · 3 页](https://skywalkerhm.github.io/Fold-X/assets/cases/finance-review/redemption-long.pdf) |

### Meta 财报前瞻与预期差

| 题目 | 原答卷 → 审校后 | 原题 · 素材 | PDF |
|---|---|---|---|
| 短版 | 100.00 → 100.00 | [原题](https://github.com/MiniMax-AI/Finance-Last-Exam/blob/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/us-megacap-earnings-short/instruction.md) · [素材](https://github.com/MiniMax-AI/Finance-Last-Exam/tree/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/us-megacap-earnings-short/environment/workspace) | [答卷 · 9 页](https://skywalkerhm.github.io/Fold-X/assets/cases/finance-review/meta-short.pdf) |
| 详版 | 100.00 → 87.50 | [原题](https://github.com/MiniMax-AI/Finance-Last-Exam/blob/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/us-megacap-earnings-long/instruction.md) · [素材](https://github.com/MiniMax-AI/Finance-Last-Exam/tree/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/us-megacap-earnings-long/environment/workspace) | [答卷 · 7 页](https://skywalkerhm.github.io/Fold-X/assets/cases/finance-review/meta-long.pdf) |

### 新秀丽中国消费者调研

| 题目 | 原答卷 → 审校后 | 原题 · 素材 | PDF |
|---|---|---|---|
| 短版 | 0.00 → 100.00 | [原题](https://github.com/MiniMax-AI/Finance-Last-Exam/blob/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/samsonite-china-survey-short/instruction.md) · [素材](https://github.com/MiniMax-AI/Finance-Last-Exam/tree/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/samsonite-china-survey-short/environment/workspace) | [答卷 · 22 页](https://skywalkerhm.github.io/Fold-X/assets/cases/finance-review/samsonite-short.pdf) |
| 详版 | 0.00 → 100.00 | [原题](https://github.com/MiniMax-AI/Finance-Last-Exam/blob/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/samsonite-china-survey-long/instruction.md) · [素材](https://github.com/MiniMax-AI/Finance-Last-Exam/tree/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/samsonite-china-survey-long/environment/workspace) | [答卷 · 19 页](https://skywalkerhm.github.io/Fold-X/assets/cases/finance-review/samsonite-long.pdf) |

### 贵州茅台三表预测与估值

| 题目 | 原答卷 → 审校后 | 原题 · 素材 | PDF |
|---|---|---|---|
| 短版 | 0.00 → 75.00 | [原题 1](https://github.com/MiniMax-AI/Finance-Last-Exam/blob/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/maotai-valuation-short/steps/q1/instruction.md) · [原题 2](https://github.com/MiniMax-AI/Finance-Last-Exam/blob/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/maotai-valuation-short/steps/q2/instruction.md) · [素材](https://github.com/MiniMax-AI/Finance-Last-Exam/tree/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/maotai-valuation-short/environment/%E8%8C%85%E5%8F%B0_%E4%BB%BB%E5%8A%A1%E7%8E%AF%E5%A2%83) | [答卷 · 39 页](https://skywalkerhm.github.io/Fold-X/assets/cases/finance-review/maotai-short.pdf) |
| 详版 | 0.00 → 75.00 | [原题 1](https://github.com/MiniMax-AI/Finance-Last-Exam/blob/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/maotai-valuation-long/steps/q1/instruction.md) · [原题 2](https://github.com/MiniMax-AI/Finance-Last-Exam/blob/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/maotai-valuation-long/steps/q2/instruction.md) · [素材](https://github.com/MiniMax-AI/Finance-Last-Exam/tree/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/maotai-valuation-long/environment/%E8%8C%85%E5%8F%B0_%E4%BB%BB%E5%8A%A1%E7%8E%AF%E5%A2%83) | [答卷 · 39 页](https://skywalkerhm.github.io/Fold-X/assets/cases/finance-review/maotai-long.pdf) |

### 加拿大商业车险准备金与费率

| 题目 | 原答卷 → 审校后 | 原题 · 素材 | PDF |
|---|---|---|---|
| 短版 | 87.50 → 87.50 | [原题](https://github.com/MiniMax-AI/Finance-Last-Exam/blob/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/canada-commercial-auto-actuarial-short/instruction.md) · [素材](https://github.com/MiniMax-AI/Finance-Last-Exam/tree/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/canada-commercial-auto-actuarial-short/environment/input) | [答卷 · 43 页](https://skywalkerhm.github.io/Fold-X/assets/cases/finance-review/canada-short.pdf) |
| 详版 | 0.00 → 75.00 | [原题](https://github.com/MiniMax-AI/Finance-Last-Exam/blob/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/canada-commercial-auto-actuarial-long/instruction.md) · [素材](https://github.com/MiniMax-AI/Finance-Last-Exam/tree/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/canada-commercial-auto-actuarial-long/environment/input) | [答卷 · 49 页](https://skywalkerhm.github.io/Fold-X/assets/cases/finance-review/canada-long.pdf) |

[Finance Last Exam](https://financelastexam.ai/) · [主办方公开任务库](https://github.com/MiniMax-AI/Finance-Last-Exam/tree/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks)
