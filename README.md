<div align="center">

<p align="center">
  <span style="font-size: 13px; letter-spacing: 2.5px; color: #2563EB; font-weight: 700; text-transform: uppercase;">
    Developer Portfolio &nbsp;·&nbsp; Data Science & Machine Learning
  </span>
</p>

# PRASANNASHREE B.
### Data Science &nbsp;·&nbsp; Machine Learning &nbsp;·&nbsp; Intelligent Systems

<p align="center" style="max-width: 720px; color: #475569; font-size: 16px; line-height: 1.6;">
  <i>Transforming complex, high-dimensional data into robust predictive architectures and production-oriented intelligence.</i>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/prasanna-shree-a3b890389/">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
  </a>
  &nbsp;
  <a href="https://github.com/San-bytes">
    <img src="https://img.shields.io/badge/GitHub-0F172A?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>
  </a>
  &nbsp;
  <a href="mailto:prasannashree.a@gmail.com">
    <img src="https://img.shields.io/badge/Email-2563EB?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/>
  </a>
</p>

<br/>

</div>

| `01 / ACADEMIC BASE` | `02 / CORE FOCUS` | `03 / RESEARCH DIRECTION` |
|:---|:---|:---|
| **MCA in Data Science**<br>Alliance University | **Applied ML & Predictive Systems**<br>Feature Engineering & Imbalanced Data | **Industrial Anomaly Detection**<br>Few-Shot Learning with PatchCore |

---

### `01` &nbsp;//&nbsp; **BACKGROUND & PERSPECTIVE**

Hey! I'm **Prasannashree**, an MCA student specializing in Data Science at **Alliance University**.

I focus on the complete machine learning lifecycle: diagnosing underlying data distributions, engineering resilient features, resolving real-world irregularities like severe target class imbalance, and taking models from exploration into deployment artifacts.

- 🔬 **Research & Practice:** Bridging foundational machine learning theory with practical software engineering.
- ⚙️ **Engineering Mindset:** Prioritizing modular architectures, reproducible pipelines, and measurable evaluation metrics over superficial modeling.
- 🎯 **Current Trajectory:** Deepening expertise in Machine Learning Engineering, computer vision, and predictive systems.

---

### `02` &nbsp;//&nbsp; **FEATURED RESEARCH & ONGOING WORK**

#### 🔬 **DefectZero — Few-Shot Industrial Anomaly Detection**
*Industrial Computer Vision &nbsp;·&nbsp; PatchCore Architecture &nbsp;·&nbsp; MVTec AD Benchmark*

Traditional industrial quality inspection faces a fundamental challenge: anomalous manufacturing defects are rare, unpredictable, and expensive to collect in bulk. **DefectZero** explores unsupervised and few-shot visual anomaly detection to localize physical defects with high precision without requiring large sets of defective training images.

```mermaid
flowchart LR
    A["Nominal Images\n(MVTec AD Dataset)"] --> B["Deep Feature Extractor\n(WideResNet50-2 Layers 2 & 3)"]
    B --> C["Patch-Level Feature Space\n(Spatial Neighborhoods)"]
    C --> D["Coreset Subsampling\n(Minimax Facility Location)"]
    D --> E["Memory Bank\n(Nominal Representations)"]
    E --> F["Anomaly Scoring\n(PatchCore Nearest-Neighbor)"]
    F --> G["Defect Segmentation\n& Heatmap Localization"]

    style A fill:#F8FAFC,stroke:#94A3B8,stroke-width:1px
    style B fill:#EFF6FF,stroke:#3B82F6,stroke-width:1.5px
    style C fill:#F8FAFC,stroke:#94A3B8,stroke-width:1px
    style D fill:#EFF6FF,stroke:#2563EB,stroke-width:1.5px
    style E fill:#F8FAFC,stroke:#94A3B8,stroke-width:1px
    style F fill:#EFF6FF,stroke:#1D4ED8,stroke-width:1.5px
    style G fill:#ECFDF5,stroke:#10B981,stroke-width:1.5px
```

| Technical Architecture | Experimental Framework |
|:---|:---|
| • **Backbone:** WideResNet50-2 pre-trained feature hierarchies<br>• **Paradigm:** PatchCore patch-level memory representation<br>• **Memory Optimization:** Greedy coreset subsampling | • **Benchmark:** MVTec Anomaly Detection (MVTec AD)<br>• **Evaluation:** Image-level AUROC & Pixel-level PRO metrics<br>• **Repository:** [`San-bytes/Capestone-ZeroDefect`](https://github.com/San-bytes/Capestone-ZeroDefect) *(In Development)* |

---

### `03` &nbsp;//&nbsp; **SELECTED WORK & CASE STUDIES**

#### `01` &nbsp; **Customer Churn Prediction & Retention Engine**
*Supervised Classification &nbsp;·&nbsp; Imbalanced Learning &nbsp;·&nbsp; Telecommunications*

Customer attrition poses a direct revenue risk in subscription services. This project implements an end-to-end predictive pipeline on telecom customer records, addressing severe target class skew through **Synthetic Minority Over-sampling Technique (SMOTE)** and evaluating tree-based classifiers with a focus on recall for high-risk churners.
