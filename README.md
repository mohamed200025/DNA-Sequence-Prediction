
Mohamed Ournani <mohamedournani50@gmail.com>
14:25 (il y a 1 minute)
À mohamedibrahim31044376

# 🧬 DNA Sequence Dataset Analysis

This project analyzes a DNA sequence dataset sourced from the **NCBI Gene Database**.  
It aims to uncover insights about **gene structure**, **annotations**, and **sequence repetitions**, and to explore **biological diversity** across gene types and descriptions.

---

## 📂 Dataset Overview

- **Source**: NCBI Gene Database  
- **File**: `DNA_Sequence_Prediction.csv`  
- **Size**: ~3.8MB  
- **Columns**:
  - `Symbol` – Gene identifier (e.g., LOC numbers or tRNA names)
  - `Description` – Textual annotation of the gene function or type
  - `GeneType` – Biological class (e.g., protein-coding, pseudogene, rRNA, etc.)
  - `GeneGroupMethod` – Grouping method (uniform: *NCBI Ortholog*)
  - `NucleotideSequence` – Raw DNA sequence (A, T, C, G)

---

## 📊 Exploratory Analysis

### 🔹 Description Column

- Over **7000+ unique gene descriptions**
- A small number of descriptions appear frequently (e.g., `small nucleolar RNA U13`, `5.8S ribosomal RNA`)
- ⚠️ **Insight**: High functional diversity or incomplete annotations in the dataset

### 🔹 GeneType Column

- **PSEUDO** genes dominate the dataset (~3800 entries)
- Other major types: `BIOLOGICAL_REGION`, `ncRNA`, `snoRNA`
- Protein-coding genes represent a **small fraction**

### 🔹 Relationship: Description × GeneType

- Most `PSEUDO` genes have **unique descriptions**
- However, some share repeated descriptions (e.g., "putative protein")
- 🔍 **Interpretation**: Suggests labeling conventions like "uncharacterized pseudogene"

### 🔹 GeneGroupMethod

- All 8326 genes grouped using the **same method**: `NCBI Ortholog`
- 🧠 **Interpretation**: Genes were classified using **evolutionary similarity**

### 🔹 NucleotideSequence Patterns

- Some DNA sequences are **repeated exactly** (e.g., one appears 44×)
- Shared sequences may have:
  - Same `Description`
  - Same `GeneType`
  - But **different `Symbol`s**
- 💡 **Conclusion**: Likely due to duplicated genes, pseudogenes, or multi-copy RNA genes

---

## ✅ Conclusion & Recommendations

- The dataset shows **high biological and functional diversity**
- **Pseudogenes** are dominant and highly unique
- Some descriptions are **reused across multiple genes**
- Sequences are **repeated with different identifiers**, indicating potential **gene duplication or genomic repetition**
- Further modeling (e.g., ML prediction of sequences) could benefit from this structured analysis

---

## 🧑‍💻 Author

**Name**: Mohamed Ournani  
**Role**: Data Analyst  
**Contact**: [LinkedIn](https://www.linkedin.com/in/mohamed-ournani-9871722a1) • [GitHub](https://github.com/mohamed200025) • [Fiverr](https://www.fiverr.com/users/mohamed_ournani)

---

📌 *This analysis lays the foundation for future Machine Learning models for sequence classification or prediction.*