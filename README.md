# PiCRoG — Research Code

Implementation associated with **PiCRoG: Principled In-Pipeline Context Refinement and Latency-Aware Rationale Distillation for Robust Retrieval-Augmented Generation**.

## Code included

- `notebooks/PiCRoG_Objective_2.ipynb`: the complete uploaded Objective 2 notebook. Its **48 code/Markdown cells are preserved in their original order**, covering data synthesis, multi-task Quality Assessor training, evidence assessment, conditional activation, rationale distillation, hybrid anchoring, and RGB/KILT, ablation, latency, and cross-backbone evaluations.
- `notebooks/Corpus_Preparation_and_EDA.ipynb`: the complete uploaded **Data loading and EDA** notebook. Its **108 code/Markdown cells are preserved**. It covers upstream knowledge-corpus preprocessing, BM25/FAISS indexing, and LARO-related data preparation. This is **supporting upstream code**, not a claim that the PiCRoG manuscript evaluated an integrated LARO–PiCRoG pipeline.
- `configs/picrog_rationale_distiller_spec.json`: original exported distiller specification.
- `results/`: the small final aggregate tables used for the research report, with numeric values unchanged.

Notebook saved outputs and execution/runtime metadata were cleared before publication; **all source-code and Markdown cells were retained**.

## How to use

These notebooks were developed for a Google Colab environment, including Google Drive mounts and files under project-specific `Objective 2` paths. Open each notebook, review the numbered steps, configure paths for your own datasets, and install dependencies suitable for your CUDA/GPU environment. This source archive has **not been rerun** and is **not a one-command reproducible package**. The upstream EDA notebook has additional optional dependencies listed in `requirements-eda.txt`.

The PiCRoG Quality Assessor uses `cross-encoder/ms-marco-MiniLM-L-6-v2` with a learned five-output head, the distiller uses `Qwen/Qwen2.5-1.5B-Instruct`, and the frozen generator backbones include Qwen2.5-7B-Instruct and Llama-3-8B-Instruct in the published evaluation. Model availability, GPU resources, runtime versions, and inputs may differ.

## Files intentionally not redistributed

- GitHub recovery codes, credentials, private keys, and passwords.
- Full RGB and KILT-Wikipedia inputs and synthetic evidence text, pending third-party redistribution permission checks. Retrieve and cite the original datasets under their licenses.
- Trained checkpoint weights (the original Quality Assessor checkpoint is approximately 91 MB uncompressed) and bulk experiment traces.
- Raw per-query examples that may contain third-party question or passage text.

The public repository contains the **complete two uploaded code notebooks**, but it is **not an archive of every experiment artifact or all third-party data**.

## Interpreting statistical summaries

The master 70-query tests reported Exact Match +5.71 percentage points (p=0.1655; not significant) and Token F1 +8.03 percentage points (directional one-sided p=0.0326). The F1 two-sided 95% percentile confidence interval includes zero. Generator TTFT improved substantially (p<0.0001). In the original exported statistical CSV, some historical labels say `Marginal` for p>0.05; the accompanying paper interprets these appropriately as not significant.

## Citation and licensing

When an appropriately anonymized or final paper record is available, add its citation metadata and the Zenodo DOI to this README. Choose a software license only after confirming all code contributors agree to that license. A public repository without a license is viewable but does not automatically grant reuse rights.
