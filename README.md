# FGDD-RareXplain: Explainable Rare Genetic Disease Reasoning from Facial Phenotypes, Genes, and Patient Similarity

**FGDD-RareXplain** is an explainable machine learning and neuro-symbolic reasoning workflow built on the **Facial Phenotype–Gene–Disease Dataset (FGDD)**. The project explores how structured facial phenotype information, disease-causing genes, variant-level evidence, and patient-group metadata can be transformed into a transparent computational framework for rare genetic disease analysis.

This repository contains the full experimental notebook, the extracted FGDD CSV file used in the study, and the complete generated output package including result tables, trained-model outputs, and publication-quality figures.

---

## Repository Contents

```text
FGDD_RareXplain/
│
├── FGDD.csv
├── FGDD_RareXplain.ipynb
├── FGDD_RareXplain_outputs_with_nature_figures.zip
└── README.md
```

### Main files

| File                                              | Description                                                                                           |
| ------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| `FGDD.csv`                                        | Extracted dataset file placed in this repository from the original FGDD dataset source.               |
| `FGDD_RareXplain.ipynb`                           | Full Google Colab notebook containing the complete workflow and all code.                             |
| `FGDD_RareXplain_outputs_with_nature_figures.zip` | Output archive containing result folders, models, tables, CSV indexes, and publication-style figures. |

The notebook was executed on **Google Colab using a T4 GPU runtime**.

---

## Output Archive Structure

The file `FGDD_RareXplain_outputs_with_nature_figures.zip` contains the complete generated outputs from the workflow. After extraction, it includes folders such as:

```text
figures/
models/
nature_style_figures/
tables/
final_output_index.csv
result_file_index.csv
```

### Output folders

| Folder/File              | Description                                                                                                                                                                                            |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `figures/`               | General figures generated during the analysis.                                                                                                                                                         |
| `models/`                | Saved model-related outputs from the experimental workflow.                                                                                                                                            |
| `nature_style_figures/`  | High-quality, publication-oriented figures prepared for journal-level presentation. These plots were designed with a clean, visually polished style suitable for high-standard scientific manuscripts. |
| `tables/`                | CSV tables generated from dataset audits, model evaluations, label completion, retrieval, graph construction, counterfactual analysis, and feature-importance analysis.                                |
| `final_output_index.csv` | Index of final generated outputs.                                                                                                                                                                      |
| `result_file_index.csv`  | Index of result files generated during the workflow.                                                                                                                                                   |

---

## Dataset Source

This work uses the **Facial Phenotype–Gene–Disease Dataset (FGDD)**.

Dataset source:

**Figshare dataset:**
https://doi.org/10.6084/m9.figshare.28516604

**Version:** 3
**Posted:** 2025-03-04
**Authors:** Jie Song, Mengqiao He, Shumin Ren, Bairong Shen

The dataset is described by its authors as an explainable dataset collected from **509 research articles**. It contains **1,147 data records**, **197 disease-causing genes**, **437 facial phenotypes**, and **211 disease entities**, with **689 records containing disease labels**. Each data record represents a patient group and includes demographic information, variation information, and phenotype information.

Original download link:

https://figshare.com/ndownloader/articles/28516604/versions/3

---

## Dataset Paper Citation

Please cite the original Scientific Data paper when using the dataset:

```bibtex
@article{song2025fgdd,
  title   = {An explainable dataset linking facial phenotypes and genes to rare genetic diseases},
  author  = {Song, Jie and He, Mengqiao and Ren, Shumin and Shen, Bairong},
  journal = {Scientific Data},
  volume  = {12},
  pages   = {634},
  year    = {2025},
  doi     = {10.1038/s41597-025-04922-z}
}
```

Paper:

**Song, J., He, M., Ren, S. et al.**
*An explainable dataset linking facial phenotypes and genes to rare genetic diseases.*
Scientific Data 12, 634 (2025).
https://doi.org/10.1038/s41597-025-04922-z

---

## Project Motivation

Rare genetic disease diagnosis is difficult because available datasets are usually small, sparse, heterogeneous, and long-tailed. Many disorders have only a few documented patient-group records, and a substantial number of records may have incomplete disease labels or incomplete gene annotations.

Facial phenotypes are clinically important in many rare genetic disorders because craniofacial morphology often reflects underlying developmental and molecular mechanisms. However, facial phenotype data alone may not be sufficient for reliable diagnosis. Similarly, gene and variant information may provide strong molecular evidence, but these fields can also be incomplete or unavailable.

The motivation behind **FGDD-RareXplain** is therefore to build a workflow that does not treat rare-disease prediction as a simple black-box multiclass classification problem. Instead, the project frames FGDD as a structured reasoning problem involving:

* patient-group metadata,
* facial HPO phenotype indicators,
* gene and variant information,
* disease labels,
* unlabelled disease records,
* patient similarity,
* graph relationships,
* counterfactual evidence removal,
* and symbolic rule extraction.

---

## Core Idea

The central idea of FGDD-RareXplain is to transform the original tabular FGDD dataset into a multi-layer explainable reasoning framework.

The workflow combines:

1. **Dataset audit and preprocessing**
   The dataset is inspected for missingness, disease-label availability, gene/variant completeness, and facial phenotype burden.

2. **Supervised disease classification**
   Classical machine learning models are trained on labelled records using demographic, gene, variant, and HPO phenotype features.

3. **Patient embedding construction**
   Each patient-group record is converted into a structured biomedical token representation and embedded using TF-IDF followed by Truncated SVD.

4. **Semi-supervised disease-label completion**
   Label Spreading is used to infer candidate disease labels for disease-unlabelled records.

5. **Masked-label validation**
   Known disease labels are artificially hidden to evaluate how robustly the semi-supervised method can recover them.

6. **Patient-like-me retrieval**
   Cosine similarity over patient embeddings is used to retrieve similar patient-group records.

7. **Heterogeneous phenotype–gene–disease graph construction**
   Patient, phenotype, gene, variant, and disease entities are connected in a graph to support traceable biomedical reasoning.

8. **Counterfactual evidence-removal analysis**
   Phenotype evidence, gene/variant evidence, and combined evidence groups are removed to measure their effect on model confidence and disease ranking.

9. **Phenotype-only modelling and feature importance**
   HPO facial phenotype features are evaluated independently to estimate their diagnostic contribution.

10. **ASP-style symbolic rule extraction**
    High-confidence predictions are converted into interpretable symbolic diagnostic rules.

---

## Semantic Interpretation of the Workflow

The project is built around the following semantic assumption:

> A rare genetic disease prediction should not only return a disease label; it should also expose the evidence path that supports the prediction.

In this workflow, evidence may come from several sources:

* A disease-causing gene,
* a variant description,
* a facial phenotype profile,
* similarity to previously reported patient groups,
* graph-based relationships,
* or symbolic combinations of gene and phenotype predicates.

Therefore, FGDD-RareXplain aims to make rare-disease prediction more inspectable by asking:

* Which patient records are similar to this case?
* Which gene or variant evidence supports the disease label?
* Which HPO facial phenotypes contribute to the prediction?
* Does removing phenotype evidence change the prediction?
* Does removing gene/variant evidence change the prediction?
* Can the prediction be expressed as a symbolic diagnostic rule?
* Are unlabelled records close to known labelled disease neighbourhoods?

---

## Novelty of the Work

FGDD-RareXplain contributes a broader explainable reasoning workflow around FGDD rather than only applying standard disease classification.

The novelty lies in the integration of several complementary components:

### 1. From tabular dataset to reasoning framework

The work transforms FGDD from a static tabular dataset into a multi-stage phenotype–gene–disease reasoning workflow.

### 2. Semi-supervised use of unlabelled records

Instead of discarding unlabelled records, the workflow uses patient embeddings and label spreading to generate candidate disease-label completions.

### 3. Patient-like-me retrieval

The project introduces patient similarity retrieval to support case-based reasoning and inspection of neighbouring records.

### 4. Heterogeneous graph construction

The workflow builds a phenotype–gene–variant–disease graph, enabling explicit biomedical traceability.

### 5. Counterfactual evidence-removal analysis

The study examines whether predictions are mainly phenotype-driven, gene-driven, variant-driven, or supported by combined evidence.

### 6. Phenotype-only interpretability

Facial HPO phenotype features are evaluated separately to estimate their independent diagnostic value.

### 7. Symbolic diagnostic rules

High-confidence predictions are translated into ASP-style symbolic rules, making the model output more transparent and auditable.

---

## How to Use This Repository

### 1. Clone the repository

```bash
git clone https://github.com/ParthaPRay/FGDD_RareXplain.git
cd FGDD_RareXplain
```

### 2. Open the notebook

Open the notebook in Google Colab:

```text
FGDD_RareXplain.ipynb
```

The notebook was developed and executed in **Google Colab with a T4 GPU runtime**.

### 3. Ensure the dataset is available

The repository includes:

```text
FGDD.csv
```

This CSV file was extracted from the original FGDD dataset source and placed in the repository for reproducibility and ease of execution.

### 4. Run all cells

Run the notebook sequentially to reproduce the workflow.

The notebook generates outputs such as:

* dataset audit tables,
* missing-value reports,
* disease long-tail analysis,
* supervised baseline results,
* semi-supervised label-completion results,
* masked-label validation results,
* patient-like-me retrieval outputs,
* graph summaries,
* counterfactual explanation tables,
* phenotype-only model outputs,
* facial phenotype feature-importance plots,
* ASP-style symbolic diagnostic rules,
* and publication-quality figures.

---

## High-Quality Figures

The folder:

```text
nature_style_figures/
```

contains high-quality polished figures generated from the workflow. These figures were prepared for manuscript writing and journal-style presentation. They include visualizations for:

* dataset scale and label structure,
* facial phenotype burden,
* long-tailed disease distribution,
* supervised baseline performance,
* semi-supervised label completion,
* patient-like-me retrieval,
* graph composition,
* ablation analysis,
* counterfactual evidence-removal analysis,
* open-set versus closed-set evaluation,
* phenotype feature importance.

---

## Important Note on Interpretation

The outputs of this repository should be interpreted as computational research results, not as clinical diagnostic decisions.

In particular:

* Semi-supervised disease-label completions are candidate labels, not confirmed diagnoses.
* Counterfactual evidence-removal results indicate model sensitivity, not biological causality.
* Symbolic ASP-style rules are generated explanations, not manually validated medical rules.
* Patient-like-me retrieval supports similarity inspection, not definitive disease matching.
* The workflow is intended for research, explainable AI development, and rare-disease data analysis.

---

## Repository Citation

If you use this repository or build upon this workflow, please cite:

```bibtex
@misc{ray2025fgddrarexplain,
  author       = {Partha Pratim Ray},
  title        = {FGDD-RareXplain: Explainable Rare Genetic Disease Reasoning from Facial Phenotypes, Genes, and Patient Similarity},
  year         = {2025},
  howpublished = {\url{https://github.com/ParthaPRay/FGDD_RareXplain}}
}
```

---

## Author

**Partha Pratim Ray**
Sikkim University, India

GitHub: https://github.com/ParthaPRay
Repository: https://github.com/ParthaPRay/FGDD_RareXplain

---

## Disclaimer

This repository is for academic and research purposes only. It does not provide medical advice, clinical diagnosis, or treatment recommendation. Any disease-label completion, retrieval output, symbolic rule, or model prediction generated by this workflow must be interpreted by qualified domain experts before any biomedical or clinical use.
