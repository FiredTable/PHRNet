# PHRNet

**A Hierarchical Polarization-Based Highlight Removal Network with Frequency-Spatial Collaboration**

Junzhuo Zhou, Ye Qiu, Zhihe Liu, Jun Zou, Jia Hao, Wenli Li, Wenrong Si, Yiting Yu\*<br>
\* Corresponding author

## Overview

Strong reflections can hide fine texture and surface defects in an RGB image. PHRNet combines the RGB image with three linear Stokes components (S0, S1, and S2) estimated from polarization measurements of the same scene. Separate encoders extract features from each input. By combining these features at four scales, PHRNet can use structure visible in the polarization measurements to recover details obscured by highlights.

## Demo

<p align="center">
  <img src="./images/demo.gif" width="900" alt="Four moving dividers reveal the PHRNet reconstructions alongside the original inputs.">
</p>

The four dividers move in sync. Each panel shows the original input on the left and the PHRNet reconstruction on the right.

### Industrial surfaces

<p align="center">
  <img src="./images/demo_industrial.png" width="900" alt="Highlight removal on a plastic ball, a textured edge, a threaded fastener and a trim panel.">
</p>

From left to right, each row shows the input, a Stokes visualization, and the results of DHAN-SHR, AHA and PHRNet. For display only, S₀, S₁ and S₂ are independently rescaled within each image and mapped to red, green and blue, respectively.

### Everyday scenes

<p align="center">
  <img src="./images/demo_general.png" width="900" alt="Five-column comparison of highlight removal on a basket of produce and a red chili pepper.">
</p>

These examples from the [PSD dataset](https://github.com/jianweiguo/SpecularityNet-PSD) show how the three methods handle highlights on fruit and vegetable surfaces.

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

We thank [Guo et al.](https://doi.org/10.1145/3664647.3680745) for developing DHAN-SHR and sharing the dehighlight benchmark and [Wu et al.](https://doi.org/10.1109/TMM.2021.3107688) for sharing the polarization measurements in PSD. We also thank the SHIQ and SSHR teams for sharing their datasets and [Hu et al.](https://doi.org/10.1109/ICASSP48485.2024.10447916) for developing AHA.

Our encoder builds on [EfficientViT](https://doi.org/10.1109/ICCV51070.2023.01587). We thank the authors of [Swin Transformer](https://doi.org/10.1109/ICCV48922.2021.00986) and [Restormer](https://doi.org/10.1109/CVPR52688.2022.00564) for the shifted-window and transposed channel attention designs that informed PHRNet.
