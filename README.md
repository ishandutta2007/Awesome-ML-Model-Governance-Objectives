# Awesome-ML-Model-Governance-Objectives

# Top ML Model Governance & Objectives Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on AI/ML Governance, Model Objective Gatekeeping, Fairness & Bias Audits, Drift Monitoring & Regulatory Compliance*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **ML Model Governance & Objectives**. These systems define, evaluate, and enforce quantitative business and safety objectives before and after model deployment—tracking model lineage, automated CI/CD promotion gates, fairness and bias metrics, explainability (SHAP/LIME), data/concept drift, and audit-ready compliance documentation (EU AI Act, NIST AI RMF, SR 11-7).

**Examples** include Palantir Model Objectives, Weights & Biases, Comet ML, Neptune.ai, Domino Data Lab, Dataiku, DataRobot, Arize AI, Fiddler AI, and MLflow Managed (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for model objective tracking and promotion gates (MLflow, Kubeflow Model Registry, ZenML), ML observability and drift evaluation (Arize Phoenix, Evidently AI, Deepchecks, NannyML, Giskard), fairness/explainability toolkits (IBM AI Fairness 360, Fairlearn, SHAP), and AI governance documentation (Model Card Toolkit, Credo AI Lens) — ideal for MLOps engineers, AI risk officers, and platform teams building transparent, auditable AI governance pipelines.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Palantir Model Objectives (Foundry / AIP)](https://palantir.com)**  
  Enterprise model governance framework defining explicit business objectives, automated champion/challenger benchmarks, approval workflows, and ontology-linked audit lineage.

- **[Weights & Biases (W&B Registry & Weave)](https://wandb.ai)**  
  Collaborative MLOps and LLMOps governance platform featuring automated evaluation gates, model lineage graphs, RBAC stage promotions, and audit logs.

- **[Comet ML](https://comet.com)**  
  Enterprise ML governance and model production management platform tracking experiment lineage, champion/challenger comparisons, and compliance approvals.

- **[Neptune.ai](https://neptune.ai)**  
  Metadata store and model registry engineered for foundation model teams to govern checkpoints, benchmark thresholds, and release sign-offs.

- **[Domino Data Lab](https://domino.ai)**  
  Enterprise AI governance and MLOps platform enforcing policy-driven review gates, reproducibility checks, and regulatory model risk management (SR 11-7).

- **[Dataiku](https://dataiku.com)**  
  End-to-end AI governance and analytics platform offering centralized model registries, automated fairness/drift checks, and executive compliance sign-off workflows.

- **[DataRobot](https://datarobot.com)**  
  Enterprise AI lifecycle platform providing automated model compliance documentation, challenger model benchmarking, humility rules, and drift governance.

- **[Arize AI](https://arize.com)**  
  AI observability and LLM evaluation platform monitoring production drift, hallucinations, data quality, and objective KPI regressions across models.

- **[Fiddler AI](https://fiddler.ai)**  
  AI observability and security platform delivering explainable AI (XAI), fairness monitoring, guardrail enforcement, and model risk governance.

- **[MLflow Managed (Databricks Unity Catalog / Azure ML)](https://mlflow.org)**  
  Managed governance and model registry offering Unity Catalog RBAC, lineage tracking, alias-based promotion gates, and enterprise audit trails.

## Open-Source GitHub Projects

- **[MLflow (`mlflow/mlflow`)](https://github.com)**  
  Linux Foundation open-source MLOps platform providing model registries, `mlflow.evaluate()` objective threshold gates, Champion/Challenger aliases, and full artifact lineage.

- **[Arize Phoenix (`Arize-ai/phoenix`)](https://github.com)**  
  Open-source AI observability and evaluation platform built on OpenTelemetry for benchmarking LLM/ML objectives, tracing failures, and auditing datasets.

- **[Evidently AI (`evidentlyai/evidently`)](https://github.com)**  
  Apache-2.0 open-source ML and LLM evaluation framework providing 100+ built-in metrics and test suites for data drift, model performance, and CI/CD quality gates.

- **[Giskard (`Giskard-AI/giskard`)](https://github.com)**  
  Open-source testing and quality assurance framework automatically scanning ML models and LLMs for bias, hallucinations, robustness, and compliance vulnerabilities.

- **[Deepchecks (`deepchecks/deepchecks`)](https://github.com)**  
  Open-source validation suite executing automated checks for data integrity, distribution drift, and model objective thresholds across tabular, vision, and NLP pipelines.

- **[NannyML (`NannyML/nannyml`)](https://github.com)**  
  Open-source post-deployment ML monitoring library estimating real-world model performance and detecting silent concept drift even without ground-truth labels.

- **[ZenML (`zenml-io/zenml`)](https://github.com)**  
  Extensible open-source MLOps framework featuring a Model Control Plane unifying objective metadata, artifact lineage, and automated promotion pipelines.

- **[Kubeflow Model Registry (`kubeflow/model-registry`)](https://github.com)**  
  CNCF-backed cloud-native repository governing ML and LLM model metadata, custom properties, and deployment stage approvals across Kubernetes.

- **[IBM AI Fairness 360 (`Trusted-AI/AIF360`)](https://github.com)**  
  Linux Foundation AI & Data open-source toolkit offering 70+ fairness metrics and bias mitigation algorithms for auditing ML models against demographic disparity.

- **[Fairlearn (`fairlearn/fairlearn`)](https://github.com)**  
  Community-driven open-source Python toolkit enabling data scientists to assess and mitigate fairness-related harms and disparity across sensitive groups.

- **[SHAP (`shap/shap`)](https://github.com)**  
  Industry-standard game-theoretic open-source explainability library computing feature attributions to audit and justify individual and global model predictions.

- **[Alibi Detect & Alibi Explain (`SeldonIO/alibi-detect`)](https://github.com)**  
  Open-source Python libraries focused on outlier, adversarial, and drift detection alongside black-box and white-box model explanations.

- **[Model Card Toolkit (`tensorflow/model-card-toolkit`)](https://github.com)**  
  Open-source toolkit automating the generation of standardized Model Cards documenting intended use, evaluation objectives, ethical considerations, and limitations.

- **[Credo AI Lens (`credo-ai/credoai_lens`)](https://github.com)**  
  Open-source AI governance assessment framework evaluating ML models for fairness, performance, privacy, and security against regulatory compliance profiles.

- **[KITOps (`kitops-ml/kitops`) & Sigstore Cosign](https://github.com)**  
  CNCF sandbox open-source standard packaging models, evaluation reports, datasets, and code into cryptographically signed OCI `ModelKits` for auditable governance.

- **[WhyLogs (`whylabs/whylogs`)](https://github.com)**  
  Lightweight open-source data and ML logging library generating statistical profiles for zero-PII drift monitoring and data quality assertions.

- **[Guardrails AI (`guardrails-ai/guardrails`)](https://github.com)**  
  Open-source Python framework enforcing input/output validation policies, PII redaction, and structural/safety objectives on production LLM applications.

### Additional Strong Open-Source Options

- **[OpenLineage (`OpenLineage/OpenLineage`)](https://github.com)** for an open standard capturing end-to-end metadata lineage from raw data ingestion through feature engineering to model training.
- **[Great Expectations (`great-expectations/great_expectations`)](https://github.com)** for declarative data quality contracts ensuring upstream feature pipelines meet model input assumptions.
- **[Aequitas (`dssg/aequitas`)](https://github.com)** for an open-source bias and fairness audit toolkit tailored for machine learning risk assessments.
- **[Langfuse (`langfuse/langfuse`)](https://github.com)** for open-source LLM engineering, prompt versioning, evaluation scoring, and production trace auditing.
- **[Trulens (`truera/trulens`)](https://github.com)** for programmatic feedback functions evaluating groundedness, relevance, and safety objectives in RAG and agentic apps.

**Frameworks for building custom systems**: Combine **MLflow** or **ZenML** (for objective tracking & Champion/Challenger gates) with **Evidently AI / Giskard** (for CI/CD drift & bias validation), **Fairlearn / SHAP** (for compliance audits), and **Model Card Toolkit + Sigstore Cosign** for a complete, audit-ready open-source AI governance stack.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
