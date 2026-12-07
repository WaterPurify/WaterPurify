<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0066b2,50:0d98ba,100:002ed4&height=200&section=header&text=Youngsu%20Jo&fontSize=60&fontAlignY=38&desc=AI%20Research%20Engineer%20%C2%B7%20Computer%20Vision%20%C2%B7%20Deep%20Learning&descSize=20&descAlignY=60&animation=twinkling&fontColor=ffffff" width="100%"/>

<a href="https://git.io/typing-svg"><img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=22&pause=1200&color=1E90FF&center=true&vCenter=true&width=620&lines=Computer+Vision+%C2%B7+Self-Supervised+Learning;Data-Centric+Model+Improvement;From+error+analysis+to+deployment" alt="Typing SVG" /></a>

<a href="mailto:ysjo032468@gmail.com"><img src="https://img.shields.io/badge/Email-ysjo032468@gmail.com-D14836?style=flat-square&logo=gmail&logoColor=white"/></a>
<a href="./portfolio/YoungsuJo_AI_Research_Portfolio.pdf"><img src="https://img.shields.io/badge/Portfolio-PDF-0066b2?style=flat-square&logo=adobeacrobatreader&logoColor=white"/></a>
<a href="./portfolio/YoungsuJo_Resume.pdf"><img src="https://img.shields.io/badge/Resume-PDF-0d98ba?style=flat-square&logo=readdotcv&logoColor=white"/></a>
<a href="https://doi.org/10.3390/s22208003"><img src="https://img.shields.io/badge/Sensors_2022-SCI-00ad43?style=flat-square"/></a>

</div>

<br>

## 👋 About Me

I'm an **AI Research Engineer** who improves models by finding where they actually fail. I analyze real inference errors, redesign datasets and class definitions, choose training strategies that fit the problem, and validate at the level the product cares about, all the way to deployment.

- 👁️ **Computer Vision** — image/video classification, detection, super-resolution
- 🔍 **Data-Centric** — Error Analysis → Dataset Curation → Class Redesign → Re-training
- 🧠 **Representation Learning** — Masked self-supervised pre-training with ViT, fine-tuning
- 🚀 **Real-World Validation** — video-level evaluation, product-logic simulation, encrypted model deployment
- 📄 **Research** — 5 publications (incl. SCI co-first author), NTIRE 2022 (CVPR Workshops) 5th place, Real track

<br>

## 💼 Experience

| Period | Organization | Role |
|:--|:--|:--|
| 2025.10 – Present | **Ainex Corporation** | AI Research Engineer · Video classification, detection, data pipelines |
| 2024.10 – 2025.10 | **Synergy AI** | AI Research Engineer · Self-supervised learning for signal prediction |
| 2021.10 – 2023.09 | **Sogang University × Samsung Electronics** | Graduate Researcher · Super-resolution, anomaly detection |

<br>

## 📊 Key Results

<table>
<tr>
<td align="center" width="25%"><b>Frame Classifier</b><br><h3>0.731 → 0.953</h3>Accuracy (4-class)</td>
<td align="center" width="25%"><b>SSL Pre-training</b><br><h3>0.60 → 0.80</h3>AUROC (5-fold CV)</td>
<td align="center" width="25%"><b>Detection False Positives</b><br><h3>17.8% → 5.6%</h3>Video-level</td>
<td align="center" width="25%"><b>Data Pipeline</b><br><h3>9,065 videos</h3>16.2 TB · 1,324 h</td>
</tr>
</table>

<br>

## 🔬 Projects

<details open>
<summary><b>01. Data-Centric Redesign of a Real-Time Frame Classifier + OCR Auto-Validation</b> · Ainex · 2025.10 – 2026.10</summary>
<br>

- **Problem** — The 7-class model misclassified frames from an under-represented imaging mode and confused informative vs. uninformative frames. Full-screen OCR extracted the correct name field only 7.7% of the time, forcing full manual review.
- **Approach** — Error analysis traced failures to missing data → added ~3,000 images of the missing mode, redefined labels by region (74,474 images total), and redesigned the taxonomy from **7 → 4 classes**.
- **Model** — EfficientNet-B0 for real-time inference + Focal Loss + Clamped Class-Balanced Sampling
- **Ops** — ROI-based OCR with multi-frame aggregation; cross-checked OCR against model predictions for automatic Pass/Fail
- **Results** — Accuracy **0.731 → 0.953**, Macro F1 0.729 → 0.945 · OCR time **−68.6%** · name match 7.7% → 93.5% · manual review 579 → 10 videos

</details>

<details>
<summary><b>02. Multi-Vendor Video Preprocessing Pipeline & Dataset Build</b> · Ainex · 2026.01 – Present</summary>
<br>

- Handled video formats from **3 manufacturers and 7 processor models**
- Built **9,065 preprocessed videos (16.20 TB, 1,324 hours)** of training data
- Verified output with source–crop matching and metadata checks: **98.73%** completion rate
- Cut total video length by 465 hours (26.0%), reducing downstream processing load

</details>

<details>
<summary><b>03. Landmark Detection: Cross-Device Error Analysis & Deployment</b> · Ainex · Solo project</summary>
<br>

- **Problem** — Device-specific image characteristics pushed video-level false-positive rates as high as 17.8%
- **Error Analysis** — Compared video-level inference with frame-level ground truth and found one shared false-positive pattern: a visually similar structure being mistaken for the target
- **Approach** — Refined labels around false positive/negative cases, rebuilt the training set with per-device augmentation and Clamped Class-Balanced Sampling. Prototyped a task-specific separation loss, but data rework gave the larger gain, so it became the main strategy.
- **Validation** — Separate Train / Valid / Video Test splits; **708 videos from 5 devices** evaluated at video level
- **Deployment** — Built a simulator that reproduces the product's decision logic, then shipped the model encrypted
- **Results** — Accuracy +0.6 to 4.8 %p on all 5 devices · worst-case false positives **17.8% → 5.6%**

</details>

<details>
<summary><b>04. Masked Self-Supervised ViT for Multi-Channel Signal Prediction</b> · Synergy AI · Solo project</summary>
<br>

- **Problem** — The ResNet baseline reached only 0.60 AUROC, and labeling at scale was too costly
- **Approach** — Denoising, peak-based segmentation and normalization → compared CNN / RNN / Transformer and chose **ViT** for masked SSL
- **SSL** — Pre-trained on **100K+ unlabeled recordings** with original / random-masked inputs, combining reconstruction and contrastive loss
- **Results** — Fine-tuned on a downstream dataset; 5-fold CV AUROC **0.60 → 0.80** · shipped as v2, submitted to an SCI journal

</details>

<details>
<summary><b>Additional Research</b> · Super-Resolution · Anomaly Detection · 3D Detection</summary>
<br>

- **SEM Image Super-Resolution** (Samsung Electronics) — Noise-injection paired dataset generation for unpaired noisy data; PSNR +0.68 dB, SSIM +0.028; published in *Sensors 2022*
- **Blind SR & Feature Adaptation** (Samsung Electronics) — Frequency-domain degradation classifier and general-purpose image restoration
- **Burst Super-Resolution** — ERDA alignment + attention fusion + MAP estimation; **NTIRE 2022 Real 5th / Synthetic 9th**
- **3D Object Detection for Autonomous Driving** (team lead, 4 members) — nuScenes mAP 0.5220 → 0.5352, NDS 0.6079 → 0.6170

</details>

<br>

## 📄 Publications

- **S.-J. Min\*, Y.-S. Jo\***, S.-J. Kang, "Super-Resolving Methodology for Noisy Unpaired Datasets," *Sensors* 22(20), 8003, 2022. **(SCI, co-first author)** [[DOI]](https://doi.org/10.3390/s22208003)
- **Y.-C. Nam\*, Y.-S. Jo\***, S.-J. Kang, "Burst Super Resolution Using Enhanced Residual Deformable Alignment and MAP Estimation for Display Resolution Enhancement," *IMID* 2022. **(co-first author)**
- G. Bhat et al. (incl. Y.-S. Jo), "NTIRE 2022 Burst Super-Resolution Challenge," *CVPR Workshops*, 2022.
- **Y.-S. Jo**, J. Lee, S.-J. Kang, "Image-Based EEG Emotion Classification Using a Real-Time Graph-Embedded Convolutional Network," IEIE Fall Conference, 2022. **(first author)**
- S.-J. Na, S.-J. Min, Y.-S. Jo, S.-J. Kang, "General-Purpose Anomaly Detection Using Feature Adaptation," Joint Conference on Signal Processing, 2022.

<br>

## 🎓 Education

- **M.S. Electronic Engineering**, Sogang University (2021 – 2023) — Thesis: *FPSSR: Frequency and Pixel-based Stereo Super Resolution*
- **B.S. Electrical Engineering**, Texas A&M University (2014 – 2021)

<br>

## 🛠️ Tech Stack

<p>
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white"/>
<img src="https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white"/>
<img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white"/>
<img src="https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white"/>
<img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white"/>
<img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black"/>
<img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white"/>
<img src="https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white"/>
<img src="https://img.shields.io/badge/MATLAB-0076A8?style=flat-square&logo=mathworks&logoColor=white"/>
</p>

**Models & Methods** · CNN · ViT · EfficientNet · Self-Supervised Learning · Custom Loss · Fine-tuning · Super-Resolution<br>
**Data & Evaluation** · Dataset Curation · Error Analysis · Cross-Validation · Video-Level Evaluation · Large-Scale Video Preprocessing<br>
**Deployment** · Model Encryption · Product-Logic Simulation · Docker

<br>

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/WaterPurify/WaterPurify/output/github-snake-dark.svg">
  <img alt="contribution snake" src="https://raw.githubusercontent.com/WaterPurify/WaterPurify/output/github-snake.svg" width="100%">
</picture>

<br><br>

<a href="https://hits.sh/github.com/WaterPurify/"><img alt="Hits" src="https://hits.sh/github.com/WaterPurify.svg?label=Visitors&color=0066b2"/></a>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:002ed4,50:0d98ba,100:0066b2&height=100&section=footer" width="100%"/>

</div>
