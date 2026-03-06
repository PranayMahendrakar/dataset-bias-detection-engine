# 🧠 Dataset Bias Detection Engine

> Automatically detect hidden biases in datasets for Responsible AI development.

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![HTML](https://img.shields.io/badge/built%20with-HTML%2FCSS%2FJS-orange)
![Bias Types](https://img.shields.io/badge/bias%20types-10%2B-red)
![Status](https://img.shields.io/badge/status-active-brightgreen)

## 🚀 Live Demo

Open `index.html` in any modern browser — **no installation required!**

## 🎯 What This Tool Detects

| Bias Type | Description | Impact |
|-----------|-------------|--------|
| ♀️ Gender Bias | Unequal representation of gender groups | Employment, Healthcare |
| 🌍 Geographic Bias | Over/under-representation of regions | Census, Resource Allocation |
| 🌎 Cultural Bias | Cultural group disparities | Healthcare, Education |
| 👥 Racial/Ethnic Bias | Racial group imbalances | Criminal Justice, Credit |
| 💰 Socioeconomic Bias | Income/class disparities | Education, Housing |
| 🌿 Age Bias | Age group skew | Employment, Healthcare |
| 📍 Urban/Rural Bias | Geographic density imbalance | Census, Infrastructure |
| 💬 Language Bias | Language group underrepresentation | NLP, Education |

## ✨ Features

- **Upload CSV datasets** or use built-in sample datasets
- **Overall Bias Score** (0-100) with animated ring visualization
- **Bias type breakdown** with percentage severity meters
- **Distribution charts** for group representation
- **Representation gap analysis** with gap visualization
- **Automated bias report** with risk levels (Low/Medium/High/Critical)
- **Mitigation strategies** with specific actionable recommendations
- **Export report** to text file for documentation

## 📊 Sample Datasets

| Dataset | Rows | Bias Focus |
|---------|------|-----------|
| Employment | 45,000 | Gender, Age, Ethnic |
| Census | 120,000 | Geographic, Urban/Rural |
| Healthcare | 32,000 | Cultural, Ethnic |
| Credit Scoring | 88,000 | Racial, Gender, Geographic |
| Education | 19,000 | Socioeconomic, Geographic |

## 🔧 How to Use

1. Open `index.html` in a browser
2. **Upload your CSV** or click a sample dataset button
3. Click **🔍 Analyze for Biases**
4. Watch the animated analysis pipeline run
5. Review the **bias score**, **type breakdown**, and **charts**
6. Read the **detailed bias report** and **mitigation strategies**
7. Click **Export Report** to save results

## 🤖 Mitigation Strategies Provided

For each detected bias, the engine provides:
- **Specific technique recommendations** (e.g., SMOTE, stratified sampling)
- **Fairness framework suggestions** (IBM AI Fairness 360, FairML)
- **Feature audit guidance** (proxy variable removal)
- **Algorithm-level fixes** (demographic parity, equalized odds)
- **Tagged action items** for easy filtering

## 📂 Project Structure

```
dataset-bias-detection-engine/
├── index.html        # Complete single-file bias detection app
└── README.md         # This file
```

## 📝 Risk Levels

| Score | Risk | Color |
|-------|------|-------|
| 0-30 | Low | 🟢 Green |
| 31-50 | Medium | 🟡 Yellow |
| 51-75 | High | 🟠 Orange |
| 76-100 | Critical | 🔴 Red |

## 🌏 Responsible AI Context

Biased datasets lead to discriminatory AI systems. This tool is essential for:
- Pre-training dataset audits
- Regulatory compliance (EU AI Act, NIST AI RMF)
- Fairness documentation
- Model card generation
- Bias bounty programs

## 📄 License

MIT License

---

**Built with ❤️ by [PranayMahendrakar](https://github.com/PranayMahendrakar) for Responsible AI**
