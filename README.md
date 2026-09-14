<div align="center">

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&size=26&duration=3200&pause=1000&color=D64545&center=true&vCenter=true&width=820&height=80&lines=Ngoc-Dung+Nguyen;AI+%2F+Machine+Learning+Researcher;Deep+Survival+Analysis+%7C+Clinical+Risk+Prediction;Medical+Foundation+Models+%7C+LLM+%2F+RAG)](https://ngocdung03.github.io)

<br/>

<a href="https://ngocdung03.github.io"><img src="https://img.shields.io/badge/Portfolio-1F2937?style=for-the-badge&logo=githubpages&logoColor=white" alt="Portfolio"></a>
<a href="mailto:ngocdungnguyen.hmu@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
<a href="https://www.linkedin.com/in/ngoc-dung-nguyen"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
<a href="#-selected-publications"><img src="https://img.shields.io/badge/Publications-5-8B1A1A?style=for-the-badge&logo=googlescholar&logoColor=white" alt="Publications"></a>
<img src="https://img.shields.io/badge/Seoul-South_Korea-4A5568?style=for-the-badge&logo=googlemaps&logoColor=white" alt="Seoul, South Korea">

<br/><br/>

> *Censoring, competing risks, and calibration are not footnotes in medical prediction —*
> *they decide whether a model is useful or misleading.*

</div>

---

<div align="center">

### 🧬 &nbsp; Deep Survival Analysis for Cancer Prevention &nbsp; 🧬
**Peer-reviewed neural-network survival analysis** — *Cancers*, 2023 &nbsp;|&nbsp; **4 years** modelling large prospective cohorts

</div>

---

## ◈ About

I am an **AI/ML researcher** in **Seoul, South Korea**, building deep-learning models that predict cancer risk from large-scale prospective cohort data — end to end, from the data pipeline through training and evaluation.

My path into machine learning came **through medicine rather than around it**. I trained in public health at Hanoi Medical University, then took an MSc at the National Cancer Center Graduate School of Cancer Science & Policy, where I spent two years applying survival analysis to prospective epidemiological cohorts. A later MSc in Financial Engineering added the stochastic-process and quantitative-modelling side.

The combination I care about is a practical one: **deep-learning engineering with a real understanding of the clinical outcome being modelled.** Most of my work is about respecting the statistics of time-to-event data while still using modern architectures.

**Working toward:** **clinical intelligence** — medical foundation models and retrieval-augmented language systems applied to real clinical questions. The evaluation discipline that time-to-event modelling forces on you (calibration, censoring, what the metric actually measures) is exactly what generative clinical systems currently lack, and it transfers directly.

<br/>

<div align="center">

| Survival & Risk Modelling | Biomedical Data Science |
|:---|:---|
| Deep survival networks — discrete & continuous time | Prospective cohort design & analytic-cohort definition |
| Cox proportional hazards baselines & diagnostics | Censoring, competing risks, informative missingness |
| Calibration over horizon, not just discrimination | Large biomedical dataset integration & cleaning |
| Multi-task risk across cancer types | Reproducible R / Python analysis pipelines |
| Attention mechanisms over patient features | Pre-specified statistical analysis plans |
| Retrieval-augmented generation over documents | Multimodal imaging + metadata study design |

</div>

---

## ◈ Selected Publications

<table>
<tr><td>

**🏅 A Study on Survival Analysis Methods Using Neural Networks to Prevent Cancers**<br/>
*Chulyoung B., Boseon K., Sunha J., Jonghoon L., **Dung NN***<br/>
`Cancers` · **2023**
> Neural-network approaches to time-to-event cancer risk, benchmarked against classical survival models.
> **My role:** deep survival modelling · data cleaning · analysis · manuscript

</td></tr>
<tr><td>

**Metabolic health and central obesity are significantly associated with an increased risk of thyroid cancer: Data from the Korean Genome and Epidemiology Study**<br/>
***Dung NN**, Jinhee K., Mikyung K.* &nbsp; · &nbsp; 🥇 *first author*<br/>
`Cancer Epidemiology, Biomarkers & Prevention` · **2021**
> Cross-classifying metabolic phenotype against central obesity in the KoGES cohort — the risk was not reducible to BMI alone.
> **My role:** research questions · data cleaning · survival analysis · manuscript

</td></tr>
<tr><td>

**A Systematic Review of Effort–Reward Imbalance among Health Workers**<br/>
*Huy NV, Mai DL, Thanh NV, **Dung NN**, Anh NT*<br/>
`Int. Journal of Health Planning and Management` · **2018**

</td></tr>
<tr><td>

**Patient satisfaction with health-care services at a national institute of ophthalmology**<br/>
*Huy NV, **Dung NN**, Hanh LT, Thanh NV* &nbsp; · &nbsp; 🥈 *second author*<br/>
`Int. Journal of Health Planning and Management` · **2017**
> **My role:** data collection · logistic-regression analysis · manuscript

</td></tr>
<tr><td>

**Cigarette Smoking among Adolescents aged 13–15 in Viet Nam: Results from GYTS 2014 Data**<br/>
*Huong LT, …, **Dung NN**, et al.*<br/>
`Asian Pacific Journal of Cancer Prevention` · **2016**
> **My role:** logistic-regression analysis · manuscript

</td></tr>
</table>

**Conference** — *APHA Annual Meeting & Expo*, **2018** · HPV cohort and progression of cervical intraepithelial neoplasia (survival analysis) · **Overseas Academic Conference Scholarship**, National Cancer Center

---

## ◈ Featured Research Code

<table>
<tr>
<td colspan="2">

### 🔬 [nDeep](https://github.com/ngocdung03/nDeep) &nbsp;—&nbsp; Deep Survival Analysis &nbsp;·&nbsp; ⭐ open source
> *Neural network for time-to-event cancer-risk prediction on prospective cohort data*

Cox proportional hazards is interpretable and hard to beat — when the hazard really is proportional and covariate effects are roughly linear. **nDeep replaces the linear predictor with a neural network while keeping the survival machinery intact.**

- Learns a **non-linear risk function** over covariates from prospective cohort data
- Handles **right-censored** observations natively, rather than collapsing the problem into fixed-horizon binary classification
- Produces **individual risk trajectories over time**, not a single scalar score
- Benchmarked against a **Cox PH baseline** on the same cohort and split, so any gain is attributable to the model rather than the preprocessing

`PyTorch` `Survival Analysis` `Cox PH baseline` `Prospective Cohorts` `Python`

</td>
</tr>
</table>

### 🧪 [biomed-rag](https://github.com/ngocdung03/biomed-rag) — Biomedical RAG with Span-Level Citations &nbsp;·&nbsp; ⭐ open source
> *Evidence-grounded question answering over PubMedQA, with retrieval, citation resolution and abstention reported as separate numbers*

An answer that cites a source is not the same as an answer the source supports. **This system attaches to every answer sentence a passage id and a character range that resolves to a real span of the retrieved abstract**, then measures each failure mode on its own instead of behind one aggregate score.

- **15,970-document corpus** built so abstention is measurable — for 30 held-out questions the gold documents are excluded from the index, so the evidence genuinely is absent
- **Three arms over identical questions** — closed book, BM25, and dense retrieval (S-PubMedBert → FAISS) — so any gain is attributable to retrieval rather than to the generator
- **Dense recall@5 97.2% against 93.9% for BM25** across 970 scored questions; decision accuracy rises from 10.0% closed book to 50.0% with retrieval
- **Citation spans machine-resolved for 62.5%** of BM25 answer sentences — resolution is checkable, whether the span *supports* the sentence needs human labels, and that distinction is kept explicit
- **Abstention is the weak result and is reported as one** — 20.0% BM25 / 13.3% dense on the unanswerable set. Calibrating it is the next piece of work
- **Mistral-7B-Instruct-v0.2 under 4-bit NF4**, served behind a single interface so the backend can be exchanged

`PyTorch` `Hugging Face Transformers` `FAISS` `BM25` `RAG` `Citation Evaluation` `Quantized Inference`

### 🧬 CHORALE — Cross-Vendor Liver Fibrosis Staging *(MICCAI 2026 CARE-Liver challenge)*
> *3D multi-parametric MRI staging and segmentation that has to survive a scanner vendor it never saw*

Cross-vendor domain shift is where medical imaging models quietly stop working. **CHORALE was evaluated by the challenge organisers on splits for which I never held labels.**

- **Held-out unseen-vendor AUC 0.8334** for cirrhosis detection; liver segmentation **Dice 0.9332 in-domain / 0.9409 unseen vendor**
- Full pipeline over T1, T2, DWI and GED1–4: **nnU-Net v2 segmentation, ShaSpec shared-specific fusion** for missing modalities, fine-tuned **SAM-Med3D**, radiomics-GBM ensemble, ordinal staging heads, Optuna search
- **Leave-one-vendor-out generalization study**, including documented negative results for domain-adversarial training, style alignment and mutual learning
- Delivered as **GPU Docker containers** to the official leaderboard; 460 training / 280 test cases
- Rebuilt from a pipeline that had scored 0.26 on the leaderboard against a local 0.92 — the repair was **leak-free seeded splits, mandatory run tagging, and versioned per-run metrics that are never overwritten**

`PyTorch` `nnU-Net` `SAM-Med3D` `3D MRI` `Domain Generalization` `Docker`

### 🎯 [CanAttend](https://github.com/ngocdung03/CanAttend) — Attention-Based Multi-Task Cancer Risk & Survival
> *PyTorch attention model for multi-task survival analysis across cancer types*

- **Multi-task learning** — predicts risk across **10 cancer types simultaneously**, sharing representation across related outcomes
- **Attention mechanisms** over patient features, surfacing which covariates drive an individual prediction
- Two prediction modes: **cancer development risk** for healthy individuals, and **survival probability** for diagnosed patients
- **Multiple horizons** — 5, 10, and 15-year predictions, evaluated by **Concordance Index**
- Trained on population-level health data

`PyTorch` `Attention` `Multi-Task Learning` `C-Index` `Survival Analysis`

### 💬 [rag-chatbot-streamlit](https://github.com/aio25-mix002/rag-chatbot-streamlit) — Retrieval-Augmented Generation over PDFs *(team project)*
> *Document question-answering with a locally served open-weights LLM — no hosted API in the loop*

Asked about a document it never saw in training, a language model can refuse or invent. **Retrieval removes the choice** — the source passages go into the prompt, narrowing the model's task from recall to reading comprehension, and making every answer traceable to the chunks that produced it.

- **Semantic chunking** at 95th-percentile embedding-similarity breakpoints, rather than fixed character windows that cut arguments in half
- **Chroma** vector store with a Vietnamese bi-encoder — retrieval quality is the real bottleneck in RAG, so the encoder matches the corpus language
- **Vicuna-7B under 4-bit NF4 quantization**, fitting a 7B model onto consumer or Colab GPUs; full-precision path retained for larger cards
- **LCEL pipeline** — retrieval, prompt, generation, and parsing composed as independently replaceable stages, with prompts versioned as files rather than buried in code
- Conversational memory over the recent turn window, so follow-up questions resolve against earlier context

`LangChain` `Chroma` `Hugging Face Transformers` `Quantized Inference` `Streamlit` `RAG`

---

## ◈ Research in Progress

### 🧠 Retinal Imaging and AI for Dementia Risk Prediction — *research proposal*
> *Canadian Longitudinal Study on Aging (CLSA) Comprehensive Cohort · March 2026*

A written research proposal — **no model has been trained and no results are reported.** It specifies a study design for predicting incident dementia from non-mydriatic colour fundus photography in the CLSA Comprehensive Cohort (n ≈ 30,000), with ICD-10-confirmed longitudinal outcomes.

- Three candidate pipelines specified and compared: **multimodal intermediate fusion** of image and clinical metadata, **machine-to-machine transfer** followed by risk prediction, and **segmentation-guided two-step prediction**
- An **image-quality screening stage**, since population-cohort fundus photography is acquired at eleven sites without pharmacological dilation
- Constrained by the cohort's design — CLSA collects no OCT or OCTA, so every method must work from standard 2D RGB photographs
- Evaluation framework specified over discrimination and calibration, consistent with the time-to-event framing of incident dementia

`Study Design` `Multimodal Deep Learning` `Retinal Imaging` `Neurodegeneration` `Cohort Data`

---

## ◈ Methods Toolkit

```
Survival Analysis     →  Cox PH · Kaplan-Meier · discrete-time hazards · competing risks
Deep Survival         →  DeepSurv-style risk nets · DeepHit · attention-based multi-task heads
Evaluation            →  Concordance Index · time-dependent AUC · calibration over horizon
                         Brier score · risk-stratified survival curves
Cohort Epidemiology   →  analytic-cohort definition · exposure windows · confounder adjustment
                         proportional-hazards diagnostics · informative-missingness handling
Classical ML          →  logistic regression · regularized GLMs · gradient boosting · feature selection
Architectures         →  Transformers · CNNs · LSTMs / RNNs · multi-task networks
LLM & Retrieval       →  retrieval-augmented generation · semantic chunking · vector stores
                         prompt templating · quantized local inference · conversational memory
```

---

## ◈ Tech Stack

<div align="center">

**Deep Learning** &nbsp;·&nbsp;
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![Transformers](https://img.shields.io/badge/Transformers-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-D00000?style=flat-square&logo=keras&logoColor=white)

**ML & Statistics** &nbsp;·&nbsp;
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=flat-square&logo=scipy&logoColor=white)
![lifelines](https://img.shields.io/badge/lifelines-2C7A7B?style=flat-square&logoColor=white)

**Languages** &nbsp;·&nbsp;
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![R](https://img.shields.io/badge/R-276DC3?style=flat-square&logo=r&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)
![STATA](https://img.shields.io/badge/STATA-1A5F7A?style=flat-square&logoColor=white)

**Platforms & Tooling** &nbsp;·&nbsp;
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-FF9900?style=flat-square&logo=amazonaws&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)

**LLM & Retrieval** &nbsp;·&nbsp;
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![Chroma](https://img.shields.io/badge/Chroma-4A5568?style=flat-square&logoColor=white)
![RAG](https://img.shields.io/badge/RAG-2C7A7B?style=flat-square&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![Quantization](https://img.shields.io/badge/4--bit_Quantization-6B46C1?style=flat-square&logoColor=white)

**Domain** &nbsp;·&nbsp;
![Cancer Epidemiology](https://img.shields.io/badge/Cancer_Epidemiology-8B1A1A?style=flat-square&logoColor=white)
![Biostatistics](https://img.shields.io/badge/Biostatistics-6B46C1?style=flat-square&logoColor=white)
![Clinical Cohorts](https://img.shields.io/badge/Clinical_Cohorts-2C5282?style=flat-square&logoColor=white)
![Medical Prognosis](https://img.shields.io/badge/Medical_Prognosis-2F855A?style=flat-square&logoColor=white)

</div>

---

## ◈ Experience

| Role | Period |
|:---|:---|
| **AI Researcher** · MoAdata | *Jan 2022 – present* |
| **Public Health / Data Researcher** · National Cancer Center, South Korea | *May 2020 – Dec 2021* |
| **Researcher** · Vietnam Institute of Applied Medicine | *Jun 2016 – Aug 2017* |
| **Research Assistant** · National COPD Prevention Project, Bach Mai Hospital | *Jan – Jun 2016* |

---

## ◈ Education

**MSc, Financial Engineering** — WorldQuant University, USA · 2021–2024 · *GPA 91/100*

**MSc, Public Health** — NCC Graduate School of Cancer Science & Policy, South Korea · 2017–2019 · *GPA 4.12/4.30*

**BSc, Public Health** — Hanoi Medical University, Vietnam · 2011–2015 · *GPA 7.64/10*

---

## ◈ Credentials & Continuous Learning

<div align="center">

<table>
<tr><td align="center">🧠</td><td><b>AI VIETNAM — AIO2025</b>, intensive AI/ML program <i>(2025)</i></td></tr>
<tr><td align="center">🩺</td><td><b>AI for Medical Prognosis</b> — deeplearning.ai</td></tr>
<tr><td align="center">☁️</td><td><b>AWS Machine Learning Fundamentals</b> — Udacity</td></tr>
<tr><td align="center">📈</td><td><b>Predictive Analytics Nanodegree</b> — Udacity</td></tr>
<tr><td align="center">🧮</td><td><b>Mathematics for Machine Learning</b> — Imperial College London</td></tr>
<tr><td align="center">🔬</td><td><b>Deep Learning with TensorFlow</b> — Codecademy</td></tr>
<tr><td align="center">🐳</td><td><b>Docker &amp; Kubernetes</b> · <b>Advanced Statistical Methods in Python</b></td></tr>
<tr><td align="center">📝</td><td><b>Good Clinical Practice</b> · <b>Writing in the Sciences</b> — Stanford</td></tr>
</table>

</div>

---

## ◈ Languages

<div align="center">

![English](https://img.shields.io/badge/English-IELTS_7.0-2C5282?style=flat-square)
![Korean](https://img.shields.io/badge/Korean-KIIP_Level_5-8B1A1A?style=flat-square)
![Vietnamese](https://img.shields.io/badge/Vietnamese-Native-2F855A?style=flat-square)

</div>

---

<div align="center">

**Open to research roles in medical foundation models, clinical LLM and retrieval systems, clinical prediction, and deep survival modelling.**

🌐 Full portfolio, publications, and CV → <a href="https://ngocdung03.github.io"><strong>ngocdung03.github.io</strong></a>

<br/>

<a href="mailto:ngocdungnguyen.hmu@gmail.com"><img src="https://img.shields.io/badge/Get_In_Touch-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Get In Touch"></a>

</div>

<!---
ngocdung03/ngocdung03 is a special repository — its README.md renders on the GitHub profile page.
--->
