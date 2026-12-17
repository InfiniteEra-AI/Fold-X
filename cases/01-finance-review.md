# 案例 01 · 大模型答卷审校｜Fold-X Max + DeepSeek Flash

[返回全部案例](../README.md) · [English](../en/cases/01-finance-review.md)

**Fold-X Max 只负责审校，逐项核对数据、公式和结论，指出证据位置，并提供修改提示词。初稿、修订和最终答卷全部由 DeepSeek Flash 生成。**

在 Finance Last Exam 的 5 个公开金融场景中，短版和详版分别作答，共 10 项任务。按同一套内部评分规则，未通过必检项的答卷计零分。 **10 项任务平均分从 28.75 提高到 87.50，提升 58.75 分。**

## DeepSeek Flash 的得分变化

| 题目 | 原答卷 | 审校后 | 变化 |
|---|---:|---:|---:|
| 短版 | 37.50 | 90.00 | +52.50 |
| 详版 | 20.00 | 85.00 | +65.00 |
| 综合 | 28.75 | 87.50 | +58.75 |

7 项提高，2 项持平，1 项下降。原答卷有 7 项因未通过必检项而得零分，审校后 10 项均通过必检项。

按各检查项直接计分时，平均分从 77.50 提高至 87.50，增加 10.00 分。总分改善主要来自修复会导致整题计零的错误。

本次对比包括审校后的重新作答。未审校组由 DeepSeek Flash 独立作答一次，审校组可根据提示修订。两组都只使用题目和预置资料。这是团队对公开任务的内部复评，满分 100 分。评分对象是整套交付文件，PDF 供阅读。

## Fold-X Max 的审校提示词

> **角色**：你是 Fold-X Max，在 DeepSeek Flash 的解题过程中担任独立审校层。只使用预置数据室、当前交付文件及可追溯计算结果；禁止联网搜索、浏览网页、搜索工具、未来信息或模型记忆作为证据。
>
> **审校**：每次只审一个原子项：交付完整性、来源锚定、活公式、公式正确性、假设合理性、假设传导、文本一致性与逐项硬门禁。
>
> **判定**：只有出现具体违规、计算错误、必须元素缺失或门禁触发时才判不通过；不得因其他检查失败而连带判定当前项失败。
>
> **修复**：全部通过则保留 DeepSeek Flash 原答案；发现问题时，把原题、原解、失败检查及证据回送 DeepSeek Flash，只修复失败部分，然后重新审校。
>
> **输出**：按检查项返回判定、证据位置、具体问题和修复建议，便于直接构造下一轮重生成请求。

## 五个场景的原题、素材与答卷

每个场景分别按短版和详版原题作答。每份 PDF 只含该场景、该版本的答卷。茅台估值的两轮任务按同一版本合在一份答卷中。

### 基金赎回冲击与减仓方案

| 版本 | 原答卷 → 审校后 | 原题与素材 | 对应答卷 |
|---|---|---|---|
| 短版 | 0.00 → 87.50 | [原题](https://github.com/MiniMax-AI/Finance-Last-Exam/blob/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/cn-redemption-shock-short/instruction.md) · [素材](https://github.com/MiniMax-AI/Finance-Last-Exam/tree/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/cn-redemption-shock-short/environment/workspace) | [短版答卷 PDF · 3 页](https://infiniteera-ai.github.io/Fold-X/assets/cases/finance-review/redemption-short.pdf) |
| 详版 | 0.00 → 87.50 | [原题](https://github.com/MiniMax-AI/Finance-Last-Exam/blob/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/cn-redemption-shock-long/instruction.md) · [素材](https://github.com/MiniMax-AI/Finance-Last-Exam/tree/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/cn-redemption-shock-long/environment/workspace) | [详版答卷 PDF · 3 页](https://infiniteera-ai.github.io/Fold-X/assets/cases/finance-review/redemption-long.pdf) |

### Meta 财报前瞻与预期差

| 版本 | 原答卷 → 审校后 | 原题与素材 | 对应答卷 |
|---|---|---|---|
| 短版 | 100.00 → 100.00 | [原题](https://github.com/MiniMax-AI/Finance-Last-Exam/blob/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/us-megacap-earnings-short/instruction.md) · [素材](https://github.com/MiniMax-AI/Finance-Last-Exam/tree/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/us-megacap-earnings-short/environment/workspace) | [短版答卷 PDF · 9 页](https://infiniteera-ai.github.io/Fold-X/assets/cases/finance-review/meta-short.pdf) |
| 详版 | 100.00 → 87.50 | [原题](https://github.com/MiniMax-AI/Finance-Last-Exam/blob/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/us-megacap-earnings-long/instruction.md) · [素材](https://github.com/MiniMax-AI/Finance-Last-Exam/tree/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/us-megacap-earnings-long/environment/workspace) | [详版答卷 PDF · 7 页](https://infiniteera-ai.github.io/Fold-X/assets/cases/finance-review/meta-long.pdf) |

### 新秀丽中国消费者调研

| 版本 | 原答卷 → 审校后 | 原题与素材 | 对应答卷 |
|---|---|---|---|
| 短版 | 0.00 → 100.00 | [原题](https://github.com/MiniMax-AI/Finance-Last-Exam/blob/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/samsonite-china-survey-short/instruction.md) · [素材](https://github.com/MiniMax-AI/Finance-Last-Exam/tree/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/samsonite-china-survey-short/environment/workspace) | [短版答卷 PDF · 22 页](https://infiniteera-ai.github.io/Fold-X/assets/cases/finance-review/samsonite-short.pdf) |
| 详版 | 0.00 → 100.00 | [原题](https://github.com/MiniMax-AI/Finance-Last-Exam/blob/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/samsonite-china-survey-long/instruction.md) · [素材](https://github.com/MiniMax-AI/Finance-Last-Exam/tree/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/samsonite-china-survey-long/environment/workspace) | [详版答卷 PDF · 19 页](https://infiniteera-ai.github.io/Fold-X/assets/cases/finance-review/samsonite-long.pdf) |

### 贵州茅台三表预测与估值

| 版本 | 原答卷 → 审校后 | 原题与素材 | 对应答卷 |
|---|---|---|---|
| 短版 | 0.00 → 75.00 | [原题 1](https://github.com/MiniMax-AI/Finance-Last-Exam/blob/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/maotai-valuation-short/steps/q1/instruction.md) · [原题 2](https://github.com/MiniMax-AI/Finance-Last-Exam/blob/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/maotai-valuation-short/steps/q2/instruction.md) · [素材](https://github.com/MiniMax-AI/Finance-Last-Exam/tree/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/maotai-valuation-short/environment/%E8%8C%85%E5%8F%B0_%E4%BB%BB%E5%8A%A1%E7%8E%AF%E5%A2%83) | [短版答卷 PDF · 39 页](https://infiniteera-ai.github.io/Fold-X/assets/cases/finance-review/maotai-short.pdf) |
| 详版 | 0.00 → 75.00 | [原题 1](https://github.com/MiniMax-AI/Finance-Last-Exam/blob/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/maotai-valuation-long/steps/q1/instruction.md) · [原题 2](https://github.com/MiniMax-AI/Finance-Last-Exam/blob/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/maotai-valuation-long/steps/q2/instruction.md) · [素材](https://github.com/MiniMax-AI/Finance-Last-Exam/tree/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/maotai-valuation-long/environment/%E8%8C%85%E5%8F%B0_%E4%BB%BB%E5%8A%A1%E7%8E%AF%E5%A2%83) | [详版答卷 PDF · 39 页](https://infiniteera-ai.github.io/Fold-X/assets/cases/finance-review/maotai-long.pdf) |

### 加拿大商业车险准备金与费率

| 版本 | 原答卷 → 审校后 | 原题与素材 | 对应答卷 |
|---|---|---|---|
| 短版 | 87.50 → 87.50 | [原题](https://github.com/MiniMax-AI/Finance-Last-Exam/blob/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/canada-commercial-auto-actuarial-short/instruction.md) · [素材](https://github.com/MiniMax-AI/Finance-Last-Exam/tree/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/canada-commercial-auto-actuarial-short/environment/input) | [短版答卷 PDF · 43 页](https://infiniteera-ai.github.io/Fold-X/assets/cases/finance-review/canada-short.pdf) |
| 详版 | 0.00 → 75.00 | [原题](https://github.com/MiniMax-AI/Finance-Last-Exam/blob/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/canada-commercial-auto-actuarial-long/instruction.md) · [素材](https://github.com/MiniMax-AI/Finance-Last-Exam/tree/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/canada-commercial-auto-actuarial-long/environment/input) | [详版答卷 PDF · 49 页](https://infiniteera-ai.github.io/Fold-X/assets/cases/finance-review/canada-long.pdf) |

[Finance Last Exam](https://financelastexam.ai/) · [主办方公开任务库](https://github.com/MiniMax-AI/Finance-Last-Exam/tree/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks)

[下一项 · 02 酒店查房](02-hotel-inspection.md)
