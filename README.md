 <div align="center">

<p align="center">
  <span style="font-size: 13px; letter-spacing: 2.5px; color: #2563EB; font-weight: 700; text-transform: uppercase;">
    Developer Portfolio &nbsp;·&nbsp; Data Science & Machine Learning
  </span>
</p>

# PRASANNASHREE B.

### Data Science &nbsp;·&nbsp; Machine Learning &nbsp;·&nbsp; Intelligent Systems

<p align="center">
  MCA student at Alliance University building practical machine learning models, predictive data pipelines, and computer vision systems.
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

</div>

| `01 / ACADEMIC BASE` | `02 / CORE FOCUS` | `03 / COMPUTER VISION` |
|:---|:---|:---|
| **MCA in Data Science**<br>Alliance University | **Applied ML & Predictive Modeling**<br>Feature Engineering & Imbalanced Data | **Biometric Vision Prototype**<br>ArcFace Embeddings & OpenCV Streaming |

---

### `01` &nbsp;//&nbsp; **ABOUT ME**

Hey! I'm **Prasannashree**, an MCA student specializing in Data Science at **Alliance University**.

I focus on practical machine learning: diagnosing data distributions, engineering resilient domain features, addressing real-world class imbalance, and serializing models for deployment. My work spans predictive classification, multivariate regression, computer vision prototypes, and Generative AI API integrations.

- 🔭 **Current Focus:** Deepening expertise in Machine Learning Engineering, modular workflows, and applied computer vision.
- 💡 **Engineering Philosophy:** Prioritizing clean data preprocessing, leak-free validation, and measurable business evaluation metrics over superficial modeling.

---

### `02` &nbsp;//&nbsp; **FLAGSHIP PROTOTYPE: BIOMETRIC COMPUTER VISION**

#### 👁️ **Cardless Biometric ATM Face Authentication Terminal (Prototype)**

*Real-Time Computer Vision &nbsp;·&nbsp; ArcFace Deep Embeddings &nbsp;·&nbsp; Flask & OpenCV*

A functional prototype exploring cardless biometric authentication to secure simulated ATM terminals. Built using deep facial representations, adaptive low-light enhancement, and spatial alignment checks to authenticate users against enrolled reference profiles.

```mermaid
flowchart LR
    A["Live Video Stream\n(Webcam / OpenCV)"] --> B["Face Detection & Alignment\n(MTCNN + Scale Verification)"]
    B --> C["Night Scan Boost\n(Lux Check + CLAHE)"]
    C --> D["Feature Extraction\n(ArcFace 512-D Embeddings)"]
    D --> E["Biometric Verification\n(Cosine Similarity >= 0.60)"]
    E --> F["Security Confirmation Lock\n(3 Consecutive Matched Frames)"]
    F --> G["Terminal Access Granted\n(Spoken Feedback & UI Modal)"]

    style A fill:#F8FAFC,stroke:#94A3B8,stroke-width:1px
    style B fill:#EFF6FF,stroke:#3B82F6,stroke-width:1.5px
    style C fill:#F8FAFC,stroke:#94A3B8,stroke-width:1px
    style D fill:#EFF6FF,stroke:#2563EB,stroke-width:1.5px
    style E fill:#F8FAFC,stroke:#94A3B8,stroke-width:1px
    style F fill:#EFF6FF,stroke:#1D4ED8,stroke-width:1.5px
    style G fill:#ECFDF5,stroke:#10B981,stroke-width:1.5px
```

| Technical Highlights | Implementation Details |
|:---|:---|
| **ArcFace 512-D Embeddings:** Extracts facial representations using pre-trained ArcFace networks, comparing live frames to cached reference vectors via Cosine Similarity (`threshold = 0.60`).<br><br>**ATM Night Scan Boost:** Evaluates ambient frame luminance in the LAB color space; triggers CLAHE and adaptive gamma LUTs when below 75 Lux.<br><br>**Anti-Crowding Guard:** Suspends authentication when multiple faces are detected in view. | **Centering & Scale Guidance:** Computes a real-time alignment score (verifying face bounding box is 18%–58% of frame width) with HUD prompts.<br><br>**Multi-Frame Confirmation Lock:** Requires 3 consecutive matched frames to mitigate transient optical noise and false triggers.<br><br>**Full-Stack Interface:** Flask server (`web_app.py`), HTML5 video/canvas capture, and browser speech synthesis.<br><br>**Repository:** [San-bytes/AU-Deep-Learning](https://github.com/San-bytes/AU-Deep-Learning) *(in `Dl Project`)* |

> 🔬 **Ongoing Research: DefectZero**
>
> Exploring few-shot industrial visual anomaly detection on the MVTec AD benchmark using patch-level feature extraction. Benchmark results and repository will be published upon experimental completion.

---

### `03` &nbsp;//&nbsp; **FEATURED PROJECTS & CASE STUDIES**

#### `01` &nbsp; **Customer Churn Prediction & Retention Engine**

*Supervised Classification &nbsp;·&nbsp; Imbalanced Learning &nbsp;·&nbsp; Telecommunications*

Predictive classification pipeline to identify subscription customers at risk of churn. Implemented **SMOTE** exclusively on training data to address minority class skew (26% churn rate) and compared Decision Tree and Random Forest classifiers.

```text
[Raw Customer Data] ➔ [Data Sanitization & One-Hot Encoding] ➔ [Stratified Train-Test Split] ➔ [Train-Set SMOTE Oversampling] ➔ [Random Forest + GridSearchCV] ➔ [Decision Threshold Tuning]
```

- **Technical Highlights:** Evaluated baseline models vs. SMOTE resampling. Baseline Random Forest achieved 78.2% accuracy but only 48% recall on churners; training with SMOTE increased churn recall to **68%** (and up to **83%** via threshold tuning down to 0.35), prioritizing the identification of at-risk accounts.
- **Technologies:** `Python` `Scikit-learn` `Imbalanced-learn (SMOTE)` `Pandas` `Matplotlib`
- **Source Code:** [Explore Repository →](https://github.com/San-bytes/Data-Science)

---

#### `02` &nbsp; **Bengaluru Residential Property Valuation Engine**

*Multivariate Regression &nbsp;·&nbsp; Domain Outlier Removal &nbsp;·&nbsp; Model Serialization*

End-to-end property price prediction system for the Bengaluru real estate market. Features custom range-string parsing for area, location dimensionality reduction, multi-stage outlier removal, and model persistence via **Pickle** with exported schema metadata for inference.

```text
[Bengaluru Housing Data] ➔ [Total Sqft Parsing (Average Ranges)] ➔ [Location Clustering (<= 10 to Other)] ➔ [Mean ± 1σ Price/Sqft Filtering] ➔ [LinearRegression + K-Fold ShuffleSplit] ➔ [Model.pickle + Columns.json]
```

- **Technical Highlights:**
  - **Feature Parsing:** Handled mixed square footage formats, converting ranges (e.g. `'2100 - 2850'`) to numerical midpoints.
  - **Outlier Filtering:** Applied domain checks (minimum 300 sqft/BHK, `bath <= bhk + 2`), filtered anomalous BHK price inversions, and removed price-per-sqft outliers outside **Mean ± 1 Standard Deviation** per location.
  - **Location Encoding:** Grouped locations with `<= 10` listings into `'other'` and applied one-hot encoding (`pd.get_dummies`) with dummy trap avoidance.
  - **Modeling & Serialization:** Evaluated candidate models via `GridSearchCV` and 5-fold `ShuffleSplit` cross-validation (R² approximately 0.84), serializing the trained model to `banglore_home_prices_model.pickle` with `columns.json`.
- **Technologies:** `Python` `Scikit-learn` `NumPy` `Pandas` `Pickle Serialization`
- **Source Code:** [Explore Repository →](https://github.com/San-bytes/ADS-House-Price-Prediction-Model)

---

#### `03` &nbsp; **Enterprise Business Analytics & KPI Suite**

*Business Intelligence &nbsp;·&nbsp; Exploratory Data Analysis &nbsp;·&nbsp; Multi-Domain Modeling*

A structured collection of 6 analytical case studies investigating enterprise operational data across multiple industries.

| Case Study | Analytical Scope & Deliverables |
|:---|:---|
| **IBM HR Attrition** | Evaluated employee turnover variables, linking overtime, monthly income, and years at company to attrition risk. |
| **Walmart Performance** | Explored weekly retail sales trends, department-level seasonality, and markdown impacts. |
| **Finance & Marketing** | Analyzed marketing campaign conversion funnels, acquisition costs, and financial liquidity ratios. |

- **Technologies:** `Power BI (.pbix)` `Python` `Pandas` `Matplotlib` `Executive Reporting`
- **Source Code:** [Explore Repository →](https://github.com/San-bytes/Data-Analytics-For-Business)

---

#### `04` &nbsp; **Context-Aware AI Weather Forecaster**

*Generative AI &nbsp;·&nbsp; REST API Integration &nbsp;·&nbsp; Frontend Engineering*

A dynamic weather dashboard combining live atmospheric telemetry from the **OpenWeather REST API** with the **Google Gemini AI API** to synthesize plain-language narrative weather briefings and contextual outdoor activity suggestions.

- **Technologies:** `JavaScript` `Google Gemini AI API` `OpenWeather REST API` `CSS3` `HTML5`
- **Source Code:** [Explore Repository →](https://github.com/San-bytes/Weather-Report-App)

---

### `04` &nbsp;//&nbsp; **TECHNICAL TOOLKIT**

| Domain | Verified Technologies & Frameworks |
|:---|:---|
| **Machine Learning & Modeling** | `Scikit-learn` `Supervised Learning (Regression & Classification)` `Imbalanced-learn (SMOTE)` `Feature Engineering` `Model Evaluation & Cross-Validation` `Model Serialization (Pickle)` |
| **Deep Learning & Computer Vision** | `ArcFace (DeepFace)` `OpenCV` `MTCNN` `Cosine Similarity` `Low-Light CLAHE Enhancement` `Convolutional Neural Networks (CNNs)` |
| **Data Science & Analytics** | `Python` `Pandas` `NumPy` `Matplotlib` `Exploratory Data Analysis (EDA)` `Outlier Detection` `Statistical Analysis` |
| **NLP & Generative AI** | `TF-IDF Vectorization` `Text Preprocessing & Tokenization` `NLTK` `Sentiment Analysis` `Google Gemini API` |
| **Data Systems & Development Tools** | `SQL` `MySQL` `SQLite` `Power BI (.pbix)` `Git` `GitHub` `VS Code` `Jupyter` `Flask` |

---

### `05` &nbsp;//&nbsp; **LET'S CONNECT**

I am open to discussions regarding **Data Science and Machine Learning** opportunities, computer vision projects, or predictive modeling challenges.

<div align="center">

<a href="https://www.linkedin.com/in/prasanna-shree-a3b890389/">
  <img src="https://img.shields.io/badge/Connect_on_LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
</a>
&nbsp;&nbsp;
<a href="mailto:prasannashree.a@gmail.com">
  <img src="https://img.shields.io/badge/Send_an_Email-2563EB?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/>
</a>
&nbsp;&nbsp;
<a href="https://github.com/San-bytes">
  <img src="https://img.shields.io/badge/Explore_Repositories-0F172A?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>
</a>

<br/><br/>

**PRASANNASHREE B.** &nbsp;·&nbsp; MCA in Data Science &nbsp;·&nbsp; Alliance University

</div>

---
