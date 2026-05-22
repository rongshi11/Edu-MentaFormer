# Edu-MentaFormer

**Deep Learning-Based Mental Health Prediction in Students**

This repository contains the full implementation of **Edu-MentaFormer**, a multi-stream transformer model that predicts student mental health conditions (depression, anxiety, stress) by fusing text-based and academic performance data.

---

## 📁 Repository Structure

```
Edu-MentaFormer/
│
├── SCIpaper.ipynb                               # Phase 1 — Dataset Acquisition & Preprocessing
├── Phase_2_—_Edu_MentaFormer_Architecture.ipynb # Phase 2 — Model Architecture
├── Phase_3_—_Training_&_Evaluation_Loop.ipynb   # Phase 3 — Training & Evaluation
├── Phase_4_—_Baselines_+_Ablation_Study.ipynb   # Phase 4 — Baselines & Ablation
├── Phase_5_—_Interpretability_(SHAP_+_Attention_Visualization.ipynb  # Phase 5 — Interpretability
└── README.md
```

---

## 📦 Datasets

This project uses **3 publicly available datasets**, downloaded automatically via the Kaggle API in Phase 1:

| # | Dataset | Source |
|---|---------|--------|
| 1 | Student Mental Health Survey | [Kaggle – shariful07/student-mental-health](https://www.kaggle.com/datasets/shariful07/student-mental-health) |
| 2 | Depression Student Dataset | [Kaggle – ikynahidwin/depression-student-dataset](https://www.kaggle.com/datasets/ikynahidwin/depression-student-dataset) |
| 3 | UCI Student Performance | [UCI ML Repository](https://archive.ics.uci.edu/ml/datasets/Student+Performance) |

> **Note:** Datasets are NOT included in this repository. They are downloaded programmatically in `SCIpaper.ipynb` (Cell 4) using the Kaggle API. See setup instructions below.

---

## ⚙️ Requirements

Install all dependencies by running **Cell 1** of `SCIpaper.ipynb`, or manually:

```bash
pip install transformers==4.40.0
pip install datasets==2.19.0
pip install kaggle
pip install imbalanced-learn
pip install nltk
pip install pandas numpy scikit-learn matplotlib seaborn tqdm
```

> All notebooks are designed to run on **Google Colab** with Google Drive mounted.

---

## 🚀 How to Run

Follow the phases **in order**. Each notebook picks up where the previous one saved outputs to Google Drive.

### Step 1 — Setup Kaggle API
Before running Phase 1, you need a Kaggle API token:
1. Go to [kaggle.com](https://www.kaggle.com) → Account → **Create New Token**
2. This downloads a `kaggle.json` file with your username and key
3. In `SCIpaper.ipynb` Cell 3, replace the placeholders:
   ```python
   KAGGLE_USERNAME = 'your_kaggle_username'
   KAGGLE_TOKEN    = 'your_kaggle_api_key'
   ```

### Step 2 — Run Phase 1 (Data Preprocessing)
Open `SCIpaper.ipynb` in Google Colab and run all cells top to bottom.

This will:
- Mount your Google Drive
- Download all 3 datasets via Kaggle API
- Preprocess text stream (cleaning + MentalBERT tokenization)
- Preprocess academic stream (feature engineering + temporal sequences)
- Construct labels (depression / anxiety / stress + severity)
- Apply SMOTE for class imbalance
- Split data 70% train / 10% val / 20% test
- Save all `.pt` split files and preprocessing config to Google Drive

### Step 3 — Run Phases 2–5 in Order

| Phase | Notebook | Description |
|-------|----------|-------------|
| 2 | `Phase_2_—_Edu_MentaFormer_Architecture.ipynb` | Define the dual-stream transformer model |
| 3 | `Phase_3_—_Training_&_Evaluation_Loop.ipynb` | Train and evaluate the model |
| 4 | `Phase_4_—_Baselines_+_Ablation_Study.ipynb` | Compare with baselines; ablation experiments |
| 5 | `Phase_5_—_Interpretability_(SHAP_+_Attention_Visualization.ipynb` | SHAP values + attention heatmaps |

---

## 🗂️ Google Drive Output Structure

After Phase 1 completes, the following folder structure is created in your Google Drive:

```
MyDrive/
└── EduMentaFormer/
    ├── raw/
    │   ├── mental_health/
    │   ├── depression/
    │   └── uci_performance/
    └── processed/
        ├── tokenizer/
        ├── train.pt
        ├── val.pt
        ├── test.pt
        └── preprocessing_config.json
```

---

## 📋 Phase 1 Checklist

After running `SCIpaper.ipynb`, all of the following should be complete:

- [x] Dependencies installed
- [x] Google Drive mounted and directories created
- [x] Kaggle API configured
- [x] Dataset 1: Student Mental Health downloaded
- [x] Dataset 2: Depression Dataset downloaded
- [x] Dataset 3: UCI Student Performance downloaded
- [x] Text stream: cleaned with negation preservation
- [x] Text stream: tokenized with MentalBERT (128 tokens)
- [x] Academic stream: 10 features engineered
- [x] Academic stream: temporal sequences (N, 3, 8) built
- [x] Academic stream: normalized with MinMaxScaler
- [x] Labels: depression / anxiety / stress + severity constructed
- [x] Cross-dataset fusion via stratified pairing
- [x] SMOTE class imbalance handling applied
- [x] Train / Val / Test split (70 / 10 / 20) stratified
- [x] All `.pt` split files saved to Google Drive
- [x] Preprocessing config JSON saved

---

## 📄 Citation

If you use this code in your research, please cite our paper:

```
@article{eduMentaFormer2025,
  title   = {Deep Learning-Based Mental Health Prediction in Students},
  author  = {[Authors]},
  journal = {[Journal/Conference]},
  year    = {2025}
}
```

---

## 📬 Contact

For questions or issues, please open a GitHub Issue or contact the authors.
