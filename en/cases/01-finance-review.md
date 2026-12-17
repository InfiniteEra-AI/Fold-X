# Case 01 · Reviewing LLM outputs — Fold-X Max + DeepSeek Flash

[All cases](../README.md) · [中文版](../../cases/01-finance-review.md)

**Fold-X Max served only as a reviewer. It checked figures, formulas and conclusions, cited evidence and supplied revision prompts. DeepSeek Flash wrote the drafts, made the revisions and generated all final submissions.**

The five public Finance Last Exam scenarios each have a brief and a detailed prompt. We scored all ten tasks independently under the same internal rules. Failing a mandatory check gave that submission a zero. **The mean score across ten tasks rose from 28.75 to 87.50, a gain of 58.75 points.**

## How DeepSeek Flash’s scores changed

| Prompt | First draft | After review | Change |
|---|---:|---:|---:|
| Brief | 37.50 | 90.00 | +52.50 |
| Detailed | 20.00 | 85.00 | +65.00 |
| Overall | 28.75 | 87.50 | +58.75 |

Seven scores rose, two held steady and one fell. Seven initial submissions scored zero after mandatory checks. All ten final submissions passed those checks.

Before applying the zero-score rule, the mean rose from 77.50 to 87.50, a gain of 10.00 points. Most of the overall gain came from resolving issues that would have invalidated an entire submission.

The baseline used a single DeepSeek Flash attempt. The reviewed workflow allowed revisions in response to the review prompts. Both used only the supplied tasks and source files. The Fold-X team scored the complete deliverables on a 100-point scale. The PDFs are reading copies.

## The Fold-X Max review prompt

> **Role.** You are Fold-X Max, an independent reviewer of DeepSeek Flash’s work. Use only the supplied data room, the current deliverables and traceable calculations. Do not search the web, browse pages, use search tools or cite information from after the cutoff date or from model memory as evidence.
>
> **Review.** Check one criterion at a time. Review the completeness of the deliverables, traceability of sources, live spreadsheet formulas, formula accuracy, reasonableness of assumptions, how assumptions affect results, consistency across documents and compliance with each mandatory requirement.
>
> **Verdict.** Fail a check only when you identify a specific violation, a calculation error, a missing required element or a breach of a mandatory requirement. Judge each check independently of failures on other checks.
>
> **Correction.** If all checks pass, keep DeepSeek Flash’s original answer. If you find a problem, send DeepSeek Flash the original task, its answer, the failed checks and the supporting evidence. Ask it to revise only the affected parts, then review the work again.
>
> **Output.** For each check, return the verdict, the location of the evidence, the specific issue and a suggested correction. Make the feedback ready to use in the next revision request.

## Original prompts, source files and submissions

Each PDF answers one version of one scenario. Brief and detailed refer to the original prompts. Each Moutai submission covers both stages of its own prompt.

### Fund redemption and portfolio sales

| Version | First draft → reviewed | Prompt and files | Submission |
|---|---|---|---|
| Brief | 0.00 → 87.50 | [Prompt](https://github.com/MiniMax-AI/Finance-Last-Exam/blob/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/cn-redemption-shock-short/instruction.md) · [Source files](https://github.com/MiniMax-AI/Finance-Last-Exam/tree/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/cn-redemption-shock-short/environment/workspace) | [Brief answer PDF · 3 pp.](https://infiniteera-ai.github.io/Fold-X/assets/cases/finance-review/redemption-short.pdf) |
| Detailed | 0.00 → 87.50 | [Prompt](https://github.com/MiniMax-AI/Finance-Last-Exam/blob/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/cn-redemption-shock-long/instruction.md) · [Source files](https://github.com/MiniMax-AI/Finance-Last-Exam/tree/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/cn-redemption-shock-long/environment/workspace) | [Detailed answer PDF · 3 pp.](https://infiniteera-ai.github.io/Fold-X/assets/cases/finance-review/redemption-long.pdf) |

### Meta pre-earnings analysis

| Version | First draft → reviewed | Prompt and files | Submission |
|---|---|---|---|
| Brief | 100.00 → 100.00 | [Prompt](https://github.com/MiniMax-AI/Finance-Last-Exam/blob/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/us-megacap-earnings-short/instruction.md) · [Source files](https://github.com/MiniMax-AI/Finance-Last-Exam/tree/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/us-megacap-earnings-short/environment/workspace) | [Brief answer PDF · 9 pp.](https://infiniteera-ai.github.io/Fold-X/assets/cases/finance-review/meta-short.pdf) |
| Detailed | 100.00 → 87.50 | [Prompt](https://github.com/MiniMax-AI/Finance-Last-Exam/blob/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/us-megacap-earnings-long/instruction.md) · [Source files](https://github.com/MiniMax-AI/Finance-Last-Exam/tree/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/us-megacap-earnings-long/environment/workspace) | [Detailed answer PDF · 7 pp.](https://infiniteera-ai.github.io/Fold-X/assets/cases/finance-review/meta-long.pdf) |

### Samsonite consumer survey in China

| Version | First draft → reviewed | Prompt and files | Submission |
|---|---|---|---|
| Brief | 0.00 → 100.00 | [Prompt](https://github.com/MiniMax-AI/Finance-Last-Exam/blob/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/samsonite-china-survey-short/instruction.md) · [Source files](https://github.com/MiniMax-AI/Finance-Last-Exam/tree/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/samsonite-china-survey-short/environment/workspace) | [Brief answer PDF · 22 pp.](https://infiniteera-ai.github.io/Fold-X/assets/cases/finance-review/samsonite-short.pdf) |
| Detailed | 0.00 → 100.00 | [Prompt](https://github.com/MiniMax-AI/Finance-Last-Exam/blob/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/samsonite-china-survey-long/instruction.md) · [Source files](https://github.com/MiniMax-AI/Finance-Last-Exam/tree/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/samsonite-china-survey-long/environment/workspace) | [Detailed answer PDF · 19 pp.](https://infiniteera-ai.github.io/Fold-X/assets/cases/finance-review/samsonite-long.pdf) |

### Kweichow Moutai financial model and valuation

| Version | First draft → reviewed | Prompt and files | Submission |
|---|---|---|---|
| Brief | 0.00 → 75.00 | [Prompt 1](https://github.com/MiniMax-AI/Finance-Last-Exam/blob/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/maotai-valuation-short/steps/q1/instruction.md) · [Prompt 2](https://github.com/MiniMax-AI/Finance-Last-Exam/blob/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/maotai-valuation-short/steps/q2/instruction.md) · [Source files](https://github.com/MiniMax-AI/Finance-Last-Exam/tree/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/maotai-valuation-short/environment/%E8%8C%85%E5%8F%B0_%E4%BB%BB%E5%8A%A1%E7%8E%AF%E5%A2%83) | [Brief answer PDF · 39 pp.](https://infiniteera-ai.github.io/Fold-X/assets/cases/finance-review/maotai-short.pdf) |
| Detailed | 0.00 → 75.00 | [Prompt 1](https://github.com/MiniMax-AI/Finance-Last-Exam/blob/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/maotai-valuation-long/steps/q1/instruction.md) · [Prompt 2](https://github.com/MiniMax-AI/Finance-Last-Exam/blob/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/maotai-valuation-long/steps/q2/instruction.md) · [Source files](https://github.com/MiniMax-AI/Finance-Last-Exam/tree/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/maotai-valuation-long/environment/%E8%8C%85%E5%8F%B0_%E4%BB%BB%E5%8A%A1%E7%8E%AF%E5%A2%83) | [Detailed answer PDF · 39 pp.](https://infiniteera-ai.github.io/Fold-X/assets/cases/finance-review/maotai-long.pdf) |

### Canadian commercial auto reserving and pricing

| Version | First draft → reviewed | Prompt and files | Submission |
|---|---|---|---|
| Brief | 87.50 → 87.50 | [Prompt](https://github.com/MiniMax-AI/Finance-Last-Exam/blob/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/canada-commercial-auto-actuarial-short/instruction.md) · [Source files](https://github.com/MiniMax-AI/Finance-Last-Exam/tree/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/canada-commercial-auto-actuarial-short/environment/input) | [Brief answer PDF · 43 pp.](https://infiniteera-ai.github.io/Fold-X/assets/cases/finance-review/canada-short.pdf) |
| Detailed | 0.00 → 75.00 | [Prompt](https://github.com/MiniMax-AI/Finance-Last-Exam/blob/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/canada-commercial-auto-actuarial-long/instruction.md) · [Source files](https://github.com/MiniMax-AI/Finance-Last-Exam/tree/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/canada-commercial-auto-actuarial-long/environment/input) | [Detailed answer PDF · 49 pp.](https://infiniteera-ai.github.io/Fold-X/assets/cases/finance-review/canada-long.pdf) |

[Finance Last Exam](https://financelastexam.ai/) · [Official task repository](https://github.com/MiniMax-AI/Finance-Last-Exam/tree/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks)

[Next · 02 Hotel inspection](02-hotel-inspection.md)
