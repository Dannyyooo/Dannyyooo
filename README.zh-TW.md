<div align="center">

[English](README.md) · **繁體中文**

# 余培郁

AI 工程師 · 醫學影像分析 · 機器學習

**輔仁大學資訊工程學系碩士**

[![Paper](https://img.shields.io/badge/Paper-Diagnostics_2026-0b6e99?style=flat-square)](https://www.mdpi.com/2075-4418/16/19/3210)
[![DOI](https://img.shields.io/badge/DOI-10.3390%2Fdiagnostics16193210-14b8a6?style=flat-square)](https://doi.org/10.3390/diagnostics16193210)
[![Thesis](https://img.shields.io/badge/Thesis-NDLTD-2e7d32?style=flat-square)](https://hdl.handle.net/11296/j2b83g)
[![AWS](https://img.shields.io/badge/AWS_MLA--C01-Certified-FF9900?style=flat-square&logo=amazonaws&logoColor=white)](https://github.com/Dannyyu511/Dannyyu511/blob/main/AWS%20Certified%20Machine%20Learning%20Engineer%20-%20Associate%20certificate.pdf)

</div>

---

## 期刊論文

<div align="center">

### CSFINet-Based Multimodal MRI Image Segmentation and Survival Prediction

Jia-Lien Hsu & **Pei-Yu Yu** · *Diagnostics* 2026, *16*(19), 3210 · 2026 年 10 月 2 日發表 · 45 頁

輔仁大學資訊工程學系，新北市，台灣

[MDPI 全文](https://www.mdpi.com/2075-4418/16/19/3210) &nbsp;·&nbsp; [DOI: 10.3390/diagnostics16193210](https://doi.org/10.3390/diagnostics16193210)

</div>

### 我在這篇論文的角色 — 余培郁

我是這篇論文的第二作者。作為 **Software（軟體）** 的唯一貢獻者，整條 pipeline 由我獨立實作：CSFINet 分割模型的訓練與推論程式、四種生存預測模型配置（僅影像、影像＋年齡、影像＋切除程度、影像＋兩者）、Gradient SHAP 可解釋性分析，以及網頁原型介面。我也與指導教授共同負責 **Conceptualization（概念發想）** 與 **Methodology（方法論）**，並共同撰寫論文初稿。

### 摘要

**背景：** 腦瘤是高度致命的惡性腫瘤，準確的腫瘤分割與生存天數預測對治療規劃與預後評估至關重要。本研究建立一個探索性的兩階段分析框架，涵蓋多模態 MRI 腦瘤分割與生存天數預測。

**方法：** 使用 **BraTS 2020** 多模態 MRI 資料集（T1、T1ce、T2、FLAIR），並以病患年齡與腫瘤切除程度作為候選臨床特徵。235 例具生存標籤的個案以病患為單位切分（訓練 188 例／測試 47 例，單次 80:20 切分）。第一階段以 **CSFINet** 進行腦瘤分割；第二階段將二元全腫瘤遮罩、年齡與切除程度輸入生存天數預測模型，比較四種配置（僅影像、影像＋年齡、影像＋切除程度、影像＋兩者）的消融實驗，並以 **Gradient SHAP** 進行可解釋性分析。

**結果：** CSFINet 的 Mean Dice 為 **0.7849 ± 0.1937**、Precision 0.8739、Recall 0.7480；本研究中以相同配置訓練的 U-Net 基準為 0.5084 / 0.8676 / 0.3822。影像＋年齡模型的生存預測誤差最低，**MAE 251.69 天**（95% CI [186.56, 336.79]），僅影像為 279.41 天；切除程度未帶來進一步改善。

**結論：** 相較於本研究相同配置的 U-Net 基準（而非已發表的 state of the art），CSFINet 改善了全腫瘤分割；在這個世代中，納入年齡與較低的生存天數預測誤差相關。研究結果屬探索性、單一世代，尚不能用於臨床；網頁介面為研究原型。

### 方法細節

**第一階段 — 分割（CSFINet）。** 每張軸向切片為四通道輸入（FLAIR、T1、T1ce、T2；4 × 240 × 240），依病患與模態做 Z-score 正規化。CSFINet 的卷積編碼器擷取多尺度特徵；**Patch-wise Interaction Unit（PIU）** 將不同尺度的特徵轉為 patch tokens，以 Transformer 建立跨尺度關聯，同時保留淺層空間細節（腫瘤邊界、紋理）與深層語意。融合後的特徵通過 **Feature-wise Interaction Units（FIU）**，上採樣並串接相鄰尺度，以估計的位移場做空間對齊。輸出為四類像素分類（背景、NCR/NET、ED、ET），再合併為二元全腫瘤遮罩。

**第二階段 — 生存預測。** 3D 全腫瘤遮罩（縮放至 128 × 128 × 155）通過 **3D CNN** 擷取空間與形態特徵；標準化年齡與 one-hot 切除程度通過 **MLP**；兩者串接融合後預測總生存天數。生存模型以真實遮罩訓練、以 CSFINet 預測遮罩評估。

**基準公平性。** U-Net 與 CSFINet 使用相同的輸入、病患切分、正規化、損失函數、學習率、batch size、隨機種子、early stopping 與推論流程，僅架構不同。全程不使用切片層級切分，避免資訊洩漏。

**可解釋性。** Gradient SHAP（零基準、24 個樣本、歸因加總四個模態）將像素層級歸因與專家標註及預測區域對照，檢視模型預測腫瘤時關注的位置。

### 主要結果

| 任務 | 模型 | 結果 |
|---|---|---|
| 分割 | **CSFINet** | Dice **0.7849 ± 0.1937** · Precision 0.8739 · Recall 0.7480 |
| 分割 | U-Net（相同配置） | Dice 0.5084 · Precision 0.8676 · Recall 0.3822 |
| 生存預測 | 僅影像 | MAE 279.41 天 |
| 生存預測 | **影像＋年齡** | MAE **251.69 天**（95% CI [186.56, 336.79]） |
| 生存預測 | 影像＋切除程度／＋兩者 | 相較影像＋年齡無進一步改善 |

Dice 與 recall 的提升是實質的；precision 差異（+0.0063，95% CI −0.0601 至 0.1086）與零無法區分。約 252 天的 MAE 約為膠質母細胞瘤報告中位生存期的 57%——這是研究結果，不是臨床工具。

### 作者貢獻

| 貢獻者 | 角色 |
|---|---|
| Jia-Lien Hsu | Conceptualization · Methodology · Writing – Original Draft · Funding Acquisition |
| **Pei-Yu Yu** | Conceptualization · Methodology · **Software（唯一）** · Writing – Original Draft |

### 論文圖表

<div align="center">

<img src="https://mdpi-res.com/d_attachment/diagnostics/diagnostics-16-03210/article_deploy/html/images/diagnostics-16-03210-g001.png" width="92%" alt="第一階段：CSFINet 分割輸入與輸出" />

<sub><b>Figure 1.</b> 第一階段 — 腦瘤影像分割任務的輸入與輸出示意圖。</sub>

<img src="https://mdpi-res.com/d_attachment/diagnostics/diagnostics-16-03210/article_deploy/html/images/diagnostics-16-03210-g002.png" width="92%" alt="第二階段：生存預測輸入與輸出" />

<sub><b>Figure 2.</b> 第二階段 — 生存預測任務的輸入與輸出示意圖。</sub>

<img src="https://mdpi-res.com/d_attachment/diagnostics/diagnostics-16-03210/article_deploy/html/images/diagnostics-16-03210-g003.png" width="92%" alt="CSFINet 網路架構" />

<sub><b>Figure 3.</b> CSFINet 網路架構：卷積編碼器、Patch-wise Interaction Unit（PIU）、融合模組與 Feature-wise Interaction Units（FIU）。</sub>

<img src="https://mdpi-res.com/d_attachment/diagnostics/diagnostics-16-03210/article_deploy/html/images/diagnostics-16-03210-g007.png" width="92%" alt="四種生存預測配置" />

<sub><b>Figure 7.</b> 四種生存預測配置：(a) 僅影像、(b) 影像＋年齡、(c) 影像＋切除程度、(d) 影像＋年齡＋切除程度。3D-CNN 影像特徵與臨床 MLP 特徵融合後送入預測頭。</sub>

<img src="https://mdpi-res.com/d_attachment/diagnostics/diagnostics-16-03210/article_deploy/html/images/diagnostics-16-03210-g008.png" width="92%" alt="絕對誤差分布" />

<sub><b>Figure 8.</b> 影像＋年齡模型在 47 位測試病患的絕對誤差天數分布，依切除程度分層。26 位（55.3%）誤差在 180 天內；35 位（74.5%）在 360 天內。</sub>

<img src="https://mdpi-res.com/d_attachment/diagnostics/diagnostics-16-03210/article_deploy/html/images/diagnostics-16-03210-g009.png" width="92%" alt="殘差分布" />

<sub><b>Figure 9.</b> 影像＋年齡模型在 47 位測試病患的預測殘差：23 位低估、24 位高估，低估側幅度較大。</sub>

<img src="https://mdpi-res.com/d_attachment/diagnostics/diagnostics-16-03210/article_deploy/html/images/diagnostics-16-03210-g012.png" width="92%" alt="BraTS20_199 切片 Dice" />

<sub><b>Figure 12.</b> BraTS20_199 各切片腫瘤像素分布與 Dice 變化（病患全腫瘤 Dice 0.909）；預測與真實像素數在腫瘤範圍內高度吻合。</sub>

<img src="https://mdpi-res.com/d_attachment/diagnostics/diagnostics-16-03210/article_deploy/html/images/diagnostics-16-03210-g013.png" width="62%" alt="分割比較，真實標註與 CSFINet 預測" />

<sub><b>Figure 13.</b> BraTS20_199 第 98 張切片的分割比較：真實全腫瘤輪廓（左，紅色）與 CSFINet 預測（右，綠色）。</sub>

<img src="https://mdpi-res.com/d_attachment/diagnostics/diagnostics-16-03210/article_deploy/html/images/diagnostics-16-03210-g014.png" width="62%" alt="Gradient SHAP 可解釋性分析" />

<sub><b>Figure 14.</b> 同一切片的 Gradient SHAP 可解釋性分析，歸因加總四個模態。</sub>

</div>

<sub>圖表取自 Hsu & Yu, <i>Diagnostics</i> 2026，依文章開放取用授權轉載。經費來源：NSTC-114-2221-E-030-007 與 NSTC-115-2221-E-030-017。</sub>

### 引用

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

## 關於我

- **碩士** 輔仁大學資訊工程學系（2024/9 – 2026/7）· **學士** 中華大學資訊工程學系（2020/9 – 2024/6）
- 碩士論文：[基於 CSFINet 多模態 MRI 影像分割與生存預測](https://hdl.handle.net/11296/j2b83g)（臺灣博碩士論文知識加值系統）
- AWS Certified Machine Learning Engineer – Associate（**MLA-C01**）
- 勤業眾信 Deloitte Taiwan，FY27 Intern — Forensic & Financial Crime（AML 異常偵測研究）
- 開發個人 Telegram 助理機器人（Python + Gemini API、多輪記憶、影像分析）
- 研究興趣：醫學影像分割 · 多模態學習 · 生存預測 · 可解釋 AI

## 技術棧

<div align="center">

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonaws&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Three.js](https://img.shields.io/badge/Three.js-000000?style=for-the-badge&logo=threedotjs&logoColor=white)

</div>

## 專案

| 專案 | 說明 |
|---|---|
| [**gold**](https://github.com/Dannyyu511/gold) | 黃金價格追蹤網頁 |

