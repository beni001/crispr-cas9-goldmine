# 🧬 CRISPR-Cas9 Goldmine

CRISPR-Cas9 Goldmine is a reproducible data pipeline that processes raw CRISPR gene-editing datasets into machine learning-ready formats. It merges, cleans, and engineers biologically meaningful features from dbGuide and CRISPRoffT datasets, producing a high-quality output CSV for modeling sgRNA-target editing efficiency. Built for bioinformaticians, researchers, and ML engineers working on gene editing, safety optimization, or CRISPR tool development.

![Colab Badge](https://colab.research.google.com/assets/colab-badge.svg)
[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR_USERNAME/crispr-cas9-goldmine/blob/main/CRISPR_Cas9_Goldmine.ipynb)

---

## 📌 Overview

CRISPR-Cas9 Goldmine is a streamlined, modular notebook that:
- ✅ Cleans and validates sgRNA-target DNA datasets
- ✅ Unifies formats from `dbGuide` and `CRISPRoffT`
- ✅ Generates biologically meaningful features (GC content, mismatches, bulges)
- ✅ Outputs a "goldmine" CSV dataset ready for ML modeling

> Built to enable faster iteration for bioinformaticians, biologists, and machine learning engineers working on gene editing.

---

## 🔧 How to Use

### ⚡ Option 1: Run in Colab

Click the badge below to open the notebook in Google Colab:

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR_USERNAME/crispr-cas9-goldmine/blob/main/CRISPR_Cas9_Goldmine.ipynb)

---

### 🛠 Option 2: Run Locally

```bash
git clone https://github.com/YOUR_USERNAME/crispr-cas9-goldmine.git
cd crispr-cas9-goldmine
pip install -r requirements.txt
jupyter notebook


📂 Directory Structure

crispr-cas9-goldmine/
├── CRISPR_Cas9_Goldmine.ipynb
├── data/
│   ├── raw/
│   └── processed/

Place your raw files inside:

bash
Copy
Edit
data/raw/
├── CRISPRoffT_dataset.tsv
├── dbGuide_dataset.csv


🧠 Features Engineered
💥Mismatch Count – total nucleotide mismatches between sgRNA and target

💥Mismatch Position – string of comma-separated positions

💥Bulge Detection – flag for structural indels

💥GC Content – sgRNA and target DNA separately


💾 Output
Final dataset is saved to:

data/processed/goldmine_crispr_dataset.csv

🧪 Dataset Sources

dbGuide  https://sgrnascorer.cancer.gov/dbguide

CRISPRoffT https://ccsm.uth.edu/CRISPRoffT/download.html

You must download and place them manually into the data/raw/ folder.

