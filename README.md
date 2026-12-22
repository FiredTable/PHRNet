# PHRNet

**A Hierarchical Polarization-Based Highlight Removal Network with Frequency-Spatial Collaboration**

Junzhuo Zhou, Ye Qiu, Zhihe Liu, Jun Zou, Jia Hao, Wenli Li, Wenrong Si, Yiting Yu\*<br>
\* Corresponding author

## Overview

Strong reflections can hide fine texture and surface defects in an RGB image. PHRNet combines the RGB image with three linear Stokes components (S0, S1, and S2) estimated from polarization measurements of the same scene. Separate encoders extract features from each input. By combining these features at four scales, PHRNet can use structure visible in the polarization measurements to recover details obscured by highlights.

## Demo

<p align="center">
  <img src="./images/demo.gif" width="320" alt="A moving divider reveals the surface contour hidden by glare on a plastic ball.">
</p>

The divider moves across a single photograph. The left side shows the input and the right side shows the PHRNet reconstruction.

### Industrial surfaces

![Input, Stokes visualization, and PHRNet output for a plastic ball, a textured edge, a threaded fastener, and a trim panel.](./images/demo_industrial.png)

The first row shows the same scene as the animation. These four examples come from the training, validation, and test splits of our industrial dataset and illustrate the visual effect of highlight removal.

In each row, the columns show the input, a Stokes visualization, and the PHRNet output. For display, we independently rescale S0, S1, and S2 within each image and map them to red, green, and blue, respectively. The model uses the numerical Stokes components directly.

### Everyday scenes

![Input, Stokes visualization, and PHRNet output for a basket of produce and a red chili pepper.](./images/demo_general.png)

These examples from the [PSD dataset](https://github.com/jianweiguo/SpecularityNet-PSD) show how highlight removal affects the appearance of fruit and vegetable surfaces. The middle column uses the same color mapping as above.

## Environment

We used an NVIDIA GeForce RTX 4090 for the GPU benchmarks. The versions below describe our local development environment.

### Base environment

```bash
conda create -n PHRNet python=3.10.18
conda activate PHRNet
python -m pip install torch==2.8.0 torchvision==0.23.0 --index-url https://download.pytorch.org/whl/cu128
```

### Main dependencies

| Component | Local versions |
| --- | --- |
| Model | timm 1.0.26, einops 0.8.2 |
| Image processing | NumPy 2.2.6, Pillow 12.2.0, opencv-python 5.0.0.93, Albumentations 2.0.8 |
| Training and evaluation | Accelerate 1.13.0, TorchMetrics 1.9.0, TensorBoard 2.20.0, torchinfo 1.8.0 |
| Configuration and progress reporting | PyYAML 6.0.2, tqdm 4.65.2 |

## Datasets

* [PHRNet Dataset](https://ieee-dataport.org/documents/phrnet-dataset)
* [dehighlight](https://www.kaggle.com/datasets/xuhangc/acm-mm-2024-dehighlight-dataset)
* [PSD](https://github.com/jianweiguo/SpecularityNet-PSD)
* [SHIQ](https://github.com/fu123456/SHIQ)
* [SSHR](https://github.com/fu123456/TSHRNet?tab=readme-ov-file)

## Code and pretrained models

Upon publication, we will release the code, model configurations, pretrained weights, our industrial dataset, and instructions for preparing the public datasets. We will also provide the full environment specification and instructions for reproducing the results in this repository.

## Acknowledgments

We thank [Guo et al.](https://doi.org/10.1145/3664647.3680745) for making the dehighlight benchmark available for our RGB experiments and [Wu et al.](https://doi.org/10.1109/TMM.2021.3107688) for sharing the polarization measurements in PSD. We also thank the teams behind SHIQ and SSHR for sharing their datasets.

Our encoder builds on [EfficientViT](https://doi.org/10.1109/ICCV51070.2023.01587). We thank the authors of [Swin Transformer](https://doi.org/10.1109/ICCV48922.2021.00986) and [Restormer](https://doi.org/10.1109/CVPR52688.2022.00564) for the shifted-window and transposed channel attention designs that informed PHRNet.
