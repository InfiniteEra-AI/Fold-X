# 案例 12 · 深度估算与三维重建

[English](../en/cases/12-depth-workbench.md) · [全部案例](../README.md)

从一张厨房照片中看出前后景的远近，或用一段绕积木拍摄的视频，生成可旋转查看的三维模型。

## 看照片里的远近

对照厨房照片和深度图，可以分辨出近处的台面和远处的门洞。这张样图在本次演示中显示的模型推理用时为 0.86 秒。

![厨房示例原图](../assets/cases/depth-workbench/kitchen-photo.jpg)

![估算深度图。近处的台面呈暖色，远处的门洞呈冷色。](../assets/cases/depth-workbench/kitchen-depth.jpg)

## 绕积木看一圈

输入素材是一段 8 秒的彩色积木环拍视频。本次演示配准了全部 80 个视角，页面显示重建用时 63.1 秒。下图展示积木的形状和相对大小。

![积木环拍视频参考帧](../assets/cases/depth-workbench/blocks-frame.jpg)

![积木的三维重建表面，展示各部分的形状与相对大小。](../assets/cases/depth-workbench/blocks-surface.jpg)
