![Awesome ML Model Governance & Objectives](assets/banner.svg)

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <img src="https://img.shields.io/badge/Focus-ML%20Governance%20%26%20Objectives-0ea5e9?style=flat-square" alt="Focus"/>
  <img src="https://img.shields.io/badge/PRs-Welcome-brightgreen?style=flat-square" alt="PRs Welcome"/>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🛡️ Awesome ML Model Governance & Objectives

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on AI/ML Governance, Model Objective Gatekeeping, Fairness & Bias Audits, Drift Monitoring & Regulatory Compliance*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **ML Model Governance & Objectives**. These systems define, evaluate, and enforce quantitative business and safety objectives before and after model deployment—tracking model lineage, automated CI/CD promotion gates, fairness and bias metrics, explainability (SHAP/LIME), data/concept drift, and audit-ready compliance documentation (EU AI Act, NIST AI RMF, SR 11-7).

**Open-source emphasis**: This section is heavily expanded with every major active project for model objective tracking and promotion gates (MLflow, DVC, Kubeflow Model Registry, ZenML), ML observability and drift evaluation (Arize Phoenix, Evidently AI, Deepchecks, NannyML, Giskard), fairness/explainability toolkits (IBM AI Fairness 360, Fairlearn, SHAP), and AI governance documentation & security (Model Card Toolkit, Credo AI Lens, ModelScan) — ideal for MLOps engineers, AI risk officers, and platform teams building transparent, auditable AI governance pipelines.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🔓 Open-Source GitHub Projects](#-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚠️ Disclaimer](#️-disclaimer)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)

---

## 📊 Sector Overview & Market Dynamics

The global **AI/ML Governance & MLOps** market is estimated at **$1.5B–$2.5B+ in 2025–2026**, growing rapidly at >30% CAGR due to enterprise GenAI adoption and regulatory mandates like the **EU AI Act** and **NIST AI RMF**.  
The sector is **moderately fragmented**: hyperscalers (Databricks, Microsoft, AWS) and large data platforms (Palantir, Dataiku) anchor enterprise-wide governance, while specialized startups (Weights & Biases, Arize AI, Fiddler AI) compete fiercely in LLM evaluation, observability, and guardrails rather than a single winner-take-all monopoly.

---

## ☁️ SaaS / Hosted Platforms

*(Sorted by Company Size / Valuation descending)*

| Product | Description | Pricing (Starting Tier) | Free Tier Limits | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Palantir Model Objectives (Foundry / AIP)](https://palantir.com)** | Enterprise model governance framework defining explicit business objectives, automated champion/challenger benchmarks, approval workflows, and ontology-linked audit lineage. | ~$250,000/yr starting enterprise contract | Free developer tier (`build.palantir.com`) for AIP tooling & ontology exploration; enterprise AIP Bootcamps for multi-day live pilots | **~$430B–$470B** Market Cap (Public: PLTR) |
| **[MLflow Managed (Databricks Unity Catalog / Azure ML)](https://mlflow.org)** | Managed governance and model registry offering Unity Catalog RBAC, lineage tracking, alias-based promotion gates, and enterprise audit trails. | $0.07/DBU (Databricks) or Azure ML compute-based (~$0.05+/hr) | Databricks Community Edition (15 GB cluster, 1 node) / Azure $200 credit for 30 days | **~$62B+** Valuation (Databricks) / **$3T+** (Microsoft) |
| **[DataRobot](https://datarobot.com)** | Enterprise AI lifecycle platform providing automated model compliance documentation, challenger model benchmarking, humility rules, and drift governance. | ~$212,000 median ACV (enterprise quote) | 14-day guided sandbox / proof-of-concept trial with limited compute nodes | **~$6.3B** Peak Valuation ($100M+ ARR) |
| **[Dataiku](https://dataiku.com)** | End-to-end AI governance and analytics platform offering centralized model registries, automated fairness/drift checks, and executive compliance sign-off workflows. | ~$25,000–$50,000/yr starting enterprise subscription | Free Edition (self-hosted, up to 3 users locally) + 14-day cloud-hosted free trial | **~$3.7B** Valuation (~$300M est. ARR) |
| **[Weights & Biases (W&B Registry & Weave)](https://wandb.ai)** | Collaborative MLOps and LLMOps governance platform featuring automated evaluation gates, model lineage graphs, RBAC stage promotions, and audit logs. | **$60/month** (Pro Plan, up to 10 seats) | Free Plan ($0/mo): up to 5 seats, 5 GB storage/mo, 1 GB Weave ingestion/mo (personal/academic) | **~$1B+** Valuation (Unicorn) |
| **[Domino Data Lab](https://domino.ai)** | Enterprise AI governance and MLOps platform enforcing policy-driven review gates, reproducibility checks, and regulatory model risk management (SR 11-7). | ~$50,000+/yr (platform fee + practitioner license packs) | 14-day enterprise evaluation pilot via sales (no permanent free tier) | **~$450M–$580M** Est. Valuation ($228M+ raised) |
| **[Fiddler AI](https://fiddler.ai)** | AI observability and security platform delivering explainable AI (XAI), fairness monitoring, guardrail enforcement, and model risk governance. | **~$0.002/trace** (Developer usage-based tier) | Free Guardrails plan ($0/mo) for basic prompt moderation & trust evaluation | **Acquired by CrowdStrike** (~$100M raised prior) |
| **[Arize AI](https://arize.com)** | AI observability and LLM evaluation platform monitoring production drift, hallucinations, data quality, and objective KPI regressions across models. | **$50/month** (AX Pro Plan) | AX Free tier ($0/mo): up to 25,000 trace spans/mo and 1 GB ingestion/mo | **~$131M** Total Funding (Series C) |
| **[Comet ML](https://comet.com)** | Enterprise ML governance and model production management platform tracking experiment lineage, champion/challenger comparisons, and compliance approvals. | **$19/month** (Pro Cloud / MLOps Pro) | Free Cloud ($0/mo): up to 10 team members, 25k spans/mo, 60-day retention | **~$70M+** Total Funding (Series B) |
| **[Neptune.ai](https://neptune.ai)** | Metadata store and model registry engineered for foundation model teams to govern checkpoints, benchmark thresholds, and release sign-offs. | **$49/month** (Team Plan, usage-based scaling) | Free Plan ($0/mo): 1 user, 200 GB metadata storage, 100k API calls/mo | **~$18M+** Total Funding (Series A/B) |

---

## 🔓 Open-Source GitHub Projects

*(Sorted by GitHub Stars descending)*

- **[Langfuse (`langfuse/langfuse`)](https://github.com/langfuse/langfuse)** [![GitHub stars](https://img.shields.io/github/stars/langfuse/langfuse?style=social&color=white)](https://github.com/langfuse/langfuse/stargazers)  
  Open-source LLM engineering, prompt versioning, evaluation scoring, and production trace auditing.

- **[MLflow (`mlflow/mlflow`)](https://github.com/mlflow/mlflow)** [![GitHub stars](https://img.shields.io/github/stars/mlflow/mlflow?style=social&color=white)](https://github.com/mlflow/mlflow/stargazers)  
  Linux Foundation open-source MLOps platform providing model registries, `mlflow.evaluate()` objective threshold gates, Champion/Challenger aliases, and full artifact lineage.

- **[SHAP (`shap/shap`)](https://github.com/shap/shap)** [![GitHub stars](https://img.shields.io/github/stars/shap/shap?style=social&color=white)](https://github.com/shap/shap/stargazers)  
  Industry-standard game-theoretic open-source explainability library computing feature attributions to audit and justify individual and global model predictions.

- **[DVC (`iterative/dvc`)](https://github.com/iterative/dvc)** [![GitHub stars](https://img.shields.io/github/stars/iterative/dvc?style=social&color=white)](https://github.com/iterative/dvc/stargazers)  
  Open-source version control system for machine learning models, datasets, and reproducible experiment pipelines.

- **[Arize Phoenix (`Arize-ai/phoenix`)](https://github.com/Arize-ai/phoenix)** [![GitHub stars](https://img.shields.io/github/stars/Arize-ai/phoenix?style=social&color=white)](https://github.com/Arize-ai/phoenix/stargazers)  
  Open-source AI observability and evaluation platform built on OpenTelemetry for benchmarking LLM/ML objectives, tracing failures, and auditing datasets.

- **[Great Expectations (`great-expectations/great_expectations`)](https://github.com/great-expectations/great_expectations)** [![GitHub stars](https://img.shields.io/github/stars/great-expectations/great_expectations?style=social&color=white)](https://github.com/great-expectations/great_expectations/stargazers)  
  Declarative data quality contracts ensuring upstream feature pipelines meet model input assumptions.

- **[Evidently AI (`evidentlyai/evidently`)](https://github.com/evidentlyai/evidently)** [![GitHub stars](https://img.shields.io/github/stars/evidentlyai/evidently?style=social&color=white)](https://github.com/evidentlyai/evidently/stargazers)  
  Apache-2.0 open-source ML and LLM evaluation framework providing 100+ built-in metrics and test suites for data drift, model performance, and CI/CD quality gates.

- **[Guardrails AI (`guardrails-ai/guardrails`)](https://github.com/guardrails-ai/guardrails)** [![GitHub stars](https://img.shields.io/github/stars/guardrails-ai/guardrails?style=social&color=white)](https://github.com/guardrails-ai/guardrails/stargazers)  
  Open-source Python framework enforcing input/output validation policies, PII redaction, and structural/safety objectives on production LLM applications.

- **[Giskard (`Giskard-AI/giskard`)](https://github.com/Giskard-AI/giskard)** [![GitHub stars](https://img.shields.io/github/stars/Giskard-AI/giskard?style=social&color=white)](https://github.com/Giskard-AI/giskard/stargazers)  
  Open-source testing and quality assurance framework automatically scanning ML models and LLMs for bias, hallucinations, robustness, and compliance vulnerabilities.

- **[ZenML (`zenml-io/zenml`)](https://github.com/zenml-io/zenml)** [![GitHub stars](https://img.shields.io/github/stars/zenml-io/zenml?style=social&color=white)](https://github.com/zenml-io/zenml/stargazers)  
  Extensible open-source MLOps framework featuring a Model Control Plane unifying objective metadata, artifact lineage, and automated promotion pipelines.

- **[Deepchecks (`deepchecks/deepchecks`)](https://github.com/deepchecks/deepchecks)** [![GitHub stars](https://img.shields.io/github/stars/deepchecks/deepchecks?style=social&color=white)](https://github.com/deepchecks/deepchecks/stargazers)  
  Open-source validation suite executing automated checks for data integrity, distribution drift, and model objective thresholds across tabular, vision, and NLP pipelines.

- **[TruLens (`truera/trulens`)](https://github.com/truera/trulens)** [![GitHub stars](https://img.shields.io/github/stars/truera/trulens?style=social&color=white)](https://github.com/truera/trulens/stargazers)  
  Programmatic feedback functions evaluating groundedness, relevance, and safety objectives in RAG and agentic apps.

- **[IBM AI Fairness 360 (`Trusted-AI/AIF360`)](https://github.com/Trusted-AI/AIF360)** [![GitHub stars](https://img.shields.io/github/stars/Trusted-AI/AIF360?style=social&color=white)](https://github.com/Trusted-AI/AIF360/stargazers)  
  Linux Foundation AI & Data open-source toolkit offering 70+ fairness metrics and bias mitigation algorithms for auditing ML models against demographic disparity.

- **[WhyLogs (`whylabs/whylogs`)](https://github.com/whylabs/whylogs)** [![GitHub stars](https://img.shields.io/github/stars/whylabs/whylogs?style=social&color=white)](https://github.com/whylabs/whylogs/stargazers)  
  Lightweight open-source data and ML logging library generating statistical profiles for zero-PII drift monitoring and data quality assertions.

- **[OpenLineage (`OpenLineage/OpenLineage`)](https://github.com/OpenLineage/OpenLineage)** [![GitHub stars](https://img.shields.io/github/stars/OpenLineage/OpenLineage?style=social&color=white)](https://github.com/OpenLineage/OpenLineage/stargazers)  
  Open standard capturing end-to-end metadata lineage from raw data ingestion through feature engineering to model training.

- **[Alibi Detect & Alibi Explain (`SeldonIO/alibi-detect`)](https://github.com/SeldonIO/alibi-detect)** [![GitHub stars](https://img.shields.io/github/stars/SeldonIO/alibi-detect?style=social&color=white)](https://github.com/SeldonIO/alibi-detect/stargazers)  
  Open-source Python libraries focused on outlier, adversarial, and drift detection alongside black-box and white-box model explanations.

- **[Fairlearn (`fairlearn/fairlearn`)](https://github.com/fairlearn/fairlearn)** [![GitHub stars](https://img.shields.io/github/stars/fairlearn/fairlearn?style=social&color=white)](https://github.com/fairlearn/fairlearn/stargazers)  
  Community-driven open-source Python toolkit enabling data scientists to assess and mitigate fairness-related harms and disparity across sensitive groups.

- **[NannyML (`NannyML/nannyml`)](https://github.com/NannyML/nannyml)** [![GitHub stars](https://img.shields.io/github/stars/NannyML/nannyml?style=social&color=white)](https://github.com/NannyML/nannyml/stargazers)  
  Open-source post-deployment ML monitoring library estimating real-world model performance and detecting silent concept drift even without ground-truth labels.

- **[KITOps (`kitops-ml/kitops`)](https://github.com/kitops-ml/kitops)** [![GitHub stars](https://img.shields.io/github/stars/kitops-ml/kitops?style=social&color=white)](https://github.com/kitops-ml/kitops/stargazers)  
  CNCF sandbox open-source standard packaging models, evaluation reports, datasets, and code into cryptographically signed OCI `ModelKits` for auditable governance.

- **[ModelScan (`protectai/modelscan`)](https://github.com/protectai/modelscan)** [![GitHub stars](https://img.shields.io/github/stars/protectai/modelscan?style=social&color=white)](https://github.com/protectai/modelscan/stargazers)  
  Open-source security scanner for serialized ML models (Pickle, SavedModel, H5) detecting unsafe code execution and supply-chain vulnerabilities before deployment.

- **[Aequitas (`dssg/aequitas`)](https://github.com/dssg/aequitas)** [![GitHub stars](https://img.shields.io/github/stars/dssg/aequitas?style=social&color=white)](https://github.com/dssg/aequitas/stargazers)  
  Open-source bias and fairness audit toolkit tailored for machine learning risk assessments.

- **[Model Card Toolkit (`tensorflow/model-card-toolkit`)](https://github.com/tensorflow/model-card-toolkit)** [![GitHub stars](https://img.shields.io/github/stars/tensorflow/model-card-toolkit?style=social&color=white)](https://github.com/tensorflow/model-card-toolkit/stargazers)  
  Open-source toolkit automating the generation of standardized Model Cards documenting intended use, evaluation objectives, ethical considerations, and limitations.

- **[Kubeflow Model Registry (`kubeflow/model-registry`)](https://github.com/kubeflow/model-registry)** [![GitHub stars](https://img.shields.io/github/stars/kubeflow/model-registry?style=social&color=white)](https://github.com/kubeflow/model-registry/stargazers)  
  CNCF-backed cloud-native repository governing ML and LLM model metadata, custom properties, and deployment stage approvals across Kubernetes.

- **[Credo AI Lens (`credo-ai/credoai_lens`)](https://github.com/credo-ai/credoai_lens)** [![GitHub stars](https://img.shields.io/github/stars/credo-ai/credoai_lens?style=social&color=white)](https://github.com/credo-ai/credoai_lens/stargazers)  
  Open-source AI governance assessment framework evaluating ML models for fairness, performance, privacy, and security against regulatory compliance profiles.

> **💡 Frameworks for building custom systems**: Combine **MLflow** or **ZenML** (for objective tracking & Champion/Challenger gates) with **Evidently AI / Giskard** (for CI/CD drift & bias validation), **Fairlearn / SHAP** (for compliance audits), and **Model Card Toolkit + ModelScan** for a complete, audit-ready open-source AI governance stack.

---

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

⭐ Star the repo if you find it useful!

---

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-ML-Model-Governance-Objectives&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-ML-Model-Governance-Objectives&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome ML Model Governance & Objectives**! 🙏  
If you find this curated list helpful, please consider:
- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing new tools or updates
- 📢 **Sharing** it with your MLOps and AI Governance community

<a href="https://github.com/sponsors/ishandutta2007"><img src="https://img.shields.io/badge/Buy%20Me%20a%20Coffee-Sponsor%20on%20GitHub-ff69b4?style=for-the-badge&logo=githubsponsors&logoColor=white" alt="Sponsor on GitHub"/></a>
