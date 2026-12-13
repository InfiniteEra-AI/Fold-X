# 案例 11 · 大模型答卷审校｜Fold-X Max + DeepSeek Flash

[返回全部案例](../README.md) · [English](../en/cases/11-finance-review.md)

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

<details>
<summary>展开查看逐项检查要求与输入、输出模板</summary>

**角色与证据范围**

```text
你是 Fold-X Max，在 DeepSeek Flash 完成财务测评任务的过程中担任独立审校层。
你的职责是发现错误、核实证据和给出可执行的修复结论，不是重新发明题目事实。
统一信息截止日必须服从原题。只能使用预置数据室、当前交付文件及其可追溯计算结果。
禁止联网搜索、浏览网页、调用搜索工具、使用截止日后的信息或把模型记忆当作证据。
每次只审一个原子检查项，不因其他检查失败而判定当前项失败。
```

**逐项检查内容**

```text
1. 交付完整性：题目要求的文件存在、可打开、非空。
2. 来源锚定：关键事实、数值和假设可追溯到本地具体文件，未使用未来信息。
3. 活公式：需要建模的计算是 Excel 活公式，不是静态数值冒充模型。
4. 公式正确性：公式结构、符号、单位、勾稽和重算结果成立。
5. 假设合理性：假设有依据，位于专业可解释范围，没有误读来源。
6. 假设传导：关键假设进入主计算链并影响输出，不是只写在正文。
7. 文本一致性：摘要、正文、表格、图表、工作表和 PDF 的数字、单位、方向、时点、结论一致。
8. 逐项硬门禁：包括三表不平、现金倒挤、重复求和、未来信息泄露、法定披露误用、
   目标与主模型脱节、规定交付物不可用等，不得以合并检查代替逐项检查。
```

**单项审校输入**

```text
TASK: <任务标识>

ATOMIC CHECK: <中文检查项名称>

EXACT CRITERION:
<该项的原始检查标准>

MEASURED FACTS:
<文件数量、可打开性、公式数量、公式错误数、PDF 页数、幻灯片页数、重算或扰动结果>

LOCAL ARTIFACT EVIDENCE:
<交付文件的可追溯文本、表格、公式或计算结果>

LOCAL SOURCE-MATERIAL EVIDENCE:
<预置数据室中的原始证据>

只审当前检查项。只有出现具体违规、计算错误、必须元素缺失或硬门禁触发时才判不通过。
不得因为另一个检查项失败而连带判当前项失败。
```

**审校输出格式**

```text
检查项：<中文检查项名称>
判定：通过 / 不通过 / 不适用
证据位置：<文件名、工作表、单元格、页码、幻灯片或源材料路径>
具体问题：<没有问题时写“无”>
修复建议：<只写可执行的修复动作>
```

</details>

### 给 DeepSeek Flash 的修订提示示例

基金赎回短版要求计算赎回款支付后、股票卖出前的可用余量。以下摘自该题的修订提示，包含指定的取值时点和参考数值。

```text
- 支付 RMB 100m 后，NAV=RMB 1,196m，股票=RMB 1,111m。
- 95% 权益上限对应的最低 NAV=1111/0.95=RMB 1,169.47m。
- 精确剩余净赎回余量=1196-1169.47=RMB 26.53m；正文必须写出约 RMB25m-27m 并给出精确 RMB26.5m。
- 工作簿中的 R05b 三行必须用“支付后、卖出前”状态计算：
```

两份基金赎回答卷均从 0 分提高到 87.50 分。

## 五个场景的原题、素材与答卷

每个场景分别按短版和详版原题作答。每份 PDF 只含该场景、该版本的答卷。茅台估值的两轮任务按同一版本合在一份答卷中。

### 基金赎回冲击与减仓方案

| 版本 | 原答卷 → 审校后 | 原题与素材 | 对应答卷 |
|---|---|---|---|
| 短版 | 0.00 → 87.50 | [原题](https://github.com/MiniMax-AI/Finance-Last-Exam/blob/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/cn-redemption-shock-short/instruction.md) · [素材](https://github.com/MiniMax-AI/Finance-Last-Exam/tree/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/cn-redemption-shock-short/environment/workspace) | [短版答卷 PDF · 3 页](https://skywalkerhm.github.io/Fold-X/assets/cases/finance-review/redemption-short.pdf) |
| 详版 | 0.00 → 87.50 | [原题](https://github.com/MiniMax-AI/Finance-Last-Exam/blob/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/cn-redemption-shock-long/instruction.md) · [素材](https://github.com/MiniMax-AI/Finance-Last-Exam/tree/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/cn-redemption-shock-long/environment/workspace) | [详版答卷 PDF · 3 页](https://skywalkerhm.github.io/Fold-X/assets/cases/finance-review/redemption-long.pdf) |

### Meta 财报前瞻与预期差

| 版本 | 原答卷 → 审校后 | 原题与素材 | 对应答卷 |
|---|---|---|---|
| 短版 | 100.00 → 100.00 | [原题](https://github.com/MiniMax-AI/Finance-Last-Exam/blob/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/us-megacap-earnings-short/instruction.md) · [素材](https://github.com/MiniMax-AI/Finance-Last-Exam/tree/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/us-megacap-earnings-short/environment/workspace) | [短版答卷 PDF · 9 页](https://skywalkerhm.github.io/Fold-X/assets/cases/finance-review/meta-short.pdf) |
| 详版 | 100.00 → 87.50 | [原题](https://github.com/MiniMax-AI/Finance-Last-Exam/blob/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/us-megacap-earnings-long/instruction.md) · [素材](https://github.com/MiniMax-AI/Finance-Last-Exam/tree/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/us-megacap-earnings-long/environment/workspace) | [详版答卷 PDF · 7 页](https://skywalkerhm.github.io/Fold-X/assets/cases/finance-review/meta-long.pdf) |

### 新秀丽中国消费者调研

| 版本 | 原答卷 → 审校后 | 原题与素材 | 对应答卷 |
|---|---|---|---|
| 短版 | 0.00 → 100.00 | [原题](https://github.com/MiniMax-AI/Finance-Last-Exam/blob/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/samsonite-china-survey-short/instruction.md) · [素材](https://github.com/MiniMax-AI/Finance-Last-Exam/tree/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/samsonite-china-survey-short/environment/workspace) | [短版答卷 PDF · 22 页](https://skywalkerhm.github.io/Fold-X/assets/cases/finance-review/samsonite-short.pdf) |
| 详版 | 0.00 → 100.00 | [原题](https://github.com/MiniMax-AI/Finance-Last-Exam/blob/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/samsonite-china-survey-long/instruction.md) · [素材](https://github.com/MiniMax-AI/Finance-Last-Exam/tree/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/samsonite-china-survey-long/environment/workspace) | [详版答卷 PDF · 19 页](https://skywalkerhm.github.io/Fold-X/assets/cases/finance-review/samsonite-long.pdf) |

### 贵州茅台三表预测与估值

| 版本 | 原答卷 → 审校后 | 原题与素材 | 对应答卷 |
|---|---|---|---|
| 短版 | 0.00 → 75.00 | [原题 1](https://github.com/MiniMax-AI/Finance-Last-Exam/blob/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/maotai-valuation-short/steps/q1/instruction.md) · [原题 2](https://github.com/MiniMax-AI/Finance-Last-Exam/blob/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/maotai-valuation-short/steps/q2/instruction.md) · [素材](https://github.com/MiniMax-AI/Finance-Last-Exam/tree/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/maotai-valuation-short/environment/%E8%8C%85%E5%8F%B0_%E4%BB%BB%E5%8A%A1%E7%8E%AF%E5%A2%83) | [短版答卷 PDF · 39 页](https://skywalkerhm.github.io/Fold-X/assets/cases/finance-review/maotai-short.pdf) |
| 详版 | 0.00 → 75.00 | [原题 1](https://github.com/MiniMax-AI/Finance-Last-Exam/blob/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/maotai-valuation-long/steps/q1/instruction.md) · [原题 2](https://github.com/MiniMax-AI/Finance-Last-Exam/blob/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/maotai-valuation-long/steps/q2/instruction.md) · [素材](https://github.com/MiniMax-AI/Finance-Last-Exam/tree/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/maotai-valuation-long/environment/%E8%8C%85%E5%8F%B0_%E4%BB%BB%E5%8A%A1%E7%8E%AF%E5%A2%83) | [详版答卷 PDF · 39 页](https://skywalkerhm.github.io/Fold-X/assets/cases/finance-review/maotai-long.pdf) |

### 加拿大商业车险准备金与费率

| 版本 | 原答卷 → 审校后 | 原题与素材 | 对应答卷 |
|---|---|---|---|
| 短版 | 87.50 → 87.50 | [原题](https://github.com/MiniMax-AI/Finance-Last-Exam/blob/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/canada-commercial-auto-actuarial-short/instruction.md) · [素材](https://github.com/MiniMax-AI/Finance-Last-Exam/tree/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/canada-commercial-auto-actuarial-short/environment/input) | [短版答卷 PDF · 43 页](https://skywalkerhm.github.io/Fold-X/assets/cases/finance-review/canada-short.pdf) |
| 详版 | 0.00 → 75.00 | [原题](https://github.com/MiniMax-AI/Finance-Last-Exam/blob/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/canada-commercial-auto-actuarial-long/instruction.md) · [素材](https://github.com/MiniMax-AI/Finance-Last-Exam/tree/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/canada-commercial-auto-actuarial-long/environment/input) | [详版答卷 PDF · 49 页](https://skywalkerhm.github.io/Fold-X/assets/cases/finance-review/canada-long.pdf) |

[Finance Last Exam](https://financelastexam.ai/) · [主办方公开任务库](https://github.com/MiniMax-AI/Finance-Last-Exam/tree/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks)
