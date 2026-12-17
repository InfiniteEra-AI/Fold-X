# Fold-X

[English](README.md) | [中文版](../README.md)

**Fold-X: a real-time multimodal analysis model trained at low cost—more accurate, faster, and more cost-efficient.**

Fold-X can review a financial analysis written by another model or compare a hotel room photo with a reference to flag missing or misplaced items. Other examples cover video search, fine-detail inspection and real-time decisions in robotics and traffic simulations.

**Flash capability update · December 1**　Flash can check several conditions in one image and locate objects described in words. It returns a box for each match and an empty result when it finds none.

- **[Financial review](https://infiniteera-ai.github.io/Fold-X/en/#finance-review) · [Hotel inspection](https://infiniteera-ai.github.io/Fold-X/en/#hotel-inspection)** · 01–02　Find calculations that need correction and room amenities that need moving or replacing.
- **[Visual search and inspection](https://infiniteera-ai.github.io/Fold-X/en/#03-visual)** · 03–06　Find a scene by description or example, interpret details and spot hairs on bedding.
- **[Decisions and coordination](https://infiniteera-ai.github.io/Fold-X/en/#07-go)** · 07–10　From choosing a move in Go to coordinating signals across 62 simulated intersections.
- **[Video generation and 3D reconstruction](https://infiniteera-ai.github.io/Fold-X/en/#video-generation)** · 11–12　Check continuity across shots, estimate depth in a photo and explore a reconstructed 3D object.

[Open the interactive showcase](https://infiniteera-ai.github.io/Fold-X/en/) · [API guide](docs/api.md)

## Fold-X and other models across six benchmarks

Fold-X took the top three spots among the seven models with results on all six benchmarks. Ultra 1.2 scored 89.0 overall, 2.8 points ahead of TypeSafe Jev 1.13. Ultra 1.2 led JevBench and C-Eval, while Max 1.2 led SST-2 and Banking77.

| Model | Overall | JevBench<br>Mixed tasks | SST-2<br>Sentiment | AG News<br>News topics | Banking77<br>Banking intents | BoolQ<br>Reading QA | C-Eval<br>Chinese exams |
|---|---:|---:|---:|---:|---:|---:|---:|
| 🟢 **Fold-X Ultra 1.2** | **89.0** | **98.3%** | 95.5% | 86.0% | 75.0% | 89.3% | **90.1%** |
| 🟢 **Fold-X Ultra** | 88.1 | 92.2% | 93.0% | 88.0% | 76.5% | 90.7% | 88.2% |
| 🟢 **Fold-X Max 1.2** | 86.9 | 88.3% | **97.0%** | 87.5% | **80.5%** | 82.0% | 86.3% |
| TypeSafe Jev 1.13 | 86.2 | 86.6% | 95.4% | 85.8% | 76.4% | **91.3%** | 81.4% |
| 🟢 **Fold-X Max** | 85.2 | 82.3% | 93.0% | 88.0% | 79.5% | 89.3% | 79.2% |
| 🟢 **Fold-X Pro** | 82.4 | 83.5% | 94.0% | 85.0% | 69.0% | 89.3% | 73.3% |
| 🟢 **Fold-X Flash 1.3** | 79.6 | 75.3% | 91.5% | 86.5% | 67.0% | 85.3% | 72.2% |
| Claude Sonnet 5 | — | — | 95.6% | 89.6% | 77.4% | — | — |
| Gemma-4-E4B | — | — | 95.2% | 86.2% | 67.0% | 82.2% | 48.1% |
| GPT-5-mini | — | — | 95.0% | 80.2% | 73.6% | — | — |
| Kev-4B | — | 66.2% | — | — | — | — | — |
| Kev-8B | — | 71.4% | — | — | — | — | — |
| Laya (421M) | — | 58.4% | 92.0% | **90.6%** | 38.2% | — | — |
| Qwen3.8-27B | — | — | 95.4% | 86.7% | 77.4% | 87.6% | 76.3% |

Overall scores average all six accuracies equally. A dash indicates a missing result. Models with missing results have no overall score. Samples, thresholds and splits vary across reports.

<details>
<summary>JevBench by difficulty and C-Eval by subject group</summary>

The first three columns cover JevBench (48, 72 and 111 questions). The final two cover C-Eval (160 and 95 questions). For C-Eval, Max 1.2 used a 52-subject sample and Flash 1.3 used the validation split. Gemma-4-E4B, Qwen3.8-27B and TypeSafe Jev 1.13 used the test split.

| Model | Easy | Standard | Hard | Non-computational | STEM calculations |
|---|---:|---:|---:|---:|---:|
| 🟢 **Fold-X Ultra 1.2** | **100.0%** | **100.0%** | **96.4%** | 88.0% | **93.7%** |
| 🟢 **Fold-X Ultra** | **100.0%** | 98.6% | 84.7% | **90.0%** | 85.3% |
| 🟢 **Fold-X Max 1.2** | — | — | — | — | — |
| TypeSafe Jev 1.13 | **100.0%** | 98.6% | 73.0% | 84.3% | 76.6% |
| 🟢 **Fold-X Max** | **100.0%** | 95.8% | 65.8% | 81.9% | 74.7% |
| 🟢 **Fold-X Pro** | **100.0%** | 95.8% | 68.5% | 75.6% | 69.5% |
| 🟢 **Fold-X Flash 1.3** | **100.0%** | 91.7% | 54.1% | 76.3% | 65.3% |
| Claude Sonnet 5 | — | — | — | — | — |
| Gemma-4-E4B | — | — | — | 54.3% | 37.9% |
| GPT-5-mini | — | — | — | — | — |
| Kev-4B | **100.0%** | 88.9% | 36.9% | — | — |
| Kev-8B | **100.0%** | 93.1% | 45.1% | — | — |
| Laya (421M) | 95.8% | 69.4% | 35.1% | — | — |
| Qwen3.8-27B | — | — | — | 81.4% | 67.8% |

</details>

[Fold-X Developer Portal · Dec 12, 2026](https://www.krinobot.com/#model-benchmark) · [Benchmark appendix](appendices/benchmarks.md)

## Explore the twelve cases

### 01 · Reviewing LLM outputs — Fold-X Max + DeepSeek Flash

Fold-X Max served only as a reviewer. It checked figures, formulas and conclusions, cited evidence and supplied revision prompts. DeepSeek Flash wrote the drafts, made the revisions and generated all final submissions.

> **Review prompt excerpt · translated from Chinese**
>
> If a check fails, send the original prompt, DeepSeek Flash’s answer, the failed check and its evidence back to DeepSeek Flash. Ask it to correct only the affected data and calculations, preserving the parts that passed review and remain valid.

[Read the review prompt](https://infiniteera-ai.github.io/Fold-X/en/cases/01-finance-review.html#prompt)

The five public Finance Last Exam scenarios each have a brief and a detailed prompt. We scored all ten tasks independently under the same internal rules. Failing a mandatory check gave that submission a zero. **The mean score across ten tasks rose from 28.75 to 87.50, a gain of 58.75 points.**

| Prompt | DeepSeek first draft | After Max review | Change |
|---|---:|---:|---:|
| Brief | 37.50 | 90.00 | +52.50 |
| Detailed | 20.00 | 85.00 | +65.00 |
| Overall | 28.75 | 87.50 | +58.75 |

Seven scores rose, two held steady and one fell. Seven initial submissions scored zero after mandatory checks. All ten final submissions passed those checks. The Fold-X team scored the complete deliverables on a 100-point scale. The PDFs are reading copies.

Each PDF answers one version of one scenario. Brief and detailed refer to the original prompts. Each Moutai submission covers both stages of its own prompt.

**Fund redemption and portfolio sales**

| Version | Prompt and files | Submission |
|---|---|---|
| Brief | [Prompt](https://github.com/MiniMax-AI/Finance-Last-Exam/blob/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/cn-redemption-shock-short/instruction.md) · [Source files](https://github.com/MiniMax-AI/Finance-Last-Exam/tree/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/cn-redemption-shock-short/environment/workspace) | [Brief answer PDF · 3 pp.](https://infiniteera-ai.github.io/Fold-X/assets/cases/finance-review/redemption-short.pdf) |
| Detailed | [Prompt](https://github.com/MiniMax-AI/Finance-Last-Exam/blob/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/cn-redemption-shock-long/instruction.md) · [Source files](https://github.com/MiniMax-AI/Finance-Last-Exam/tree/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/cn-redemption-shock-long/environment/workspace) | [Detailed answer PDF · 3 pp.](https://infiniteera-ai.github.io/Fold-X/assets/cases/finance-review/redemption-long.pdf) |

**Meta pre-earnings analysis**

| Version | Prompt and files | Submission |
|---|---|---|
| Brief | [Prompt](https://github.com/MiniMax-AI/Finance-Last-Exam/blob/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/us-megacap-earnings-short/instruction.md) · [Source files](https://github.com/MiniMax-AI/Finance-Last-Exam/tree/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/us-megacap-earnings-short/environment/workspace) | [Brief answer PDF · 9 pp.](https://infiniteera-ai.github.io/Fold-X/assets/cases/finance-review/meta-short.pdf) |
| Detailed | [Prompt](https://github.com/MiniMax-AI/Finance-Last-Exam/blob/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/us-megacap-earnings-long/instruction.md) · [Source files](https://github.com/MiniMax-AI/Finance-Last-Exam/tree/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/us-megacap-earnings-long/environment/workspace) | [Detailed answer PDF · 7 pp.](https://infiniteera-ai.github.io/Fold-X/assets/cases/finance-review/meta-long.pdf) |

**Samsonite consumer survey in China**

| Version | Prompt and files | Submission |
|---|---|---|
| Brief | [Prompt](https://github.com/MiniMax-AI/Finance-Last-Exam/blob/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/samsonite-china-survey-short/instruction.md) · [Source files](https://github.com/MiniMax-AI/Finance-Last-Exam/tree/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/samsonite-china-survey-short/environment/workspace) | [Brief answer PDF · 22 pp.](https://infiniteera-ai.github.io/Fold-X/assets/cases/finance-review/samsonite-short.pdf) |
| Detailed | [Prompt](https://github.com/MiniMax-AI/Finance-Last-Exam/blob/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/samsonite-china-survey-long/instruction.md) · [Source files](https://github.com/MiniMax-AI/Finance-Last-Exam/tree/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/samsonite-china-survey-long/environment/workspace) | [Detailed answer PDF · 19 pp.](https://infiniteera-ai.github.io/Fold-X/assets/cases/finance-review/samsonite-long.pdf) |

**Kweichow Moutai financial model and valuation**

| Version | Prompt and files | Submission |
|---|---|---|
| Brief | [Prompt 1](https://github.com/MiniMax-AI/Finance-Last-Exam/blob/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/maotai-valuation-short/steps/q1/instruction.md) · [Prompt 2](https://github.com/MiniMax-AI/Finance-Last-Exam/blob/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/maotai-valuation-short/steps/q2/instruction.md) · [Source files](https://github.com/MiniMax-AI/Finance-Last-Exam/tree/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/maotai-valuation-short/environment/%E8%8C%85%E5%8F%B0_%E4%BB%BB%E5%8A%A1%E7%8E%AF%E5%A2%83) | [Brief answer PDF · 39 pp.](https://infiniteera-ai.github.io/Fold-X/assets/cases/finance-review/maotai-short.pdf) |
| Detailed | [Prompt 1](https://github.com/MiniMax-AI/Finance-Last-Exam/blob/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/maotai-valuation-long/steps/q1/instruction.md) · [Prompt 2](https://github.com/MiniMax-AI/Finance-Last-Exam/blob/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/maotai-valuation-long/steps/q2/instruction.md) · [Source files](https://github.com/MiniMax-AI/Finance-Last-Exam/tree/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/maotai-valuation-long/environment/%E8%8C%85%E5%8F%B0_%E4%BB%BB%E5%8A%A1%E7%8E%AF%E5%A2%83) | [Detailed answer PDF · 39 pp.](https://infiniteera-ai.github.io/Fold-X/assets/cases/finance-review/maotai-long.pdf) |

**Canadian commercial auto reserving and pricing**

| Version | Prompt and files | Submission |
|---|---|---|
| Brief | [Prompt](https://github.com/MiniMax-AI/Finance-Last-Exam/blob/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/canada-commercial-auto-actuarial-short/instruction.md) · [Source files](https://github.com/MiniMax-AI/Finance-Last-Exam/tree/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/canada-commercial-auto-actuarial-short/environment/input) | [Brief answer PDF · 43 pp.](https://infiniteera-ai.github.io/Fold-X/assets/cases/finance-review/canada-short.pdf) |
| Detailed | [Prompt](https://github.com/MiniMax-AI/Finance-Last-Exam/blob/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/canada-commercial-auto-actuarial-long/instruction.md) · [Source files](https://github.com/MiniMax-AI/Finance-Last-Exam/tree/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/canada-commercial-auto-actuarial-long/environment/input) | [Detailed answer PDF · 49 pp.](https://infiniteera-ai.github.io/Fold-X/assets/cases/finance-review/canada-long.pdf) |

[See individual scores and review notes](cases/01-finance-review.md) · [Finance Last Exam](https://financelastexam.ai/)

### 02 · Hotel room inspection — amenities, placement and bedding

**Both bottles are in the fridge. Why move one?** The hotel wants two bottles side by side on the bottom shelf. The room photo shows one on the shelf and one in the door. The count is right, but the placement needs attention.

| A · Reference | B · Room photo |
|---|---|
| <img src="../assets/cases/hotel-inspection/13071.png" width="280" alt="A · Reference"> | <img src="../assets/cases/hotel-inspection/13070.png" width="280" alt="One bottle in the door"> |

Brand labels have been masked.

**Inspection prompts**　Photo A on the left is the reference. Photo B on the right shows the room. Use A as a guide and assess only B. Are there exactly two bottles of water on the bottom shelf of the fridge? Exclude the door rack.

**Recommended action**　Only one bottle was located on the bottom shelf. Check the door rack and move the other bottle back if found.

**Bedding inspection · Possible hair**

With the check limited to bedding, Fold-X flagged possible hair at two timestamps. Housekeeping staff can enlarge each marked area to decide whether it needs cleaning.

| Step | Video frame |
|---|---|
| Detection · Two timestamps flagged | [![Detection · Two timestamps flagged](../assets/cases/fine-detail/candidates.jpg)](../assets/cases/fine-detail/candidates.jpg) |
| Review · Magnified view of possible hair | [![Review · Magnified view of possible hair](../assets/cases/fine-detail/detail.jpg)](../assets/cases/fine-detail/detail.jpg) |

[Case 06 · Fine-detail inspection](cases/06-fine-detail.md) · Frames from a separate recording.

[Explore room photos, prompts and bedding checks](https://infiniteera-ai.github.io/Fold-X/en/cases/02-hotel-inspection.html) · [Case notes](cases/02-hotel-inspection.md)

**Related capabilities**　[03 · Visual search by description](cases/03-visual.md) · [04 · Visual search by example](cases/04-image-search.md) · [05 · Interpreting visual details](cases/05-art.md) · [06 · Fine-detail inspection](cases/06-fine-detail.md)

### 03 · Visual search with language — Monitoring and video search

Describe what you want to find. Flash checks sampled frames for a match. In the recording search app, you can jump to a match, preview it, and export the clip. For a live feed, the monitoring service can send a snapshot when your condition is met.

[![Natural-language visual search](../assets/cases/visual/monitor-results.jpg)](cases/03-visual.md)

[Video and key frames](cases/03-visual.md) · [Open player](https://infiniteera-ai.github.io/Fold-X/en/cases/03-visual.html)

[← 02 · Related application · Hotel room inspection](cases/02-hotel-inspection.md)

### 04 · Visual search by example — Reference-image search

A reference image provides the visual target. The application compares it with an image collection or video frames, then displays candidates, scores, and video timestamps for review.

[![Reference-image search](../assets/cases/image-search/processing-speed.jpg)](../assets/cases/image-search/fold-x-image-search.mp4)

[Video and key frames](cases/04-image-search.md) · [Open player](https://infiniteera-ai.github.io/Fold-X/en/cases/04-image-search.html)

[← 02 · Related application · Hotel room inspection](cases/02-hotel-inspection.md)

### 05 · Interpreting visual details — Art and antiques

The art demo explores how lines, color, composition, and spatial relationships shape the mood of paintings and photographs. The antique demo applies close visual observation to objects, distinguishing visible clues from questions that need further examination.

[![Art appreciation and antique observation](../assets/cases/art/interpretation.jpg)](cases/05-art.md)

[Video and key frames](cases/05-art.md) · [Open player](https://infiniteera-ai.github.io/Fold-X/en/cases/05-art.html)

[← 02 · Related application · Hotel room inspection](cases/02-hotel-inspection.md)

### 06 · Fine-detail quality inspection — Finding hairs on bedding

On wrinkled or patterned bedding, the application flags possible strands of hair, marks their locations, and shows a magnified view for inspection.

Turn details that require frame-by-frame searching into candidate locations for human review and records, with potential pilots in linen inspection and textile foreign-material screening.

[![Fine-detail visual quality inspection](../assets/cases/fine-detail/candidates.jpg)](../assets/cases/fine-detail/fold-x-fine-detail.mp4)

[Video, key frames, and application scope](cases/06-fine-detail.md) · [Open player](https://infiniteera-ai.github.io/Fold-X/en/cases/06-fine-detail.html)

[← 02 · Related application · Hotel room inspection](cases/02-hotel-inspection.md)

### 07 · Strategic judgment — Go

Fold-X Flash plays White against DeepSeek on a 19×19 Go board. The game shows a sequence of decisions that depend on the position, the available moves, and their consequences.

[![Go](../assets/cases/go/result.jpg)](../assets/cases/go/fold-x-go-5x.mp4)

[Video and key frames](cases/07-go.md) · [Open player](https://infiniteera-ai.github.io/Fold-X/en/cases/07-go.html)

### 08 · Fast, accurate decisions — Super Mario

With enemies moving, terrain changing, and limited time to act, Fold-X repeatedly chooses whether to move, jump, or wait. The game runs on the left; the panel on the right shows the current state, selected action, and candidate scores.

[![Super Mario](../assets/cases/mario/jump.jpg)](../assets/cases/mario/fold-x-mario-5x.mp4)

[Video and key frames](cases/08-mario.md) · [Open player](https://infiniteera-ai.github.io/Fold-X/en/cases/08-mario.html)

### 09 · Decisions in a changing environment — Robot delivery and following

In a simulated city, Fold-X adapts to changes in weather, traffic, and pedestrian movement. The courier completes three deliveries, returning to the station after each. A separate demo shows the robot following a guide who is briefly obscured.


**5× playback · approx. 4 minutes · UE simulation**

[![Robot courier](../assets/cases/robot/returned.jpg)](../assets/cases/robot/foldx_three_orders_return_dynamic_20261117_v3_5x.mp4)

[Video and key frames](cases/09-robot.md) · [Open player](https://infiniteera-ai.github.io/Fold-X/en/cases/09-robot.html)

**Follow a target. Adapt along the way. Complete the delivery.**

In an Unreal Engine city simulation, Fold-X supports identifying and following a designated guide, maintaining task continuity when the target is temporarily occluded, and choosing whether to continue, slow down, or wait and observe until delivery is complete.

[Watch all scenarios and review results →](https://infiniteera-ai.github.io/Fold-X/en/cases/09-robot.html#follow-delivery)

### 10 · Coordinated decisions — Traffic signals

Fold-X participates in signal decisions across 62 intersections as simulated traffic conditions change. Releasing traffic at one junction affects downstream roads, so each local choice needs to be considered in the context of the wider network.

[![Traffic signal coordination](../assets/cases/traffic/overview.jpg)](../assets/cases/traffic/fold-x-traffic-62.mp4)

[Video and key frames](cases/10-traffic.md) · [Open player](https://infiniteera-ai.github.io/Fold-X/en/cases/10-traffic.html)

### 11 · Video generation and cross-shot consistency

A 50-second science-fiction sample illustrates an exploration of one-click video generation, with attention to character appearance, settings, lighting and color across shots.

![One-click video generation · Silent Payload](../assets/cases/video-generation/ship.png)

[One-click video generation · Silent Payload](cases/11-video-generation.md) · [Video](https://infiniteera-ai.github.io/Fold-X/en/cases/11-video-generation.html)

### 12 · Depth estimation and 3D reconstruction

Estimate depth from a kitchen photo, or turn a short video taken around a stack of blocks into a 3D model you can rotate.

![Reconstructed 3D surface of the blocks, shown at relative scale.](../assets/cases/depth-workbench/blocks-surface.jpg)


[Case details](cases/12-depth-workbench.md) · [View online case](https://infiniteera-ai.github.io/Fold-X/en/cases/12-depth-workbench.html)

## Using the API

Text tasks include classification, evidence checks, and scoring, including tasks that rely on context and specialist terminology in Chinese.

**One order, five questions**　In a Flash API test, a single request described a paid order whose customer had received the invoice while the parcel was still in the warehouse. Flash marked the order as paid, the invoice as received, and the parcel as unshipped. It also selected “ship” as the next action and “awaiting shipment” as the order stage.

Flash-1.3 accepts text and images. Send a task and its options, then use the returned judgment in your application. Your application handles permissions, fallbacks, and human review. Fold-X Max has completed training. Contact the team about model availability.

[API guide](docs/api.md) · [Request access](docs/contact.md) · [FAQ](docs/faq.md)

## Research behind the work

Three public preprints document the team's research on inference quality, efficiency evaluation, and mathematical task performance. They provide research context, rather than certification of the current Fold-X API or the twelve demos.

- **[Virtual MoE — inference quality and reliability](https://arxiv.org/abs/2504.03739)**: studies inference quality and hallucination mitigation in a small-model setting. Its reported findings are specific to the evaluated model and tasks.
- **[SemanticFold — evaluating efficiency and capability together](https://arxiv.org/abs/2610.10304)**: examines whether different capability measures are preserved under compression. The measures can move in different directions; a gain in one does not establish a gain in all.
- **[Task presentation and execution paths shape LLM mathematical performance](https://arxiv.org/abs/2611.11102)**: studies how task presentation and available information affect mathematical answers, with paired comparisons showing task-dependent contributions.

These are arXiv preprints, not evidence of peer-review acceptance or independent product certification. Consult each paper for its experimental conditions and limitations. No unpublished implementation details are included here.

## Get started

Request API access or discuss your task with [Mr. Liu — msfocus@gmail.com](mailto:msfocus@gmail.com) or [Mr. Huang — huangminl4@hotmail.com](mailto:huangminl4@hotmail.com).

[Contact details and phone numbers](docs/contact.md) · [API availability and usage](docs/api.md) · [FAQ](docs/faq.md)

General product questions can be posted in this repository’s **Issues** tab when enabled. Keep keys and customer data out of public messages. Use email for private conversations.

---

This repository contains product information, benchmark references, and demonstration media. Core implementation and model weights are not published here. Third-party media credits are listed in the relevant case notes.
