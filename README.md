<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0b6e99,100:14b8a6&height=180&section=header&text=Pei-Yu%20Yu&fontSize=52&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=AI%20Engineer%20%C2%B7%20Medical%20Image%20Analysis%20%C2%B7%20Machine%20Learning&descAlignY=58&descSize=17" width="100%" />

**M.S. in Computer Science, Fu Jen Catholic University, Taiwan**

[![Paper](https://img.shields.io/badge/📄_Paper-Diagnostics_2026-0b6e99?style=for-the-badge)](https://www.mdpi.com/2075-4418/16/19/3210)
[![DOI](https://img.shields.io/badge/DOI-10.3390%2Fdiagnostics16193210-14b8a6?style=for-the-badge)](https://doi.org/10.3390/diagnostics16193210)
[![AWS](https://img.shields.io/badge/AWS_MLA--C01-Certified-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white)](https://aws.amazon.com/certification/certified-machine-learning-engineer-associate/)

</div>

---

## 📄 Featured Publication

<div align="center">

### CSFINet-Based Multimodal MRI Image Segmentation and Survival Prediction

**Jia-Lien Hsu & Pei-Yu Yu** · *Diagnostics* 2026, *16*(19), 3210

[📖 Read the Paper](https://www.mdpi.com/2075-4418/16/19/3210) &nbsp;·&nbsp; [💻 View the Code](https://github.com/Dannyyooo/CSFINet)

</div>

A two-stage framework for brain tumor analysis on the **BraTS 2020** dataset:

```mermaid
flowchart LR
    A["Multimodal MRI<br/>T1 · T1ce · T2 · FLAIR"] --> B["Stage 1<br/><b>CSFINet</b><br/>Segmentation"]
    B --> C["Whole-Tumor<br/>Mask"]
    C --> D["Stage 2<br/><b>3D CNN + MLP</b><br/>Clinical Fusion"]
    E["Clinical Data<br/>Age · Resection"] --> D
    D --> F["Survival<br/>Prediction"]
```

| | Result |
|---|---|
| 🎯 Segmentation (whole tumor) | Mean Dice **0.7849** vs. 0.5084 for an identically configured U-Net |
| 📈 Survival prediction | Best MAE **251.69 days** (image + age), 235 cases, patient-level 188/47 split |
| 🔍 Interpretability | Gradient SHAP + web prototype |
| ✍️ My contributions | Conceptualization · Methodology · **Software (sole)** · Writing – Original Draft |

> Exploratory study on a single cohort without external validation; not intended for clinical use.


<div align="center">

<img src="https://mdpi-res.com/d_attachment/diagnostics/diagnostics-16-03210/article_deploy/html/images/diagnostics-16-03210-g001.png" width="92%" alt="Stage one: CSFINet segmentation input and output" />

<sub><b>Figure 1.</b> Stage one — CSFINet brain tumor segmentation: multimodal MRI in, whole-tumor mask out.</sub>

<img src="https://mdpi-res.com/d_attachment/diagnostics/diagnostics-16-03210/article_deploy/html/images/diagnostics-16-03210-g002.png" width="92%" alt="Stage two: survival prediction input and output" />

<sub><b>Figure 2.</b> Stage two — survival-day prediction from the tumor mask and clinical features.</sub>

<img src="https://mdpi-res.com/d_attachment/diagnostics/diagnostics-16-03210/article_deploy/html/images/diagnostics-16-03210-g013.png" width="62%" alt="Segmentation comparison, ground truth vs CSFINet prediction" />

<sub><b>Figure 13.</b> Segmentation comparison (BraTS20_199, slice 98): ground truth (left, red) vs. CSFINet prediction (right, green).</sub>

<img src="https://mdpi-res.com/d_attachment/diagnostics/diagnostics-16-03210/article_deploy/html/images/diagnostics-16-03210-g014.png" width="62%" alt="Gradient SHAP explainability analysis" />

<sub><b>Figure 14.</b> Gradient SHAP attribution for the same slice — where the model looks when it predicts tumor.</sub>

</div>

<sub>Figures from Hsu & Yu, <i>Diagnostics</i> 2026, reproduced under the article's open-access license.</sub>

---

## 👋 About Me

- 🎓 **M.S.** Computer Science, Fu Jen Catholic University (2026) · **B.S.** Chung Hua University (2024)
- 🏅 AWS Certified Machine Learning Engineer – Associate (**MLA-C01**)
- 🏦 Deloitte Taiwan, FY27 Intern — Forensic & Financial Crime (AML anomaly detection research)
- 🤖 Built a personal Telegram assistant bot (Python + Gemini API, multi-turn memory, image analysis)
- 🧠 Interests: medical image segmentation · multimodal learning · survival prediction · explainable AI

## 🛠️ Tech Stack

<div align="center">

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonaws&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Three.js](https://img.shields.io/badge/Three.js-000000?style=for-the-badge&logo=threedotjs&logoColor=white)

</div>

## 🚀 Projects

| Project | Description |
|---|---|
| [**CSFINet**](https://github.com/Dannyyooo/CSFINet) | Official code for the *Diagnostics* 2026 paper — multimodal MRI segmentation + survival prediction |
| [**gold**](https://github.com/Dannyyooo/gold) | Gold price tracker web page |

---

<div align="center">

*Currently completing military service in Taiwan (Dec 2026 – Apr 2027) · Open to AI Engineer roles afterwards*

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:14b8a6,100:0b6e99&height=90&section=footer" width="100%" />

</div>
