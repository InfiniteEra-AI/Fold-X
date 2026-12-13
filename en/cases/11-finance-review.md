# Case 11 · Reviewing LLM outputs — Fold-X Max + DeepSeek Flash

[All cases](../README.md) · [中文版](../../cases/11-finance-review.md)

**DeepSeek Flash wrote the first drafts, made all revisions and produced the final submissions. Fold-X Max served only as a reviewer, flagging problems and supplying prompts for revision.**

The five public Finance Last Exam scenarios each have a brief and a detailed prompt. We scored all ten tasks independently under the same internal rules. Failing a mandatory check gave that submission a zero. **The mean score across ten tasks rose from 28.75 to 87.50, a gain of 58.75 points.**

[Brief submissions · 117 pages · PDF](https://skywalkerhm.github.io/Fold-X/assets/cases/finance-review/fold-x-max-deepseek-flash-short.pdf) · [Detailed submissions · 118 pages · PDF](https://skywalkerhm.github.io/Fold-X/assets/cases/finance-review/fold-x-max-deepseek-flash-long.pdf)

## How the scores changed

| Prompt | First draft | After review | Change |
|---|---:|---:|---:|
| Brief | 37.50 | 90.00 | +52.50 |
| Detailed | 20.00 | 85.00 | +65.00 |
| Overall | 28.75 | 87.50 | +58.75 |

Seven scores rose, two held steady and one fell. Seven initial submissions scored zero after mandatory checks. All ten final submissions passed those checks.

Before applying the zero-score rule, the mean rose from 77.50 to 87.50, a gain of 10.00 points. Most of the overall gain came from resolving issues that would have invalidated an entire submission.

For example, the fund task asked how much more could be redeemed after payment but before selling stocks. The review flagged figures from different points in time. DeepSeek Flash aligned cash, holdings and net asset value to the same point. Both submissions for that scenario rose from 0 to 87.50.

The baseline used a single DeepSeek Flash attempt. The reviewed workflow allowed revisions in response to the review prompts. Both used only the supplied tasks and source files. The Fold-X team scored the complete deliverables on a 100-point scale. The PDFs are reading copies.

## Original prompts, source files and submissions

Brief and detailed refer to the amount of guidance in the original prompts. Each version was answered independently. Each row links to its prompt, source files and submission. The Moutai task has two stages.

### Fund redemption and portfolio sales

| Prompt | First draft → reviewed | Prompt · Source files | PDF |
|---|---|---|---|
| Brief | 0.00 → 87.50 | [Prompt](https://github.com/MiniMax-AI/Finance-Last-Exam/blob/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/cn-redemption-shock-short/instruction.md) · [Source files](https://github.com/MiniMax-AI/Finance-Last-Exam/tree/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/cn-redemption-shock-short/environment/workspace) | [Answer · 3 pp.](https://skywalkerhm.github.io/Fold-X/assets/cases/finance-review/redemption-short.pdf) |
| Detailed | 0.00 → 87.50 | [Prompt](https://github.com/MiniMax-AI/Finance-Last-Exam/blob/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/cn-redemption-shock-long/instruction.md) · [Source files](https://github.com/MiniMax-AI/Finance-Last-Exam/tree/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/cn-redemption-shock-long/environment/workspace) | [Answer · 3 pp.](https://skywalkerhm.github.io/Fold-X/assets/cases/finance-review/redemption-long.pdf) |

### Meta pre-earnings analysis

| Prompt | First draft → reviewed | Prompt · Source files | PDF |
|---|---|---|---|
| Brief | 100.00 → 100.00 | [Prompt](https://github.com/MiniMax-AI/Finance-Last-Exam/blob/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/us-megacap-earnings-short/instruction.md) · [Source files](https://github.com/MiniMax-AI/Finance-Last-Exam/tree/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/us-megacap-earnings-short/environment/workspace) | [Answer · 9 pp.](https://skywalkerhm.github.io/Fold-X/assets/cases/finance-review/meta-short.pdf) |
| Detailed | 100.00 → 87.50 | [Prompt](https://github.com/MiniMax-AI/Finance-Last-Exam/blob/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/us-megacap-earnings-long/instruction.md) · [Source files](https://github.com/MiniMax-AI/Finance-Last-Exam/tree/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/us-megacap-earnings-long/environment/workspace) | [Answer · 7 pp.](https://skywalkerhm.github.io/Fold-X/assets/cases/finance-review/meta-long.pdf) |

### Samsonite consumer survey in China

| Prompt | First draft → reviewed | Prompt · Source files | PDF |
|---|---|---|---|
| Brief | 0.00 → 100.00 | [Prompt](https://github.com/MiniMax-AI/Finance-Last-Exam/blob/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/samsonite-china-survey-short/instruction.md) · [Source files](https://github.com/MiniMax-AI/Finance-Last-Exam/tree/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/samsonite-china-survey-short/environment/workspace) | [Answer · 22 pp.](https://skywalkerhm.github.io/Fold-X/assets/cases/finance-review/samsonite-short.pdf) |
| Detailed | 0.00 → 100.00 | [Prompt](https://github.com/MiniMax-AI/Finance-Last-Exam/blob/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/samsonite-china-survey-long/instruction.md) · [Source files](https://github.com/MiniMax-AI/Finance-Last-Exam/tree/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/samsonite-china-survey-long/environment/workspace) | [Answer · 19 pp.](https://skywalkerhm.github.io/Fold-X/assets/cases/finance-review/samsonite-long.pdf) |

### Kweichow Moutai financial model and valuation

| Prompt | First draft → reviewed | Prompt · Source files | PDF |
|---|---|---|---|
| Brief | 0.00 → 75.00 | [Prompt 1](https://github.com/MiniMax-AI/Finance-Last-Exam/blob/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/maotai-valuation-short/steps/q1/instruction.md) · [Prompt 2](https://github.com/MiniMax-AI/Finance-Last-Exam/blob/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/maotai-valuation-short/steps/q2/instruction.md) · [Source files](https://github.com/MiniMax-AI/Finance-Last-Exam/tree/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/maotai-valuation-short/environment/%E8%8C%85%E5%8F%B0_%E4%BB%BB%E5%8A%A1%E7%8E%AF%E5%A2%83) | [Answer · 39 pp.](https://skywalkerhm.github.io/Fold-X/assets/cases/finance-review/maotai-short.pdf) |
| Detailed | 0.00 → 75.00 | [Prompt 1](https://github.com/MiniMax-AI/Finance-Last-Exam/blob/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/maotai-valuation-long/steps/q1/instruction.md) · [Prompt 2](https://github.com/MiniMax-AI/Finance-Last-Exam/blob/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/maotai-valuation-long/steps/q2/instruction.md) · [Source files](https://github.com/MiniMax-AI/Finance-Last-Exam/tree/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/maotai-valuation-long/environment/%E8%8C%85%E5%8F%B0_%E4%BB%BB%E5%8A%A1%E7%8E%AF%E5%A2%83) | [Answer · 39 pp.](https://skywalkerhm.github.io/Fold-X/assets/cases/finance-review/maotai-long.pdf) |

### Canadian commercial auto reserving and pricing

| Prompt | First draft → reviewed | Prompt · Source files | PDF |
|---|---|---|---|
| Brief | 87.50 → 87.50 | [Prompt](https://github.com/MiniMax-AI/Finance-Last-Exam/blob/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/canada-commercial-auto-actuarial-short/instruction.md) · [Source files](https://github.com/MiniMax-AI/Finance-Last-Exam/tree/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/canada-commercial-auto-actuarial-short/environment/input) | [Answer · 43 pp.](https://skywalkerhm.github.io/Fold-X/assets/cases/finance-review/canada-short.pdf) |
| Detailed | 0.00 → 75.00 | [Prompt](https://github.com/MiniMax-AI/Finance-Last-Exam/blob/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/canada-commercial-auto-actuarial-long/instruction.md) · [Source files](https://github.com/MiniMax-AI/Finance-Last-Exam/tree/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/canada-commercial-auto-actuarial-long/environment/input) | [Answer · 49 pp.](https://skywalkerhm.github.io/Fold-X/assets/cases/finance-review/canada-long.pdf) |

[Finance Last Exam](https://financelastexam.ai/) · [Official task repository](https://github.com/MiniMax-AI/Finance-Last-Exam/tree/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks)
