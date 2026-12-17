# 案例 02 · 酒店查房｜物品清点、摆放与床品检查

[返回案例目录](../README.md) · [English](../en/cases/02-hotel-inspection.md) · [查看照片与定位框](https://infiniteera-ai.github.io/Fold-X/cases/02-hotel-inspection.html)

**物品摆放 · 8 张现场照片　｜　床品发丝 · 1 段独立视频**

照片中的品牌标识已遮挡。检查结果来自原图，定位框保持原位。工作人员先圈出检查区域，检查冰箱和洗手台时还需标出前沿。处理建议依据物品定位和本店摆放要求生成。问答与定位有时会不一致，需由工作人员复核。

## 冰箱水瓶

两瓶水应并排放在箱体底层，门架不计入底层数量。

**查房提示词**

1. 冰箱箱体底层是否恰有两瓶水？不要计入门架。
2. 冰箱门架上是否有一瓶水？

对照查房时，在每个问题前加上

> 左图 A 为陈列样片，右图 B 为本次现场。参照 A，只判断右图 B：

| A · 陈列样片 | B · 现场照片 | 定位结果与处理建议 |
|---|---|---|
| <a href="../assets/cases/hotel-inspection/13071.png"><img width="180" src="../assets/cases/hotel-inspection/13071.png" alt="A · 陈列样片"></a> | <a href="../assets/cases/hotel-inspection/13070.png"><img width="180" src="../assets/cases/hotel-inspection/13070.png" alt="B · 现场图 01"></a> | **一瓶放在门架** <br>冰箱底层定位到 1 瓶<br>底层仅定位到一瓶。请检查门架；若另一瓶在门架，请移回底层。 |
| <a href="../assets/cases/hotel-inspection/13071.png"><img width="180" src="../assets/cases/hotel-inspection/13071.png" alt="A · 陈列样片"></a> | <a href="../assets/cases/hotel-inspection/13069.png"><img width="180" src="../assets/cases/hotel-inspection/13069.png" alt="B · 现场图 02"></a> | **两瓶前后错开** <br>定位到 2 件 · 距前沿 142.6 / 82.6 px<br>前后错开。请将两件物品并排摆齐后复拍。 |
| <a href="../assets/cases/hotel-inspection/13071.png"><img width="180" src="../assets/cases/hotel-inspection/13071.png" alt="A · 陈列样片"></a> | <a href="../assets/cases/hotel-inspection/13071.png"><img width="180" src="../assets/cases/hotel-inspection/13071.png" alt="B · 现场图 03 · 此图同时用作样片"></a> | **两瓶基本齐平** 此图同时用作样片<br>定位到 2 件<br>两件物品基本齐平，可保持原位。 |

## 洗手台漱口杯

两只漱口杯应并排摆放，杯底到台面前沿的距离应接近。

**查房提示词**

1. 洗手盆旁是否可见两只漱口杯？
2. 两只杯子是否明显前后错开？

对照查房时，在每个问题前加上

> 左图 A 为陈列样片，右图 B 为本次现场。参照 A，只判断右图 B：

| A · 陈列样片 | B · 现场照片 | 定位结果与处理建议 |
|---|---|---|
| <a href="../assets/cases/hotel-inspection/13085.jpg"><img width="180" src="../assets/cases/hotel-inspection/13085.jpg" alt="A · 陈列样片"></a> | <a href="../assets/cases/hotel-inspection/13080.jpg"><img width="180" src="../assets/cases/hotel-inspection/13080.jpg" alt="B · 现场图 01"></a> | **两杯前后错开** <br>定位到 2 件 · 距前沿 471.9 / 623.2 px<br>前后错开。请将两件物品并排摆齐后复拍。 |
| <a href="../assets/cases/hotel-inspection/13085.jpg"><img width="180" src="../assets/cases/hotel-inspection/13085.jpg" alt="A · 陈列样片"></a> | <a href="../assets/cases/hotel-inspection/13081.jpg"><img width="180" src="../assets/cases/hotel-inspection/13081.jpg" alt="B · 现场图 02"></a> | **两杯基本齐平** <br>定位到 2 件<br>两件物品基本齐平，可保持原位。 |
| <a href="../assets/cases/hotel-inspection/13085.jpg"><img width="180" src="../assets/cases/hotel-inspection/13085.jpg" alt="A · 陈列样片"></a> | <a href="../assets/cases/hotel-inspection/13085.jpg"><img width="180" src="../assets/cases/hotel-inspection/13085.jpg" alt="B · 现场图 03 · 此图同时用作样片"></a> | **两杯基本齐平** 此图同时用作样片<br>定位到 2 件<br>两件物品基本齐平，可保持原位。 |

## 淋浴架洗浴用品

三只白色泵瓶应靠拢摆放，间距大致相同。

**查房提示词**

1. 置物架上是否恰有三只白色泵瓶？
2. 是否有一只泵瓶明显远离其余两只？

对照查房时，在每个问题前加上

> 左图 A 为陈列样片，右图 B 为本次现场。参照 A，只判断右图 B：

| A · 陈列样片 | B · 现场照片 | 定位结果与处理建议 |
|---|---|---|
| <a href="../assets/cases/hotel-inspection/13079.png"><img width="180" src="../assets/cases/hotel-inspection/13079.png" alt="A · 陈列样片"></a> | <a href="../assets/cases/hotel-inspection/S1.png"><img width="180" src="../assets/cases/hotel-inspection/S1.png" alt="B · 现场图 01"></a> | **仅定位到两只** <br>定位到 2 件<br>定位到两只泵瓶。按三瓶配置，请核对品类并补齐。 |
| <a href="../assets/cases/hotel-inspection/13079.png"><img width="180" src="../assets/cases/hotel-inspection/13079.png" alt="A · 陈列样片"></a> | <a href="../assets/cases/hotel-inspection/S2.png"><img width="180" src="../assets/cases/hotel-inspection/S2.png" alt="B · 现场图 02"></a> | **三只间距不均** <br>定位到 3 件 · 相邻间距 353.0 / 116.5 px<br>数量齐全，请将间距较大的相邻泵瓶靠拢后复拍。 |

点击照片可查看大图。距离单位为图像像素。冰箱和洗手台各有一张现场图也用作陈列样片。以上结果仅展示查房流程，无法据此估算其他门店的准确率。

## 床品检查 · 疑似发丝

检查范围设为“只检查床品”。Fold-X 在两个时间点标出疑似发丝，工作人员可放大红框区域，判断是否需要重新清洁。

| 检查步骤 | 视频截图 |
|---|---|
| 限定检查范围 · 只检查床品 | [![限定检查范围 · 只检查床品](../assets/cases/fine-detail/scope.jpg)](../assets/cases/fine-detail/scope.jpg) |
| 红框定位 · 两个候选时间点 | [![红框定位 · 两个候选时间点](../assets/cases/fine-detail/candidates.jpg)](../assets/cases/fine-detail/candidates.jpg) |
| 放大复核 · 查看疑似发丝 | [![放大复核 · 查看疑似发丝](../assets/cases/fine-detail/detail.jpg)](../assets/cases/fine-detail/detail.jpg) |

[案例 06 · 精细视觉质检](06-fine-detail.md) · 这组截图来自案例 06 的独立视频。两个时间点可能拍到同一处，实际情况需人工确认。

**关联能力**　[03 · 自然语言画面检索](03-visual.md) · [04 · 以图检索](04-image-search.md) · [05 · 视觉细节解读](05-art.md) · [06 · 精细视觉质检](06-fine-detail.md)
