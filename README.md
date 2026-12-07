<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0066b2,50:0d98ba,100:002ed4&height=200&section=header&text=Youngsu%20Jo&fontSize=60&fontAlignY=38&desc=AI%20Research%20Engineer%20%C2%B7%20Medical%20AI%20%C2%B7%20Computer%20Vision&descSize=20&descAlignY=60&animation=twinkling&fontColor=ffffff" width="100%"/>

<a href="https://git.io/typing-svg"><img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=22&pause=1200&color=1E90FF&center=true&vCenter=true&width=620&lines=Medical+AI+%C2%B7+Endoscopy+%C2%B7+ECG;Data-Centric+Model+Improvement;From+error+analysis+to+product+deployment" alt="Typing SVG" /></a>

<a href="mailto:ysjo032468@gmail.com"><img src="https://img.shields.io/badge/Email-ysjo032468@gmail.com-D14836?style=flat-square&logo=gmail&logoColor=white"/></a>
<a href="./portfolio/YoungsuJo_AI_Research_Portfolio.pdf"><img src="https://img.shields.io/badge/Portfolio-PDF-0066b2?style=flat-square&logo=adobeacrobatreader&logoColor=white"/></a>
<a href="./portfolio/YoungsuJo_Resume.pdf"><img src="https://img.shields.io/badge/Resume-PDF-0d98ba?style=flat-square&logo=readdotcv&logoColor=white"/></a>
<a href="https://doi.org/10.3390/s22208003"><img src="https://img.shields.io/badge/Sensors_2022-SCI-00ad43?style=flat-square"/></a>

</div>

<br>

## 👋 About Me

의료 영상·생체신호 기반 **AI 연구원**입니다. 실제 추론 오류를 분석해 원인을 찾고, **데이터셋 재설계 · 학습 전략 · Video-Level 검증**으로 모델을 개선한 뒤 제품 배포까지 이어가는 일을 합니다.

- 🏥 **Medical AI** — 내시경 영상 (Selector · Cecum Detection · OCR), 12-Lead ECG 부정맥 예측
- 🔍 **Data-Centric** — Error Analysis → Dataset Curation → Class Redesign → Re-training
- 🚀 **Real-World** — 실제 검사 영상 Video Test, 제품 판정 로직 시뮬레이션, 모델 암호화 배포
- 📄 **Research** — 논문 5편 (SCI 공동 제1저자 포함), NTIRE 2022 (CVPR Workshops) Real 5위

<br>

## 💼 Experience

| Period | Company | Role |
|:--|:--|:--|
| 2025.10 – Present | **아이넥스 코퍼레이션** | AI 연구원 · 내시경 AI (Selector · Cecum · OCR · 데이터 구축) |
| 2024.10 – 2025.10 | **시너지에이아이** | AI 연구원 · 12-Lead ECG SSL 부정맥 예측 |
| 2021.10 – 2023.09 | **서강대학교 × 삼성전자 산학** | 대학원 연구 · SEM Super-Resolution, Blind SR |

<br>

## 📊 Key Results

<table>
<tr>
<td align="center" width="25%"><b>Endoscopy Selector</b><br><h3>0.731 → 0.953</h3>Accuracy (4-Class)</td>
<td align="center" width="25%"><b>ECG Arrhythmia</b><br><h3>0.60 → 0.80</h3>AUROC (5-Fold CV)</td>
<td align="center" width="25%"><b>Cecum Detection</b><br><h3>17.8% → 5.6%</h3>False Positive (EPK8020)</td>
<td align="center" width="25%"><b>Data Build</b><br><h3>9,065 videos</h3>16.2TB · 1,324 h</td>
</tr>
</table>

<br>

## 🔬 Projects

<details open>
<summary><b>01. 내시경 Selector 분류 모델 개선 & OCR 자동 검수</b> · 아이넥스 코퍼레이션 · 2025.10 – 2026.10</summary>
<br>

- **Problem** — 7-Class 구조에서 NBI 영상의 Outbody 오분류, Info/Uninfo 혼동. 전체 화면 OCR로 Patient Name 일치율 7.7%
- **Approach** — 추론 오류 분석으로 NBI 데이터 부족 확인 → NBI 약 3,000장 추가, 해부학 영역 기준 라벨 재정의(총 74,474장), **7 → 4 Class** 재설계
- **Model** — EfficientNet-B0 (실시간 추론) + Focal Loss + Clamped Class-Balanced Sampling
- **Ops** — ROI OCR + 다중 프레임 통합, OCR·모델 예측 교차검증으로 Pass/Fail 자동 판정
- **Results** — Accuracy **0.731 → 0.953**, Macro F1 0.729 → 0.945, Gastro F1 0.609 → 0.985 · OCR 처리 시간 **−68.6%** · Patient Name 일치율 7.7 → 93.5% · 수동 검수 579 → 10건

</details>

<details>
<summary><b>02. 다중 장비 내시경 전처리 운영·품질 검증 & 학습 데이터 구축</b> · 아이넥스 코퍼레이션 · 2026.01 – Present</summary>
<br>

- Olympus · Pentax · Fujifilm **3개 제조사, 7종 Processor** 영상 형식 대응
- 위내시경 4,986건 · 대장내시경 4,079건, 총 **9,065건 (16.20TB, 1,324시간)** 전처리 데이터 구축
- 원본–Crop 매칭 및 메타데이터 검사로 품질 검증, 처리 완료율 **98.73%**
- 전처리로 영상 길이 465.48시간 (26.01%) 감소

</details>

<details>
<summary><b>03. Cecum 탐지 모델 개선, 장비별 오류 분석 & 제품 배포</b> · 아이넥스 코퍼레이션 · 단독 수행</summary>
<br>

- **Problem** — 장비별 영상 특성 차이로 Video-Level 오탐지율 최대 17.8%
- **Error Analysis** — 비디오 추론 결과와 프레임 GT 비교 → ICV 주름을 AO로 오인하는 공통 False Positive 패턴 발견
- **Approach** — 오탐·미탐 사례 중심 라벨 정제와 데이터 재구성, 장비별 보강 + Clamped Class-Balanced Sampling. Task-Specific Separation Loss 초기 실험 후 데이터 재구성을 주요 전략으로 채택
- **Validation** — Train / Valid / Video Test 분리, **5개 장비 · 708개 영상** Video-Level 평가
- **Deployment** — ENAD 판정 로직 시뮬레이션 환경 구축, 모델 암호화 배포
- **Results** — 5개 장비 정확도 +0.6 ~ 4.8%p · EPK8020 오탐지율 **17.8% → 5.6%**, CV290 16.2% → 11.5%

</details>

<details>
<summary><b>04. 12-Lead ECG Self-Supervised Learning 부정맥 예측</b> · 시너지에이아이 · 단독 수행</summary>
<br>

- **Problem** — 기존 ResNet AUROC 0.60으로 사내 목표 미달, 대규모 라벨링 비용
- **Approach** — 노이즈 제거 · R-Peak Segmentation · 정규화 → CNN/RNN/Transformer 비교 후 **ViT** 채택
- **SSL** — 무라벨 ECG **10만 건 이상**, Original / Random-Masked 입력, Reconstruction + Contrastive Loss
- **Results** — Holter Fine-tuning, 5-Fold CV 기준 14일 이내 부정맥 예측 AUROC **0.60 → 0.80** · 사내 2차 버전 배포, SCI 저널 투고

</details>

<details>
<summary><b>Additional Research</b> · Super-Resolution · Anomaly Detection · 3D Detection</summary>
<br>

- **반도체 SEM Super-Resolution** (삼성전자 산학) — Noise Injection 기반 Paired Dataset 생성, PSNR +0.68 dB · SSIM +0.028, *Sensors 2022*
- **Blind SR & Feature Adaptation** (삼성전자 산학) — 주파수 영역 특징 기반 열화 분류 모듈, 범용 이미지 복원
- **Burst Super-Resolution** — ERDA 정렬 + Attention Fusion + MAP 추정, **NTIRE 2022 Real 5위 / Synthetic 9위**
- **자율주행 3D Object Detection** (4인 팀장) — nuScenes mAP 0.5220 → 0.5352, NDS 0.6079 → 0.6170

</details>

<br>

## 📄 Publications

- **S.-J. Min\*, Y.-S. Jo\***, S.-J. Kang, "Super-Resolving Methodology for Noisy Unpaired Datasets," *Sensors* 22(20), 8003, 2022. **(SCI, co-first author)** [[DOI]](https://doi.org/10.3390/s22208003)
- **Y.-C. Nam\*, Y.-S. Jo\***, S.-J. Kang, "Burst Super Resolution Using Enhanced Residual Deformable Alignment and MAP Estimation for Display Resolution Enhancement," *IMID* 2022. **(co-first author)**
- G. Bhat et al. (incl. Y.-S. Jo), "NTIRE 2022 Burst Super-Resolution Challenge," *CVPR Workshops*, 2022.
- **조영수**, 이제임스, 강석주, "실시간 Graph-Embedded Convolutional Network를 이용한 이미지 기반의 EEG 감정 분류," 대한전자공학회 추계학술대회, 2022. **(first author)**
- 나송주, 민성준, 조영수, 강석주, "Feature Adaptation을 사용한 범용적인 Anomaly Detection 구현," 신호처리합동학술대회, 2022.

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
**Deployment** · Model Encryption · Product Simulation · Docker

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
