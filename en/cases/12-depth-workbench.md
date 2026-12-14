# Case 12 · Depth estimation and 3D reconstruction

[中文版](../../cases/12-depth-workbench.md) · [All cases](../README.md)

Estimate depth from a kitchen photo, or turn a short video taken around a stack of blocks into a 3D model you can rotate.

## Explore the kitchen photo

Compare the counter in the foreground with the distant doorway in the photo and depth map. The workbench reported 0.86 seconds of model inference for this image.

![Kitchen photo](../../assets/cases/depth-workbench/kitchen-photo.jpg)

![Estimated depth. The nearby counter appears warm, the distant doorway cool.](../../assets/cases/depth-workbench/kitchen-depth.jpg)

## Reconstruct the blocks

The input was an eight-second video taken around a stack of blocks. In our demo run, the workbench aligned all 80 views and reported 63.1 seconds for reconstruction. The reconstructed surface shows the shapes and relative sizes of the blocks.

![Reference frame from the orbit video](../../assets/cases/depth-workbench/blocks-frame.jpg)

![Reconstructed 3D surface of the blocks, shown at relative scale.](../../assets/cases/depth-workbench/blocks-surface.jpg)
