# Fold-X

[中文版](README.md) | [English](en/README.md)

**Fold-X，低成本训练的多模态实时分析模型，更准、更快、更省。**

Fold-X 可以审校大模型生成的金融答卷，也能对照酒店样片，找出客房里少放或摆错的物品。下面的案例还展示了视频检索、精细质检，以及机器人和交通仿真中的连续决策。

**Flash 能力进展 · 12 月 1 日**　给 Flash 一张图，它可以逐项判断多个条件，也可以按文字描述定位目标。找到多个匹配目标时可分别标框，未找到时可返回空结果。

- **[金融审校](https://infiniteera-ai.github.io/Fold-X/#finance-review) · [酒店查房](https://infiniteera-ai.github.io/Fold-X/#hotel-inspection)** · 01–02　从答卷中找到需要修正的计算，从客房照片中找出需要归位或补齐的物品。
- **[画面检索与视觉质检](https://infiniteera-ai.github.io/Fold-X/#03-visual)** · 03–06　按文字或样图查找目标，解读细节，检查床品上的细小异物。
- **[选择与协调行动](https://infiniteera-ai.github.io/Fold-X/#07-go)** · 07–10　从判断下一手棋，到根据实时车流协调 62 个仿真路口。
- **[生成影像与重建空间](https://infiniteera-ai.github.io/Fold-X/#video-generation)** · 11–12　观察跨镜头的一致性，判断照片中的远近，查看重建的三维物体。

[查看完整案例展示](https://infiniteera-ai.github.io/Fold-X/) · [API 接入说明](docs/api.md)

## Fold-X 与其他模型的六项评测对比

在六项成绩齐全的 7 个模型中，Fold-X 包揽总分前三。Ultra 1.2 以 89.0 分居首，比 TypeSafe Jev 1.13 高 2.8 分。六项评测中，Ultra 1.2 在 JevBench 和 C-Eval 上准确率最高，Max 1.2 在 SST-2 和 Banking77 上准确率最高。

| 模型 | 总分 | JevBench<br>综合判断 | SST-2<br>情感分类 | AG News<br>新闻分类 | Banking77<br>银行意图识别 | BoolQ<br>阅读判断 | C-Eval<br>中文学科 |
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

总分按六项准确率等权平均，满分 100 分。横线表示缺少成绩，缺项时不计算总分。不同报告的抽样、阈值和分卷存在差异。

<details>
<summary>按难度查看 JevBench，按学科查看 C-Eval</summary>

前三项为 JevBench 的三个难度，分别有 48、72、111 题。后两项为 C-Eval 的两组学科，分别有 160、95 题。C-Eval 中，Max 1.2 采用 52 科抽样，Flash 1.3 使用验证集，Gemma-4-E4B、Qwen3.8-27B 和 TypeSafe Jev 1.13 使用测试集。

| 模型 | 简单 | 标准 | 困难 | 非计算学科 | 理工计算科 |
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

[Fold-X 开发者门户 · 2026 年 12 月 12 日](https://www.krinobot.com/#model-benchmark) · [基准测试附件](appendices/benchmarks.md)

## 十二个案例中的 Fold-X

### 01 · 大模型答卷审校｜Fold-X Max + DeepSeek Flash

Fold-X Max 只负责审校，逐项核对数据、公式和结论，指出证据位置，并提供修改提示词。初稿、修订和最终答卷全部由 DeepSeek Flash 生成。

> **审校提示词摘录**
>
> 发现失败项时：把原题、DeepSeek Flash 原答案、具体失败检查及证据回送 DeepSeek Flash，要求只修复有问题的数据和计算链，同时保留已通过且合理的部分。

[查看审校提示词](https://infiniteera-ai.github.io/Fold-X/cases/01-finance-review.html#prompt)

在 Finance Last Exam 的 5 个公开金融场景中，短版和详版分别作答，共 10 项任务。按同一套内部评分规则，未通过必检项的答卷计零分。 **10 项任务平均分从 28.75 提高到 87.50，提升 58.75 分。**

| 题目 | DeepSeek 原答卷 | Max 审校后 | 变化 |
|---|---:|---:|---:|
| 短版 | 37.50 | 90.00 | +52.50 |
| 详版 | 20.00 | 85.00 | +65.00 |
| 综合 | 28.75 | 87.50 | +58.75 |

7 项提高，2 项持平，1 项下降。原答卷有 7 项因未通过必检项而得零分，审校后 10 项均通过必检项。这是团队对公开任务的内部复评，满分 100 分。评分对象是整套交付文件，PDF 供阅读。

每个场景分别按短版和详版原题作答。每份 PDF 只含该场景、该版本的答卷。茅台估值的两轮任务按同一版本合在一份答卷中。

**基金赎回冲击与减仓方案**

| 版本 | 原题与素材 | 对应答卷 |
|---|---|---|
| 短版 | [原题](https://github.com/MiniMax-AI/Finance-Last-Exam/blob/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/cn-redemption-shock-short/instruction.md) · [素材](https://github.com/MiniMax-AI/Finance-Last-Exam/tree/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/cn-redemption-shock-short/environment/workspace) | [短版答卷 PDF · 3 页](https://infiniteera-ai.github.io/Fold-X/assets/cases/finance-review/redemption-short.pdf) |
| 详版 | [原题](https://github.com/MiniMax-AI/Finance-Last-Exam/blob/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/cn-redemption-shock-long/instruction.md) · [素材](https://github.com/MiniMax-AI/Finance-Last-Exam/tree/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/cn-redemption-shock-long/environment/workspace) | [详版答卷 PDF · 3 页](https://infiniteera-ai.github.io/Fold-X/assets/cases/finance-review/redemption-long.pdf) |

**Meta 财报前瞻与预期差**

| 版本 | 原题与素材 | 对应答卷 |
|---|---|---|
| 短版 | [原题](https://github.com/MiniMax-AI/Finance-Last-Exam/blob/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/us-megacap-earnings-short/instruction.md) · [素材](https://github.com/MiniMax-AI/Finance-Last-Exam/tree/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/us-megacap-earnings-short/environment/workspace) | [短版答卷 PDF · 9 页](https://infiniteera-ai.github.io/Fold-X/assets/cases/finance-review/meta-short.pdf) |
| 详版 | [原题](https://github.com/MiniMax-AI/Finance-Last-Exam/blob/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/us-megacap-earnings-long/instruction.md) · [素材](https://github.com/MiniMax-AI/Finance-Last-Exam/tree/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/us-megacap-earnings-long/environment/workspace) | [详版答卷 PDF · 7 页](https://infiniteera-ai.github.io/Fold-X/assets/cases/finance-review/meta-long.pdf) |

**新秀丽中国消费者调研**

| 版本 | 原题与素材 | 对应答卷 |
|---|---|---|
| 短版 | [原题](https://github.com/MiniMax-AI/Finance-Last-Exam/blob/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/samsonite-china-survey-short/instruction.md) · [素材](https://github.com/MiniMax-AI/Finance-Last-Exam/tree/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/samsonite-china-survey-short/environment/workspace) | [短版答卷 PDF · 22 页](https://infiniteera-ai.github.io/Fold-X/assets/cases/finance-review/samsonite-short.pdf) |
| 详版 | [原题](https://github.com/MiniMax-AI/Finance-Last-Exam/blob/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/samsonite-china-survey-long/instruction.md) · [素材](https://github.com/MiniMax-AI/Finance-Last-Exam/tree/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/samsonite-china-survey-long/environment/workspace) | [详版答卷 PDF · 19 页](https://infiniteera-ai.github.io/Fold-X/assets/cases/finance-review/samsonite-long.pdf) |

**贵州茅台三表预测与估值**

| 版本 | 原题与素材 | 对应答卷 |
|---|---|---|
| 短版 | [原题 1](https://github.com/MiniMax-AI/Finance-Last-Exam/blob/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/maotai-valuation-short/steps/q1/instruction.md) · [原题 2](https://github.com/MiniMax-AI/Finance-Last-Exam/blob/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/maotai-valuation-short/steps/q2/instruction.md) · [素材](https://github.com/MiniMax-AI/Finance-Last-Exam/tree/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/maotai-valuation-short/environment/%E8%8C%85%E5%8F%B0_%E4%BB%BB%E5%8A%A1%E7%8E%AF%E5%A2%83) | [短版答卷 PDF · 39 页](https://infiniteera-ai.github.io/Fold-X/assets/cases/finance-review/maotai-short.pdf) |
| 详版 | [原题 1](https://github.com/MiniMax-AI/Finance-Last-Exam/blob/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/maotai-valuation-long/steps/q1/instruction.md) · [原题 2](https://github.com/MiniMax-AI/Finance-Last-Exam/blob/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/maotai-valuation-long/steps/q2/instruction.md) · [素材](https://github.com/MiniMax-AI/Finance-Last-Exam/tree/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/maotai-valuation-long/environment/%E8%8C%85%E5%8F%B0_%E4%BB%BB%E5%8A%A1%E7%8E%AF%E5%A2%83) | [详版答卷 PDF · 39 页](https://infiniteera-ai.github.io/Fold-X/assets/cases/finance-review/maotai-long.pdf) |

**加拿大商业车险准备金与费率**

| 版本 | 原题与素材 | 对应答卷 |
|---|---|---|
| 短版 | [原题](https://github.com/MiniMax-AI/Finance-Last-Exam/blob/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/canada-commercial-auto-actuarial-short/instruction.md) · [素材](https://github.com/MiniMax-AI/Finance-Last-Exam/tree/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/canada-commercial-auto-actuarial-short/environment/input) | [短版答卷 PDF · 43 页](https://infiniteera-ai.github.io/Fold-X/assets/cases/finance-review/canada-short.pdf) |
| 详版 | [原题](https://github.com/MiniMax-AI/Finance-Last-Exam/blob/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/canada-commercial-auto-actuarial-long/instruction.md) · [素材](https://github.com/MiniMax-AI/Finance-Last-Exam/tree/8603c78e8e80c74948a472279f85adf77fd9edde/public_tasks/canada-commercial-auto-actuarial-long/environment/input) | [详版答卷 PDF · 49 页](https://infiniteera-ai.github.io/Fold-X/assets/cases/finance-review/canada-long.pdf) |

[查看逐题得分和审校说明](cases/01-finance-review.md) · [Finance Last Exam](https://financelastexam.ai/)

### 02 · 酒店查房｜物品清点、摆放与床品检查

**两瓶水都在冰箱里，为什么还要调整？** 这家酒店要求两瓶水并排放在冰箱底层。现场照片里，底层和门架各有一瓶。总数没少，摆放位置却不符合要求。

| A · 陈列样片 | B · 现场照片 |
|---|---|
| <img src="assets/cases/hotel-inspection/13071.png" width="280" alt="A · 陈列样片"> | <img src="assets/cases/hotel-inspection/13070.png" width="280" alt="一瓶放在门架"> |

照片中的品牌标识已遮挡。

**查房提示词**　左图 A 为陈列样片，右图 B 为本次现场。参照 A，只判断右图 B：冰箱箱体底层是否恰有两瓶水？不要计入门架。

**处理建议**　底层仅定位到一瓶。请检查门架；若另一瓶在门架，请移回底层。

**床品检查 · 疑似发丝**

检查范围设为“只检查床品”。Fold-X 在两个时间点标出疑似发丝，工作人员可放大红框区域，判断是否需要重新清洁。

| 检查步骤 | 视频截图 |
|---|---|
| 红框定位 · 两个候选时间点 | [![红框定位 · 两个候选时间点](assets/cases/fine-detail/candidates.jpg)](assets/cases/fine-detail/candidates.jpg) |
| 放大复核 · 查看疑似发丝 | [![放大复核 · 查看疑似发丝](assets/cases/fine-detail/detail.jpg)](assets/cases/fine-detail/detail.jpg) |

[案例 06 · 精细视觉质检](cases/06-fine-detail.md) · 截图来自独立视频，单独展示。

[查看客房照片、提示词与床品检查](https://infiniteera-ai.github.io/Fold-X/cases/02-hotel-inspection.html) · [图文详情](cases/02-hotel-inspection.md)

**关联能力**　[03 · 自然语言画面检索](cases/03-visual.md) · [04 · 以图检索](cases/04-image-search.md) · [05 · 视觉细节解读](cases/05-art.md) · [06 · 精细视觉质检](cases/06-fine-detail.md)

### 03 · 自然语言画面检索｜监控与视频搜索

用一句话描述要找的画面，Flash 判断抽取的视频帧是否符合条件。查录像时，可以在客户端跳到命中时间、预览并导出片段。看直播流时，监控扩展服务可以在条件触发后回传截图。

[![画面监控与视频搜索](assets/cases/visual/monitor-results.jpg)](cases/03-visual.md)

[观看视频与关键截图](cases/03-visual.md) · [打开播放器](https://infiniteera-ai.github.io/Fold-X/cases/03-visual.html)

[← 02 · 关联应用 · 酒店查房](cases/02-hotel-inspection.md)

### 04 · 以图检索｜参考图片匹配

用一张参考图片表达要找的内容，再在图片集合与视频画面中比较、识别和判断。应用展示候选、分数与对应的视频时间位置。

[![参考图片检索](assets/cases/image-search/processing-speed.jpg)](assets/cases/image-search/fold-x-image-search.mp4)

[观看视频与关键截图](cases/04-image-search.md) · [打开播放器](https://infiniteera-ai.github.io/Fold-X/cases/04-image-search.html)

[← 02 · 关联应用 · 酒店查房](cases/02-hotel-inspection.md)

### 05 · 视觉细节解读｜艺术鉴赏与古董观察

从绘画与摄影中的线条、色彩、构图和空间关系出发，尝试解释画面氛围；把细致观察延伸到器物图片，整理可见线索与需要继续核验的问题。

[![艺术鉴赏与古董观察](assets/cases/art/interpretation.jpg)](cases/05-art.md)

[观看视频与关键截图](cases/05-art.md) · [打开播放器](https://infiniteera-ai.github.io/Fold-X/cases/05-art.html)

[← 02 · 关联应用 · 酒店查房](cases/02-hotel-inspection.md)

### 06 · 精细视觉质检｜床品发丝检测

在有纹理、褶皱的床品上，应用标出疑似发丝的位置，并提供局部放大图供质检人员复核。

把需要人工逐帧寻找的细节整理为候选位置，辅助复核与留档，为布草检查、纺织品异物筛查等场景提供试点方向。

[![精细视觉质检](assets/cases/fine-detail/candidates.jpg)](assets/cases/fine-detail/fold-x-fine-detail.mp4)

[视频、关键截图与应用范围](cases/06-fine-detail.md) · [打开播放器](https://infiniteera-ai.github.io/Fold-X/cases/06-fine-detail.html)

[← 02 · 关联应用 · 酒店查房](cases/02-hotel-inspection.md)

### 07 · 策略判断｜围棋对弈

Fold-X Flash 执白，与 DeepSeek 执黑进行 19×19 围棋对弈。通过连续落子，展示对局面、候选选择与后续影响的判断。

[![围棋对弈](assets/cases/go/result.jpg)](assets/cases/go/fold-x-go-5x.mp4)

[观看视频与关键截图](cases/07-go.md) · [打开播放器](https://infiniteera-ai.github.io/Fold-X/cases/07-go.html)

### 08 · 快速准确决策｜超级玛丽

面对移动的敌人、变化的地形与有限的行动时机，Fold-X 根据当前游戏状态持续选择前进、跳跃或等待。左侧看行动效果，右侧看当时的状态、所选动作与候选分数。

[![超级玛丽](assets/cases/mario/jump.jpg)](assets/cases/mario/fold-x-mario-5x.mp4)

[观看视频与关键截图](cases/08-mario.md) · [打开播放器](https://infiniteera-ai.github.io/Fold-X/cases/08-mario.html)

### 09 · 变化环境中的连续决策｜机器人配送与跟随

在城市仿真中，Fold-X 随天气、车流和行人变化调整动作，完成三次配送，每次送达后返回站点。另一段演示展示机器人跟随领路人，在目标短暂被遮挡后继续完成投递。


**5 倍速播放 · 约 4 分钟 · UE 仿真**

[![机器人快递员](assets/cases/robot/returned.jpg)](assets/cases/robot/foldx_three_orders_return_dynamic_20261117_v3_5x.mp4)

[观看视频与关键截图](cases/09-robot.md) · [打开播放器](https://infiniteera-ai.github.io/Fold-X/cases/09-robot.html)

**跟随目标，持续判断，完成投递**

在 UE 城市仿真中，Fold-X 支持机器人识别并跟随指定领路对象，在目标暂时被遮挡时保持任务连续性，并根据现场情况选择继续、减速或等待观察，直至完成投递。

[观看完整场景与结果 →](https://infiniteera-ai.github.io/Fold-X/cases/09-robot.html#follow-delivery)

### 10 · 多点协同决策｜交通信号调度

Fold-X 根据仿真中不断更新的车流，参与 62 个路口的信号决策。一个路口的放行会影响后续路段，局部选择需要放到整个路网中观察。

[![交通信号调度](assets/cases/traffic/overview.jpg)](assets/cases/traffic/fold-x-traffic-62.mp4)

[观看视频与关键截图](cases/10-traffic.md) · [打开播放器](https://infiniteera-ai.github.io/Fold-X/cases/10-traffic.html)

### 11 · 视频生成与跨镜头一致性

通过一段 50 秒科幻样片，展示一键视频生成的应用探索，重点观察跨镜头的人物外观、环境、光照与色彩衔接。

![一键视频生成 ·《静默载荷》](assets/cases/video-generation/ship.png)

[一键视频生成 ·《静默载荷》](cases/11-video-generation.md) · [观看视频](https://infiniteera-ai.github.io/Fold-X/cases/11-video-generation.html)

### 12 · 深度估算与三维重建

从一张厨房照片中看出前后景的远近，或用一段绕积木拍摄的视频，生成可旋转查看的三维模型。

![积木的三维重建表面，展示各部分的形状与相对大小。](assets/cases/depth-workbench/blocks-surface.jpg)


[案例详情](cases/12-depth-workbench.md) · [查看在线案例](https://infiniteera-ai.github.io/Fold-X/cases/12-depth-workbench.html)

## 如何接入 API

文字任务可用于分类、证据核验和评分，包括需要结合中文语境、指代与行业用语的判断。

**一份订单，一次回答五个问题**　在一次 Flash 接口实测中，应用只提交了一份订单记录：顾客已付款、已收到发票，包裹仍在仓库。一次请求里，Flash 分别判断了付款、收票和发货状态，并选出下一步动作“发货”和当前阶段“待发货”。

Flash-1.3 提供文字与图像接口。应用提交任务与可选项，收到判断后执行相应操作，并负责权限控制、异常回退与人工复核。Fold-X Max 已完成训练，各型号的接入安排可向团队咨询。

[接入说明](docs/api.md) · [申请试用](docs/contact.md) · [常见问题](docs/faq.md)

## 支撑能力探索的公开研究

三篇公开预印本，记录团队在推理质量、效率评估与数学任务表现方面的研究积累。它们提供研究依据与探索背景，不作为当前 Fold-X API 或十二个演示的直接性能认证。

- **[Virtual MoE：推理质量与可靠性](https://arxiv.org/abs/2504.03739)**：研究小模型场景中的推理质量与幻觉缓解；结论限于论文所测模型和任务。
- **[SemanticFold：同时考察效率与能力](https://arxiv.org/abs/2610.10304)**：考察压缩条件下不同能力指标是否得到保留。不同指标可能朝不同方向变化，单项改善不能代表所有能力同时提升。
- **[任务呈现与执行路径如何影响大模型数学表现](https://arxiv.org/abs/2611.11102)**：通过配对实验，研究任务呈现和可用信息对数学作答的影响，说明不同条件对结果的贡献与适用边界。

以上为 arXiv 预印本，不表示已通过同行评审或取得独立产品认证；实验条件与限制以各论文为准。此处不展开未公开的内部实现。

## 试用与联系

申请 API 试用或讨论业务场景，请联系 [刘先生 — msfocus@gmail.com](mailto:msfocus@gmail.com) 或 [黄先生 — huangminl4@hotmail.com](mailto:huangminl4@hotmail.com)。

[完整联系方式与电话](docs/contact.md) · [API能力与接入](docs/api.md) · [精简FAQ](docs/faq.md)

普通产品问题可在本仓库启用后的 **Issues** 标签页留言。密钥、客户资料与非公开商务信息请通过邮件沟通。

---

本仓库发布产品说明、评测引用与展示素材，核心实现和模型权重不在此发布。视频中的第三方素材署名见对应案例。
