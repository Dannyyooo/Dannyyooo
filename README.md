<div align="center">

**English** · [繁體中文](README.zh-TW.md)

# Pei-Yu Yu

AI Engineer · Medical Image Analysis · Machine Learning

**M.S. in Computer Science, Fu Jen Catholic University, Taiwan**


[![Paper](https://img.shields.io/badge/Paper-Diagnostics_2026-0b6e99?style=flat-square)](https://www.mdpi.com/2075-4418/16/19/3210)
[![DOI](https://img.shields.io/badge/DOI-10.3390%2Fdiagnostics16193210-14b8a6?style=flat-square)](https://doi.org/10.3390/diagnostics16193210)
[![Thesis](https://img.shields.io/badge/Thesis-NDLTD-2e7d32?style=flat-square)](https://hdl.handle.net/11296/j2b83g)
[![AWS](https://img.shields.io/badge/AWS_MLA--C01-Certified-FF9900?style=flat-square&logo=amazonaws&logoColor=white)](https://github.com/Dannyyu511/Dannyyu511/blob/main/AWS%20Certified%20Machine%20Learning%20Engineer%20-%20Associate%20certificate.pdf)

</div>

---

## Featured Publication

<div align="center">

### CSFINet-Based Multimodal MRI Image Segmentation and Survival Prediction

Jia-Lien Hsu & **Pei-Yu Yu** · *Diagnostics* 2026, *16*(19), 3210 · Published 2 October 2026 · 45 pages

Department of Computer Science and Information Engineering, Fu Jen Catholic University, New Taipei City, Taiwan

[Full Text on MDPI](https://www.mdpi.com/2075-4418/16/19/3210) &nbsp;·&nbsp; [DOI: 10.3390/diagnostics16193210](https://doi.org/10.3390/diagnostics16193210)

</div>

### My Role in This Paper — Pei-Yu Yu

I am the second author of this paper. As the sole **Software** contributor, I implemented the full pipeline myself: the CSFINet segmentation training and inference code, the four survival-prediction model configurations (image-only, image + age, image + resection, image + both), the Gradient SHAP interpretability analysis, and the web prototype interface. I also shared **Conceptualization** and **Methodology** with my advisor, and co-wrote the **original draft** of the manuscript.

### Abstract

**Background:** Brain tumors are highly lethal malignant neoplasms, for which accurate tumor segmentation and survival-day prediction are critical to treatment planning and prognostic assessment. This study establishes an exploratory two-stage analytical framework spanning multimodal MRI tumor segmentation and survival-day prediction.

**Methods:** Based on the **BraTS 2020** multimodal MRI dataset (T1, T1ce, T2, FLAIR), with patient age and extent-of-resection status as candidate clinical features. The 235 cases with survival labels were split at the patient level (188 training / 47 test, single 80:20 split). Stage one uses **CSFINet** for brain tumor segmentation; stage two feeds the binary whole-tumor mask, age, and resection status into survival-day prediction models. Four configurations — image-only, image + age, image + resection, image + both — are compared in ablation experiments, with **Gradient SHAP** for interpretability.

**Results:** CSFINet achieves Mean Dice **0.7849 ± 0.1937**, Precision 0.8739, Recall 0.7480, versus 0.5084 / 0.8676 / 0.3822 for a U-Net baseline trained under an identical configuration in this study. The image + age model yields the lowest survival error, **MAE 251.69 days** (95% CI [186.56, 336.79]), versus 279.41 days image-only; resection status brings no further improvement.

**Conclusions:** CSFINet improves whole-tumor segmentation relative to this identically configured U-Net baseline — not relative to the published state of the art — and including age was associated with lower survival-day prediction error in this cohort. The findings are exploratory, single-cohort, and not clinically actionable; the web interface is a research prototype.

### Method in Detail

**Stage 1 — Segmentation (CSFINet).** Each axial slice is a four-channel input (FLAIR, T1, T1ce, T2; 4 × 240 × 240), Z-score normalized per modality per patient. CSFINet's convolutional encoder extracts multi-scale features; the **Patch-wise Interaction Unit (PIU)** converts features at different scales into patch tokens and uses a Transformer to establish cross-scale associations, preserving shallow spatial detail (tumor boundaries, texture) alongside deep semantics. Fused features pass through **Feature-wise Interaction Units (FIU)**, which upsample, concatenate adjacent scales, and spatially align them with an estimated displacement field. The output is a four-class pixel classification (background, NCR/NET, ED, ET), merged into a binary whole-tumor mask.

**Stage 2 — Survival prediction.** The 3D whole-tumor mask (resized to 128 × 128 × 155) goes through a **3D CNN** for spatial/morphological features; standardized age and one-hot resection status go through an **MLP**; the representations are concatenated and fused to predict overall survival in days. Survival models are trained on ground-truth masks and evaluated on CSFINet-predicted masks.

**Baseline fairness.** U-Net and CSFINet share the same input, patient split, normalization, loss, learning rate, batch size, seed, early stopping, and inference pipeline — only the architecture differs. No slice-level partitioning is used anywhere, avoiding information leakage.

**Interpretability.** Gradient SHAP (zero baseline, 24 samples, attributions summed over four modalities) compares pixel-level attributions against expert annotations and predicted regions, examining where the model looks when it predicts tumor.

### Key Results

| Task | Model | Result |
|---|---|---|
| Segmentation | **CSFINet** | Dice **0.7849 ± 0.1937** · Precision 0.8739 · Recall 0.7480 |
| Segmentation | U-Net (identical config.) | Dice 0.5084 · Precision 0.8676 · Recall 0.3822 |
| Survival | Image only | MAE 279.41 days |
| Survival | **Image + Age** | MAE **251.69 days** (95% CI [186.56, 336.79]) |
| Survival | Image + Resection / + Both | No further improvement over image + age |

The Dice and recall gains are the substantive ones; the precision difference (+0.0063, 95% CI −0.0601 to 0.1086) is not distinguishable from zero. An MAE of ~252 days is roughly 57% of the reported median survival of glioblastoma — a research result, not a clinical tool.

### Author Contributions

| Contributor | Roles |
|---|---|
| Jia-Lien Hsu | Conceptualization · Methodology · Writing – Original Draft · Funding Acquisition |
| **Pei-Yu Yu** | Conceptualization · Methodology · **Software (sole)** · Writing – Original Draft |

### Paper Figures

<div align="center">

<img src="https://mdpi-res.com/d_attachment/diagnostics/diagnostics-16-03210/article_deploy/html/images/diagnostics-16-03210-g001.png" width="92%" alt="Stage one: CSFINet segmentation input and output" />

<sub><b>Figure 1.</b> Stage one — schematic of the input and output of the brain tumor image segmentation task.</sub>

<img src="https://mdpi-res.com/d_attachment/diagnostics/diagnostics-16-03210/article_deploy/html/images/diagnostics-16-03210-g002.png" width="92%" alt="Stage two: survival prediction input and output" />

<sub><b>Figure 2.</b> Stage two — schematic of the input and output of the survival prediction task.</sub>

<img src="https://mdpi-res.com/d_attachment/diagnostics/diagnostics-16-03210/article_deploy/html/images/diagnostics-16-03210-g003.png" width="92%" alt="Network architecture of CSFINet" />

<sub><b>Figure 3.</b> Network architecture of CSFINet: convolutional encoder, Patch-wise Interaction Unit (PIU), fusion modules, and Feature-wise Interaction Units (FIU).</sub>

<img src="https://mdpi-res.com/d_attachment/diagnostics/diagnostics-16-03210/article_deploy/html/images/diagnostics-16-03210-g007.png" width="92%" alt="Four survival prediction configurations" />

<sub><b>Figure 7.</b> Four survival-prediction configurations: (a) image only, (b) image + age, (c) image + resection status, (d) image + age + resection status. 3D-CNN imaging features fuse with clinical MLP features before the prediction head.</sub>

<img src="https://mdpi-res.com/d_attachment/diagnostics/diagnostics-16-03210/article_deploy/html/images/diagnostics-16-03210-g008.png" width="92%" alt="Absolute error distribution" />

<sub><b>Figure 8.</b> Distribution of absolute error in days for the image + age model over 47 test patients, stratified by resection status. 26 patients (55.3%) within 180 days; 35 (74.5%) within 360 days.</sub>

<img src="https://mdpi-res.com/d_attachment/diagnostics/diagnostics-16-03210/article_deploy/html/images/diagnostics-16-03210-g009.png" width="92%" alt="Residual distribution" />

<sub><b>Figure 9.</b> Prediction residuals of the image + age model over 47 test patients: 23 underestimated, 24 overestimated, with larger magnitudes on the underestimation side.</sub>

<img src="https://mdpi-res.com/d_attachment/diagnostics/diagnostics-16-03210/article_deploy/html/images/diagnostics-16-03210-g012.png" width="92%" alt="Slice-level Dice BraTS20_199" />

<sub><b>Figure 12.</b> Slice-level tumor pixel distribution and Dice variation for BraTS20_199 (patient whole-tumor Dice 0.909); predicted and ground-truth pixel counts track closely across the tumor range.</sub>

<img src="https://mdpi-res.com/d_attachment/diagnostics/diagnostics-16-03210/article_deploy/html/images/diagnostics-16-03210-g013.png" width="62%" alt="Segmentation comparison, ground truth vs CSFINet prediction" />

<sub><b>Figure 13.</b> Segmentation comparison for slice 98 of BraTS20_199: ground-truth whole-tumor contour (left, red) vs. CSFINet prediction (right, green).</sub>

<img src="https://mdpi-res.com/d_attachment/diagnostics/diagnostics-16-03210/article_deploy/html/images/diagnostics-16-03210-g014.png" width="62%" alt="Gradient SHAP explainability analysis" />

<sub><b>Figure 14.</b> Gradient SHAP explainability analysis for the same slice, attributions summed over the four modalities.</sub>

</div>

<sub>Figures from Hsu & Yu, <i>Diagnostics</i> 2026, reproduced under the article's open-access license. Funded by NSTC-114-2221-E-030-007 and NSTC-115-2221-E-030-017.</sub>

### Cite

```bibtex
@article{hsu2026csfinet,
  title   = {CSFINet-Based Multimodal MRI Image Segmentation and Survival Prediction},
  author  = {Hsu, Jia-Lien and Yu, Pei-Yu},
  journal = {Diagnostics},
  volume  = {16},
  number  = {19},
  pages   = {3210},
  year    = {2026},
  doi     = {10.3390/diagnostics16193210}
}
```

---

## About Me

- **M.S.** Computer Science, Fu Jen Catholic University (Sep 2024 – Jul 2026) · **B.S.** Computer Science, Chung Hua University (Sep 2020 – Jun 2024)
- Master's thesis: [基於 CSFINet 多模態 MRI 影像分割與生存預測](https://hdl.handle.net/11296/j2b83g) (National Digital Library of Theses and Dissertations in Taiwan)
- AWS Certified Machine Learning Engineer – Associate (**MLA-C01**)
- Deloitte Taiwan, FY27 Intern — Forensic & Financial Crime (AML anomaly detection research)
- Built a personal Telegram assistant bot (Python + Gemini API, multi-turn memory, image analysis)
- Interests: medical image segmentation · multimodal learning · survival prediction · explainable AI

## Tech Stack

<div align="center">

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonaws&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Three.js](https://img.shields.io/badge/Three.js-000000?style=for-the-badge&logo=threedotjs&logoColor=white)

</div>

## Projects

| Project | Description |
|---|---|
| [**gold**](https://github.com/Dannyyu511/gold) | Gold price tracker web page |

