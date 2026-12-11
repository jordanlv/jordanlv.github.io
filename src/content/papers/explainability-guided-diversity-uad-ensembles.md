---
title: "Explainability-Guided Diversity for Unsupervised Anomaly Detection Ensembles"
authors:
  - "J. Levy"
  - "P. Saves"
  - "M. Garouani"
  - "N. Verstaevel"
  - "B. Gaudou"
  - "V. Talon"
venue: "Array"
venueFull: "Array (Elsevier), Article 101592"
year: 2026
date: 2026-12-11
type: Journal
lang: en
summary:
  en: "An analytical study of local (SHAP, LIME) and global (ALE, PD) explainability metrics for measuring detector complementarity in unsupervised anomaly detection ensembles across 80 benchmarks."
  fr: "Une étude analytique des méthodes d’explicabilité locales (SHAP, LIME) et globales (ALE, PD) pour mesurer la complémentarité des détecteurs au sein d’ensembles de détection d’anomalies non supervisée sur 80 jeux de données."
url: "https://doi.org/10.1016/j.array.2026.101592"
doi: "10.1016/j.array.2026.101592"
pages: "101592"
github: "https://github.com/jordanlv/XAI-Diversity-for-UAD"
image: "/papers/explainability-guided-diversity-uad-ensembles.webp"
keywords:
  - "Ensemble learning"
  - "Diversity"
  - "Explainable Artificial Intelligence"
  - "Unsupervised Anomaly Detection"
---

## Abstract

Diversity in ensembles of Unsupervised Anomaly Detection (UAD) remains challenging due to the absence of ground-truth labels. While combining complementary detectors improves ensemble performance, maximizing diversity blindly fails when weak detectors are present. In this work, we conduct an analytical study of explanation-based ensemble diversity in UAD, shifting diversity evaluation from 1-dimensional anomaly scores to internal feature attributions and marginal effects. Across a benchmark of 80 selected datasets (23 real-world and 57 synthetic variants spanning 4 anomaly types, between 3 and 166 dimensions) and 14 diverse UAD models, we evaluate 8 diversity metrics derived from local (KernelSHAP, LIME) and global (ALE, PD) explainers against conventional output-based baselines. Comparing purely unsupervised raw correlations with performance-controlled partial correlations yields three core findings. First, when individual performance is unknown, accurate detectors converge while failing detectors diverge arbitrarily, creating a *minority-error trap* that causes output baselines to fail on nearly 75% of datasets, whereas explainability metrics remain far more resilient. Second, once individual performance is controlled via partial correlation, all metrics achieve significant positive complementarity; whereas output baselines remain unstable across datasets, global ALE and local SHAP provide far greater regularity (exceeding 80% positive datasets for ALE with nearly half the standard deviation), with *D*<sub>Pearson</sub><sup>ALE</sup> ranking in the top statistical clique. Third, ALE outperforms PD and SHAP outperforms LIME, while rank-based NDCG metrics better resist high-dimensional dilution (*d* > 10). Together, these findings identify global ALE and rank-based SHAP as reliable complementarity signals for future ensemble selectors pairing XAI diversity with unsupervised performance estimation.
