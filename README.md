# Awesome MLOps Resources: The Best MLOps Tools, Courses and Guides for 2027

A curated, opinionated guide to **MLOps tools, courses, books and guides**: what each part of the machine learning operations stack does, which open-source tools are worth learning first, which free MLOps courses actually teach you to ship models, and a staged roadmap from "my model lives in a notebook" to "my model is versioned, deployed, monitored and retrained automatically". It covers classic MLOps (tabular and deep learning models) and the newer LLMOps layer (tracing, evals and LLM serving).

Last reviewed: December 2026.

> Tool landscape note: MLOps tools change owners and licenses often. In the last two years Weights & Biases joined CoreWeave, lakeFS took over DVC, ClickHouse acquired Langfuse, Modular acquired BentoML, OpenAI acquired Neptune.ai (whose hosted service shut down in March 2026) and Promptfoo, Hugging Face put TGI into maintenance mode, and TorchServe stopped being actively maintained. Status notes below were checked in December 2026; always check a project's repo before you commit to it.

## Table of contents

- [What MLOps is (in one minute)](#what-mlops-is-in-one-minute)
- [The MLOps stack at a glance](#the-mlops-stack-at-a-glance)
- [Best picks if you only learn five tools](#best-picks-if-you-only-learn-five-tools)
- [Learning roadmap (staged, with time estimates)](#learning-roadmap-staged-with-time-estimates)
- [Free courses](#free-courses)
- [Books](#books)
- [Essential papers and guides](#essential-papers-and-guides)
- [Tools by category](#tools-by-category)
  - [Experiment tracking](#experiment-tracking)
  - [Data and model versioning](#data-and-model-versioning)
  - [Pipelines and orchestration](#pipelines-and-orchestration)
  - [Feature stores](#feature-stores)
  - [Data validation and quality](#data-validation-and-quality)
  - [Hyperparameter tuning](#hyperparameter-tuning)
  - [Model serving](#model-serving)
  - [LLM serving and gateways](#llm-serving-and-gateways)
  - [Monitoring and observability](#monitoring-and-observability)
  - [LLM tracing and evaluation (LLMOps)](#llm-tracing-and-evaluation-llmops)
  - [Data labeling](#data-labeling)
  - [Compute, containers and infrastructure](#compute-containers-and-infrastructure)
  - [Managed end-to-end platforms](#managed-end-to-end-platforms)
- [Reference stacks for different team sizes](#reference-stacks-for-different-team-sizes)
- [MLOps maturity levels](#mlops-maturity-levels)
- [Projects to build](#projects-to-build)
- [Production checklist](#production-checklist)
- [Blogs, communities and newsletters](#blogs-communities-and-newsletters)
- [Other awesome lists](#other-awesome-lists)
- [FAQ](#faq)
- [Where to go next](#where-to-go-next)
- [Contributing](#contributing)
- [License](#license)

## What MLOps is (in one minute)

MLOps (machine learning operations) is the set of practices and tools that take a model from an experiment to a reliable product, and keep it reliable after launch. A model in production depends on three things that all change over time: **code**, **data** and **the model artifact**. Classic DevOps only versions and tests code. MLOps adds:

- **Reproducibility**: you can rebuild any model from a specific code commit, dataset version and config.
- **Automation**: training, evaluation and deployment run as pipelines, not as manual notebook steps.
- **Deployment**: the model is served behind an API, in a batch job, on a device or inside an app.
- **Monitoring**: you watch input data, predictions and business metrics, because models degrade silently when the world changes (data drift, concept drift).
- **Governance**: you know who trained what, on which data, and which version is live.

**LLMOps** is the same idea applied to applications built on large language models. You often do not train the model, so the emphasis moves to prompt and config versioning, tracing multi-step agent runs, automated and human evaluations, cost and latency tracking, and serving open-weight models efficiently.

## The MLOps stack at a glance

| Layer | Job | Popular open-source picks | Popular managed options |
|---|---|---|---|
| Experiment tracking | Log params, metrics, artifacts; compare runs | MLflow, Aim, ClearML | Weights & Biases (paid tiers), Comet (paid tiers) |
| Data and model versioning | Version datasets and large files alongside code | DVC, lakeFS, Delta Lake, Apache Iceberg | Cloud object storage with versioning |
| Orchestration | Run multi-step pipelines on a schedule or trigger | Airflow, Prefect, Dagster, Kubeflow Pipelines, Flyte, Metaflow, ZenML | Vertex AI Pipelines, SageMaker Pipelines |
| Feature store | Consistent features for training and serving | Feast, Hopsworks | Databricks, SageMaker Feature Store, Vertex AI Feature Store |
| Data validation | Catch bad data before it trains or serves a model | Great Expectations, Pandera, Soda Core | Vendor data observability tools |
| Serving | Expose a model as an API or batch job | KServe, BentoML, Triton, Ray Serve, MLServer | SageMaker endpoints, Vertex AI endpoints, Azure ML endpoints |
| LLM serving | Fast inference for open-weight LLMs | vLLM, SGLang, llama.cpp, Ollama | Hosted inference providers |
| Monitoring | Drift, performance, data quality, system health | Evidently, NannyML, Prometheus + Grafana | Arize, Fiddler and similar (paid) |
| LLM tracing and evals | Traces, prompt versions, eval suites | Langfuse, Arize Phoenix, MLflow 3, Opik, Promptfoo, DeepEval, Inspect | LangSmith, Braintrust (paid) |
| Labeling | Create and fix training labels | Label Studio, CVAT, Argilla, cleanlab | Labelbox, Scale (paid) |
| Infrastructure | Containers, clusters, GPUs | Docker, Kubernetes, Ray, SkyPilot, Terraform | Every major cloud |

## Best picks if you only learn five tools

If you are a data scientist or ML engineer starting MLOps, these five give the most value per hour:

1. **Git + Docker**. Not MLOps-specific, but everything else assumes you can version code and package an environment. Learn to write a small Dockerfile for a Python model service.
2. **MLflow** for experiment tracking and the model registry. It is open source, framework-agnostic, runs locally with one command, is built into Databricks and supported on SageMaker, and since MLflow 3 also covers LLM tracing and evaluation. Best default pick.
3. **DVC** (or lakeFS for larger data lakes) for dataset versioning, so "which data trained this model?" always has an answer.
4. **One orchestrator**: Prefect or Dagster if you want Python-first and quick to start; Airflow if your company already runs it (it is the most common in job postings); Kubeflow Pipelines if you live on Kubernetes.
5. **Evidently** for drift and data quality reports, plus **FastAPI** or **BentoML** to put a model behind an HTTP endpoint.

Then add **Kubernetes + KServe** (platform-heavy roles) or **vLLM + Langfuse/Phoenix** (LLM application roles) depending on your direction.

## Learning roadmap (staged, with time estimates)

Times assume 8 to 10 hours per week and that you can already train a model in scikit-learn or PyTorch.

### Stage 0: Foundations (2 to 4 weeks)

- Python packaging and virtual environments (`venv`, `uv` or Poetry), writing modules instead of notebooks.
- Git branching and pull requests. [Pro Git book](https://git-scm.com/book/en/v2) (free).
- Linux command line basics and SSH.
- Docker: images, containers, volumes, multi-stage builds. [Docker getting started guide](https://docs.docker.com/get-started/).
- Testing with `pytest`. [pytest docs](https://docs.pytest.org/).
- Milestone: a training script that runs from the command line with a config file, inside a Docker container.

### Stage 1: Reproducible experiments (2 to 3 weeks)

- Track every run with [MLflow Tracking](https://mlflow.org/docs/latest/ml/tracking/) (params, metrics, artifacts, the git commit).
- Version your data with [DVC](https://doc.dvc.org/start) and connect a remote (S3, GCS or a local folder).
- Pin dependencies and set random seeds; learn what still varies (GPU nondeterminism, data order).
- Milestone: anyone can clone your repo, run `dvc pull` and one command, and get the same metrics.

### Stage 2: Pipelines and CI (3 to 4 weeks)

- Turn the workflow into steps: ingest, validate, featurize, train, evaluate, register.
- Run it with an orchestrator. [Prefect quickstart](https://docs.prefect.io/) or [Dagster tutorial](https://dagster.io/docs) are the fastest starts.
- Add data validation with [Great Expectations](https://greatexpectations.io/) or [Pandera](https://pandera.readthedocs.io/).
- Use CI (for example [GitHub Actions](https://docs.github.com/en/actions)) to run unit tests, a small training smoke test and linting on every pull request.
- Milestone: a scheduled pipeline that only promotes a model to the registry if it beats the current one on a held-out set.

### Stage 3: Deployment (3 to 4 weeks)

- Serve a model with [FastAPI](https://fastapi.tiangolo.com/) in Docker, then try [BentoML](https://github.com/bentoml/BentoML) for batching and packaging.
- Learn the deployment patterns: batch scoring, online API, streaming, shadow deployment, canary and A/B tests.
- Deploy to a cloud service or a small Kubernetes cluster ([kind](https://kind.sigs.k8s.io/) or [minikube](https://minikube.sigs.k8s.io/) locally), then try [KServe](https://kserve.github.io/website/).
- Milestone: a public endpoint with health checks, request logging and a rollback plan.

### Stage 4: Monitoring and retraining (2 to 3 weeks)

- Log inputs and predictions, compute drift reports with [Evidently](https://github.com/evidentlyai/evidently) or performance estimation with [NannyML](https://github.com/NannyML/nannyml).
- Export system metrics (latency, errors, throughput) to [Prometheus](https://prometheus.io/) and chart them in [Grafana](https://grafana.com/).
- Define alerts and a retraining trigger (schedule, drift threshold, or new labels).
- Milestone: a dashboard that shows data drift and model quality over time, and a retraining job that is one click (or zero clicks) away.

### Stage 5: Scale and specialize (ongoing)

- **Platform track**: Kubernetes in depth, [Kubeflow](https://www.kubeflow.org/), [Ray](https://www.ray.io/), GPU scheduling, [Terraform](https://developer.hashicorp.com/terraform) for infrastructure as code.
- **LLMOps track**: serve open-weight models with [vLLM](https://docs.vllm.ai/) or [SGLang](https://github.com/sgl-project/sglang), trace apps with [Langfuse](https://langfuse.com/) or [Phoenix](https://github.com/Arize-ai/phoenix), build eval suites with [Promptfoo](https://github.com/promptfoo/promptfoo), [DeepEval](https://github.com/confident-ai/deepeval) or [Inspect](https://inspect.aisi.org.uk/).
- **Large-scale training track**: distributed training, checkpointing and cluster debugging. Stas Bekman's free [Machine Learning Engineering open book](https://github.com/stas00/ml-engineering) is the best single resource.

Total: roughly 4 to 6 months part time to be job-ready for an ML engineer or MLOps engineer role, longer for platform roles that expect deep Kubernetes knowledge.

## Free courses

| Course | Who it is for | Format | Why pick it |
|---|---|---|---|
| [Made With ML](https://madewithml.com/) by Goku Mohandas | ML engineers who want production habits | Free lessons + [GitHub repo](https://github.com/GokuMohandas/Made-With-ML) | Best single free course. Goes from a notebook to tested, versioned, served code with Ray, MLflow and CI. |
| [MLOps Zoomcamp](https://github.com/DataTalksClub/mlops-zoomcamp) by DataTalks.Club | Hands-on learners who like cohorts | Free videos, homework, optional live cohort | Covers MLflow, orchestration, deployment, monitoring with Evidently, and a capstone project with peer review. |
| [Full Stack Deep Learning 2022](https://fullstackdeeplearning.com/course/2022/) | Deep learning practitioners | Free lectures and labs | Strong on the whole lifecycle of a DL product: data, testing, deployment, monitoring, teams. Dated tooling in places, timeless reasoning. |
| [Stanford CS 329S: Machine Learning Systems Design](https://stanford-cs329s.github.io/) | People who prefer university-style notes | Free slides and notes | Chip Huyen's course that became the book *Designing Machine Learning Systems*. |
| [Google ML Crash Course: production ML systems](https://developers.google.com/machine-learning/crash-course) | Beginners | Free, interactive | Short modules on production ML, data dependencies and fairness. |
| [Evidently ML observability course](https://www.evidentlyai.com/ml-observability-course) | Anyone shipping models | Free videos | Focused deep dive on monitoring, drift and testing. |
| [Kubernetes basics tutorial](https://kubernetes.io/docs/tutorials/kubernetes-basics/) | Anyone heading to platform work | Free, official | The minimum Kubernetes you need before Kubeflow or KServe. |
| [Hugging Face courses](https://huggingface.co/learn) | LLM and agent builders | Free | Practical model hub, inference and agent material for the LLMOps track. |

Paid but worth knowing: DeepLearning.AI's [Machine Learning in Production](https://www.coursera.org/learn/introduction-to-machine-learning-in-production) on Coursera (you can usually audit course videos for free; certificates are paid), and cloud vendor certifications such as AWS Certified Machine Learning Engineer and Google Cloud Professional Machine Learning Engineer (exam fees apply).

## Books

| Book | Author(s) | Cost | Best for |
|---|---|---|---|
| [Designing Machine Learning Systems](https://www.oreilly.com/library/view/designing-machine-learning/9781098107956/) | Chip Huyen | Paid | The best overall book on ML systems: data, features, deployment, drift, monitoring. Start here. |
| [AI Engineering](https://www.oreilly.com/library/view/ai-engineering/9781098166298/) | Chip Huyen | Paid | The follow-up for foundation-model applications: evaluation, RAG, agents, inference optimization. |
| [Machine Learning Engineering](http://www.mlebook.com/) | Andriy Burkov | Read-first, pay-later | Concise, practical overview of the whole ML engineering lifecycle. |
| [Machine Learning Engineering Open Book](https://github.com/stas00/ml-engineering) | Stas Bekman | Free | Training LLMs at scale: hardware, networking, storage, debugging, fault tolerance. |
| [Reliable Machine Learning](https://www.oreilly.com/library/view/reliable-machine-learning/9781098106218/) | Cathy Chen, Niall Richard Murphy, et al. | Paid | SRE thinking applied to ML in large organizations. |
| [Machine Learning Design Patterns](https://www.oreilly.com/library/view/machine-learning-design/9781098115777/) | Valliappa Lakshmanan, Sara Robinson, Michael Munn | Paid | 30 named patterns for data, training, serving and reproducibility. |
| [Practical MLOps](https://www.oreilly.com/library/view/practical-mlops/9781098103002/) | Noah Gift, Alfredo Deza | Paid | Hands-on with cloud services and CI/CD. |
| [Building Machine Learning Powered Applications](https://www.oreilly.com/library/view/building-machine-learning/9781492045106/) | Emmanuel Ameisen | Paid | Taking one product idea all the way from prototype to deployment. |

Many of the O'Reilly titles are readable through an O'Reilly subscription, which some public libraries and employers provide.

## Essential papers and guides

Short, free reading that shaped the field:

- [Hidden Technical Debt in Machine Learning Systems](https://proceedings.neurips.cc/paper/2015/hash/86df7dcfd896fcaf2674f757a2463eba-Abstract.html) (Sculley et al., NeurIPS 2015). The famous diagram where the model code is a tiny box surrounded by infrastructure.
- [The ML Test Score: A Rubric for ML Production Readiness](https://research.google/pubs/the-ml-test-score-a-rubric-for-ml-production-readiness-and-technical-debt-reduction/) (Breck et al., Google). 28 concrete tests you can score your system against.
- [Rules of Machine Learning](https://developers.google.com/machine-learning/guides/rules-of-ml) (Martin Zinkevich, Google). 43 rules; rule #1 is "don't be afraid to launch a product without machine learning".
- [MLOps: Continuous delivery and automation pipelines in machine learning](https://cloud.google.com/architecture/mlops-continuous-delivery-and-automation-pipelines-in-machine-learning) (Google Cloud). The source of the widely used "level 0, 1, 2" maturity model.
- [MLOps maturity model](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/mlops-maturity-model) (Microsoft). A five-level alternative with concrete descriptions per level.
- [Machine Learning Lens, AWS Well-Architected](https://docs.aws.amazon.com/wellarchitected/latest/machine-learning-lens/machine-learning-lens.html). A checklist-style review for ML workloads.
- [Model Cards for Model Reporting](https://arxiv.org/abs/1810.03993) (Mitchell et al.) and [Datasheets for Datasets](https://arxiv.org/abs/1803.09010) (Gebru et al.). The standard documentation formats.
- [Challenges in Deploying Machine Learning: a Survey of Case Studies](https://arxiv.org/abs/2011.09926) (Paleyes, Urma, Lawrence). What goes wrong at each stage, from real reports.
- [Your AI product needs evals](https://hamel.dev/blog/posts/evals/) (Hamel Husain). The most practical short guide to evaluation for LLM products.
- [ml-ops.org](https://ml-ops.org/). A free, vendor-neutral set of articles on principles, the MLOps stack canvas and model governance.

## Tools by category

Legend: OSS = open-source license; "open core" = open-source core with paid hosted or enterprise features; "source available" = code is visible but the license restricts production use.

### Experiment tracking

| Tool | License | Notes |
|---|---|---|
| [MLflow](https://github.com/mlflow/mlflow) | OSS (Apache 2.0) | **Best default.** Tracking, model registry, packaging and, since MLflow 3, GenAI tracing, prompt registry and LLM-judge evaluation. Run `mlflow ui` locally or use the managed version in Databricks. |
| [Weights & Biases](https://wandb.ai/) | Commercial (free tier) | Polished dashboards, sweeps, artifacts and reports; very popular in deep learning research. Part of CoreWeave since May 2025. |
| [ClearML](https://github.com/clearml/clearml) | Open core | Tracking plus orchestration, data management and remote execution agents. Good if you want one self-hosted suite. |
| [Aim](https://github.com/aimhubio/aim) | OSS | Lightweight self-hosted tracker with a fast UI for comparing thousands of runs. |
| [Comet](https://www.comet.com/) | Commercial (free tier) | Hosted tracking and model production monitoring; also maintains the open-source Opik LLM eval tool. |
| [TensorBoard](https://www.tensorflow.org/tensorboard) | OSS | Built-in visualizer for TensorFlow and PyTorch training curves. Fine for solo work, not a registry. |
| [DVCLive](https://doc.dvc.org/dvclive) | OSS | Minimal metric logging that stores results in Git with DVC. |

Neptune.ai was a popular option but was acquired by OpenAI and its hosted service was switched off in March 2026, so avoid tutorials that depend on it.

### Data and model versioning

| Tool | License | Notes |
|---|---|---|
| [DVC](https://dvc.org/) | OSS (Apache 2.0) | Git-like versioning for datasets and models stored in S3, GCS, Azure or SSH; also defines reproducible pipelines (`dvc.yaml`). Now stewarded by the lakeFS team. Best pick for small and medium datasets. |
| [lakeFS](https://github.com/treeverse/lakeFS) | Open core | Git-style branches and commits over an entire object-store data lake. Best for large, shared data. |
| [Delta Lake](https://delta.io/) | OSS | ACID tables with time travel on Parquet; default in Databricks. |
| [Apache Iceberg](https://iceberg.apache.org/) | OSS | Open table format with snapshots and time travel, supported by most query engines. |
| [Hugging Face Hub](https://huggingface.co/docs/hub/index) | Hosted (free public repos) | Git-based hosting for models and datasets with model cards; the default way to share open weights. |
| [Git LFS](https://git-lfs.com/) | OSS | Simple large-file storage for Git. Fine for a few files, not for datasets that change often. |

### Pipelines and orchestration

| Tool | License | Best for |
|---|---|---|
| [Apache Airflow](https://airflow.apache.org/) | OSS | The most widely deployed scheduler for data pipelines; Airflow 3 (2025) added DAG versioning and a new UI. Choose it when the data team already runs it. |
| [Prefect](https://github.com/PrefectHQ/prefect) | Open core | Pythonic flows with decorators; quickest path from a script to a scheduled, retried pipeline. |
| [Dagster](https://github.com/dagster-io/dagster) | Open core | Asset-centric pipelines with strong typing, lineage and testing; great for data plus ML in one place. |
| [Kubeflow Pipelines](https://www.kubeflow.org/docs/components/pipelines/) | OSS | Container-native ML pipelines on Kubernetes. Pick it if your platform team runs Kubernetes. |
| [Flyte](https://github.com/flyteorg/flyte) | OSS | Typed, versioned, Kubernetes-native workflows built for ML and data at scale. |
| [Metaflow](https://github.com/Netflix/metaflow) | OSS | Netflix's human-friendly framework: write Python, run locally, scale to AWS or Kubernetes. |
| [ZenML](https://github.com/zenml-io/zenml) | Open core | A pipeline abstraction that plugs into many orchestrators, trackers and deployers. |
| [Kedro](https://github.com/kedro-org/kedro) | OSS | Project template and pipeline structure for clean, testable data science code. |
| [Argo Workflows](https://github.com/argoproj/argo-workflows) | OSS | General Kubernetes workflow engine; Kubeflow Pipelines runs on it. |

**Best pick**: Prefect or Dagster for small teams; Airflow for companies with existing data engineering; Kubeflow or Flyte for Kubernetes-first platform teams.

### Feature stores

| Tool | License | Notes |
|---|---|---|
| [Feast](https://github.com/feast-dev/feast) | OSS | The most common open-source feature store; offline store for training, online store (Redis, DynamoDB and others) for low-latency serving, point-in-time correct joins. |
| [Hopsworks](https://www.hopsworks.ai/) | Open core | Full feature store platform with its own online database and model serving. |
| Cloud feature stores | Paid | Databricks Feature Store, SageMaker Feature Store and Vertex AI Feature Store integrate with their own platforms. |

You probably do not need a feature store until several models share features or you need online features with strict latency. Many teams start with a well-documented SQL view.

### Data validation and quality

| Tool | License | Notes |
|---|---|---|
| [Great Expectations (GX Core)](https://github.com/fivetran/great_expectations) | OSS | Now stewarded by Fivetran. Declarative "expectations" about your data, run in pipelines, with readable data docs. |
| [Pandera](https://github.com/unionai-oss/pandera) | OSS | Schema and statistical checks for pandas, Polars and other dataframes, written as Python classes. Lightest option. |
| [Soda Core](https://github.com/sodadata/soda-core) | Open core | Data quality checks in a YAML language, good for SQL warehouses. |
| [Deepchecks](https://github.com/deepchecks/deepchecks) | Open core | Test suites for data integrity, train-test leakage and model performance. |
| [cleanlab](https://github.com/cleanlab/cleanlab) | OSS | Finds label errors and outliers in your training data automatically. |

### Hyperparameter tuning

| Tool | Notes |
|---|---|
| [Optuna](https://github.com/optuna/optuna) | **Best default.** Define-by-run search spaces, pruning of bad trials, dashboard, integrations with every major framework. |
| [Ray Tune](https://docs.ray.io/en/latest/tune/index.html) | Distributed tuning across a cluster, many search algorithms and schedulers. |
| [Hyperopt](https://github.com/hyperopt/hyperopt) | Older Bayesian optimization library still found in many codebases. |
| W&B Sweeps | Hosted sweep coordination if you already use Weights & Biases. |

### Model serving

| Tool | License | Best for |
|---|---|---|
| [FastAPI](https://github.com/fastapi/fastapi) | OSS | The simplest way to wrap a model in an HTTP API. Learn this first. |
| [BentoML](https://github.com/bentoml/BentoML) | OSS (Apache 2.0) | Packaging models with dependencies into deployable services, with adaptive batching. Joined Modular in February 2026; the open-source project continues. |
| [KServe](https://github.com/kserve/kserve) | OSS | Kubernetes-native serving with autoscaling (including scale to zero), canary rollouts and LLM support. A CNCF incubating project. |
| [NVIDIA Triton Inference Server](https://github.com/triton-inference-server/server) | OSS | High-throughput GPU serving for many frameworks with dynamic batching and model ensembles. |
| [Ray Serve](https://docs.ray.io/en/latest/serve/index.html) | OSS | Python-native serving that composes several models and scales on a Ray cluster. |
| [MLServer](https://github.com/SeldonIO/MLServer) | OSS (Apache 2.0) | Lightweight inference server that speaks the V2 inference protocol. |
| [Seldon Core](https://github.com/SeldonIO/seldon-core) | Source available (BSL since 2024) | Mature Kubernetes serving; production use requires a commercial license for releases after January 2024. |
| [ONNX Runtime](https://onnxruntime.ai/) | OSS | Fast cross-platform inference after exporting a model to ONNX; great for CPU and edge. |
| [TensorFlow Serving](https://github.com/tensorflow/serving) | OSS | Long-standing server for TensorFlow SavedModels. |

TorchServe is now marked "Limited Maintenance" (no planned updates or security patches), so do not choose it for new projects.

### LLM serving and gateways

| Tool | Notes |
|---|---|
| [vLLM](https://github.com/vllm-project/vllm) | **Best default** for serving open-weight LLMs on GPUs: PagedAttention, continuous batching, OpenAI-compatible server, broad model support. |
| [SGLang](https://github.com/sgl-project/sglang) | High-performance serving runtime with RadixAttention prefix caching; strong for agentic and structured-output workloads. |
| [llama.cpp](https://github.com/ggml-org/llama.cpp) | C/C++ inference for quantized GGUF models on CPUs, Apple Silicon and consumer GPUs. |
| [Ollama](https://github.com/ollama/ollama) | The easiest way to run local models on a laptop, built on llama.cpp. |
| [NVIDIA TensorRT-LLM](https://github.com/NVIDIA/TensorRT-LLM) | Maximum throughput on NVIDIA hardware, at the cost of more build complexity. |
| [LiteLLM](https://github.com/BerriAI/litellm) | Gateway that puts 100+ model providers behind one OpenAI-style API, with budgets, retries, fallbacks and logging. |
| [ai-panel](https://github.com/ai-dashboad/ai-panel) | MIT-licensed, self-hosted AI API gateway and token relay in Go (Kratos) with a React console, with OpenAI and Anthropic compatibility, upstream key-pool failover, rate limits and prepaid usage billing. |

Hugging Face's Text Generation Inference (TGI) is in maintenance mode; Hugging Face points users to vLLM and SGLang for new deployments.

### Monitoring and observability

| Tool | License | Notes |
|---|---|---|
| [Evidently](https://github.com/evidentlyai/evidently) | OSS (Apache 2.0) | **Best default.** Data drift, data quality and model performance reports and test suites, plus LLM evaluation; works in notebooks and pipelines. |
| [NannyML](https://github.com/NannyML/nannyml) | OSS | Development has slowed (last commit mid-2025). Estimates model performance *before* ground-truth labels arrive, and ties drift to performance impact. |
| [Prometheus](https://prometheus.io/) + [Grafana](https://grafana.com/) | OSS | The standard stack for service metrics: latency, error rates, throughput, GPU utilization. |
| [OpenTelemetry](https://opentelemetry.io/) | OSS | Vendor-neutral traces, metrics and logs; most LLM tracing tools now accept OpenTelemetry data. |
| Arize AX, Fiddler, Datadog | Paid | Commercial ML and LLM monitoring with alerting and explainability. |

What to monitor, in order of importance: (1) the business metric the model exists to move, (2) model quality once labels arrive, (3) prediction distribution, (4) input feature drift and missing values, (5) latency, errors and cost.

### LLM tracing and evaluation (LLMOps)

| Tool | License | Notes |
|---|---|---|
| [Langfuse](https://github.com/langfuse/langfuse) | OSS core (MIT) | **Best default for self-hosting.** Traces, prompt management, datasets, evals and cost tracking. Part of ClickHouse since January 2026; remains open source. |
| [Arize Phoenix](https://github.com/Arize-ai/phoenix) | Source available (Elastic License 2.0) | OpenTelemetry-based tracing and evaluation that runs locally in a notebook or as a server. Free to self-host. |
| [MLflow 3 tracing and GenAI evaluation](https://mlflow.org/docs/latest/genai/) | OSS | Good choice if you already use MLflow for classic models. |
| [Opik](https://github.com/comet-ml/opik) | OSS | Comet's open-source tracing, evaluation and prompt optimization tool. |
| [Promptfoo](https://github.com/promptfoo/promptfoo) | OSS (MIT) | CLI and CI tool for prompt and model regression tests and red teaming. Now part of OpenAI; still MIT licensed. |
| [DeepEval](https://github.com/confident-ai/deepeval) | OSS | Pytest-style unit tests for LLM outputs with many built-in metrics. |
| [Ragas](https://github.com/vibrantlabsai/ragas) | OSS | Metrics and test-set generation for retrieval-augmented generation (RAG). |
| [Inspect](https://inspect.aisi.org.uk/) | OSS | The UK AI Security Institute's framework for rigorous LLM and agent evaluations. |
| [lm-evaluation-harness](https://github.com/EleutherAI/lm-evaluation-harness) | OSS | Standard tool for running academic benchmarks against a model. |
| LangSmith, Braintrust | Paid (free tiers) | Hosted tracing and evaluation platforms. |

Rule of thumb: start by reading 50 to 100 real traces by hand, write down the failure modes, and only then automate checks for the failures you actually see.

### Data labeling

| Tool | License | Notes |
|---|---|---|
| [Label Studio](https://github.com/HumanSignal/label-studio) | Open core | Multi-type labeling (text, images, audio, video, time series) with ML-assisted pre-labeling. Best general pick. |
| [CVAT](https://github.com/cvat-ai/cvat) | Open core | Purpose-built for image and video annotation (boxes, polygons, tracking). |
| [Argilla](https://github.com/argilla-io/argilla) | OSS | Collaborative data curation for NLP and LLM datasets, including preference data; maintained under Hugging Face. |
| [cleanlab](https://github.com/cleanlab/cleanlab) | OSS | Use it after labeling to find likely mistakes. |

### Compute, containers and infrastructure

| Tool | Notes |
|---|---|
| [Docker](https://docs.docker.com/) | Package code and environment into images. Non-negotiable skill. |
| [Kubernetes](https://kubernetes.io/docs/home/) | Runs containers at scale; the base layer under Kubeflow, KServe and many platforms. |
| [Ray](https://github.com/ray-project/ray) | Distributed Python for data processing, training, tuning and serving. |
| [SkyPilot](https://github.com/skypilot-org/skypilot) | Run jobs on whichever cloud or Kubernetes cluster has GPUs available, with spot instance recovery. |
| [dstack](https://github.com/dstackai/dstack) | Open-source alternative to Kubernetes and Slurm for AI workloads across clouds and on-prem. |
| [Terraform](https://developer.hashicorp.com/terraform) / [OpenTofu](https://opentofu.org/) | Infrastructure as code. OpenTofu is the open-source fork created after Terraform's 2023 license change. |
| [uv](https://github.com/astral-sh/uv) | Very fast Python package and project manager; makes reproducible environments painless. |

### Managed end-to-end platforms

All paid, usually with free credits for new accounts:

- [Amazon SageMaker AI](https://aws.amazon.com/sagemaker/) (AWS)
- [Vertex AI](https://cloud.google.com/vertex-ai) (Google Cloud; Google now markets it as part of its Gemini platform)
- [Azure Machine Learning](https://azure.microsoft.com/en-us/products/machine-learning) (Microsoft)
- [Databricks](https://www.databricks.com/) (managed MLflow, Unity Catalog, model serving)

Pick the one your company already uses. If you are learning alone, do the open-source stack first; the concepts transfer directly and you will understand what the managed services hide.

## Reference stacks for different team sizes

**Solo or student project (free)**

- Git + GitHub, uv, Docker
- MLflow (local) and DVC with a free cloud bucket or local remote
- Prefect or a cron job
- FastAPI in a container on a small VM or free tier
- Evidently report generated daily

**Startup with 2 to 10 ML people**

- Everything above, plus a hosted or self-hosted MLflow server with a database backend
- Dagster or Prefect for orchestration
- BentoML or a managed endpoint for serving
- Prometheus + Grafana, Evidently or NannyML for model monitoring
- For LLM apps: LiteLLM gateway, Langfuse, Promptfoo in CI

**Larger organization with a platform team**

- Kubernetes, Terraform/OpenTofu, Argo or Kubeflow Pipelines
- MLflow (or a managed platform) as the central registry with approval workflow
- Feast or a platform feature store
- KServe or Triton for serving, vLLM for open-weight LLMs
- OpenTelemetry everywhere, central dashboards, on-call runbooks for models

## MLOps maturity levels

A simplified version of Google's and Microsoft's models:

| Level | What it looks like | Next step |
|---|---|---|
| 0: Manual | Notebooks, manual training, model files emailed or copied to a server | Track experiments and version data |
| 1: Reproducible | Scripts in Git, experiment tracking, data versioning, model registry | Automate the training pipeline |
| 2: Automated training | Pipeline retrains on schedule or trigger; models are validated before registration | Automate deployment with CI/CD |
| 3: Automated deployment | Tests, canary or shadow releases, one-click rollback | Close the loop with monitoring |
| 4: Full loop | Monitoring triggers retraining; lineage and audit trail for every prediction | Optimize cost, latency, and team workflow |

Most companies sit between levels 1 and 2. Getting from 0 to 1 is the cheapest, highest-value move.

## Projects to build

Each project should end with a README, a diagram, and a short demo video or live link. These are far more convincing to hiring managers than certificates.

1. **Reproducible training repo** (beginner, 1 week). A public dataset, a scikit-learn model, MLflow tracking, DVC for data, a Makefile, pytest tests and a Dockerfile.
2. **Batch scoring pipeline** (beginner, 1 to 2 weeks). A Prefect or Dagster flow that pulls new data daily, validates it with Pandera, scores it, writes results to a database, and posts a summary.
3. **Real-time prediction API** (intermediate, 2 weeks). FastAPI or BentoML service with input validation, logging, a load test with [Locust](https://locust.io/), deployed to a cloud VM or Kubernetes.
4. **Drift monitoring dashboard** (intermediate, 2 weeks). Simulate drift on a time-based dataset, compute daily Evidently reports, show them in Grafana or a small web page, and trigger retraining when a threshold is crossed.
5. **CI/CD for models** (intermediate, 2 weeks). GitHub Actions that trains a small model on every pull request, compares it to the production model in the MLflow registry, and comments the metric delta on the PR.
6. **Kubernetes deployment with canary release** (advanced, 3 weeks). KServe on a local kind cluster, two model versions, traffic split, and a rollback demo.
7. **Self-hosted LLM service** (advanced, 2 to 3 weeks). vLLM serving an open-weight model, LiteLLM in front for keys and budgets, Langfuse for tracing, and a Promptfoo or DeepEval suite in CI that blocks prompt regressions.
8. **End-to-end capstone** (advanced, 4+ weeks). Combine the above for one realistic use case, such as demand forecasting or support-ticket routing, with an architecture diagram and a postmortem of something that broke.

## Production checklist

Before calling a model "in production", you should be able to answer yes to most of these:

- [ ] The model can be rebuilt from a recorded code commit, data version and config.
- [ ] Training data and serving data go through the same feature code (no training-serving skew).
- [ ] There is a held-out evaluation set that reflects real traffic, including important slices (regions, user types, rare classes).
- [ ] The model beats a simple baseline and the current production model.
- [ ] Input data is validated (schema, ranges, missing values) before training and before serving.
- [ ] The model is in a registry with an owner, version, metrics and a model card.
- [ ] Deployment is automated and can be rolled back in minutes.
- [ ] Latency, throughput, error rate and cost are monitored with alerts.
- [ ] Prediction and input distributions are logged and checked for drift.
- [ ] There is a plan for getting labels or feedback, and a retraining trigger.
- [ ] Privacy, security (secrets, dependency scanning, safe model file formats such as safetensors) and access control are handled.
- [ ] Someone is on call, and there is a runbook for "the model is behaving badly".

## Blogs, communities and newsletters

- [MLOps Community](https://mlops.community/). A long-running practitioner community (Slack, podcast, talks); its site now redirects to the Agentic AI Foundation.
- [DataTalks.Club](https://datatalks.club/). Free courses, Slack and events, home of MLOps Zoomcamp.
- [Chip Huyen's blog](https://huyenchip.com/blog/). Long-form essays on ML systems, real-time ML and AI engineering.
- [Eugene Yan](https://eugeneyan.com/). Applied ML and LLM system design from industry.
- [Hamel Husain's blog](https://hamel.dev/). Practical LLM evaluation and fine-tuning.
- [Applied ML](https://github.com/eugeneyan/applied-ml). Curated papers and blog posts on how companies run ML in production.
- [Uber engineering blog (Michelangelo posts)](https://www.uber.com/blog/engineering/), [Netflix Tech Blog](https://netflixtechblog.com/) and [Airbnb engineering](https://medium.com/airbnb-engineering). Real platform write-ups from teams running ML at scale.
- [Evidently blog](https://www.evidentlyai.com/blog). Practical posts on monitoring and evaluation.

## Other awesome lists

- [EthicalML/awesome-production-machine-learning](https://github.com/EthicalML/awesome-production-machine-learning). A very large index of production ML libraries.
- [kelvins/awesome-mlops](https://github.com/kelvins/awesome-mlops). Tools grouped by category.
- [visenger/awesome-mlops](https://github.com/visenger/awesome-mlops). Reading list of articles, papers and talks.

## FAQ

**What is the difference between MLOps and DevOps?**
DevOps automates building, testing and releasing code. MLOps applies the same ideas to systems whose behavior also depends on data and trained model artifacts, so it adds data versioning, experiment tracking, model validation, drift monitoring and retraining.

**What is the difference between MLOps and LLMOps?**
LLMOps is MLOps for applications built on large language models. Training is often replaced by prompting, retrieval and fine-tuning, so the work shifts toward evaluation, tracing, prompt and config versioning, guardrails, cost control and efficient serving of large models.

**Is MLOps a good career in 2027?**
Job titles vary (MLOps engineer, ML platform engineer, ML engineer, AI engineer), but the skills behind them (shipping, scaling and monitoring models) stay in demand as more companies deploy AI. Many teams now hire "ML engineers" or "AI engineers" who are expected to own MLOps, rather than a separate MLOps role.

**Do I need Kubernetes to do MLOps?**
No. Many teams run production models on managed endpoints, serverless functions or a single VM. Learn Kubernetes when you target platform roles or need autoscaling across many models.

**Which MLOps tool should I learn first?**
MLflow. It is free, quick to run, used widely in industry, and teaches the core ideas of runs, artifacts and a model registry.

**MLflow vs Weights & Biases?**
MLflow is open source and self-hostable with a built-in model registry, and is the default in Databricks. Weights & Biases is a commercial hosted product with a more polished UI for deep learning research and team reports. Both are fine; pick what your team uses.

**Kubeflow vs Airflow?**
Airflow is a general scheduler used mostly for data pipelines; Kubeflow is a set of ML tools (pipelines, notebooks, training operators, serving) built on Kubernetes. Airflow is easier to start with; Kubeflow fits teams already running Kubernetes.

**What is model drift?**
A drop in model quality over time because the data changed. *Data drift* means the input distribution shifted; *concept drift* means the relationship between inputs and the correct answer changed. Monitoring tools detect the first directly and estimate the second once labels arrive.

**Do I need a feature store?**
Only when several models reuse the same features, or when you need fresh features at low latency for online predictions. Before that, shared SQL or Python feature code is enough.

**How much math do I need for MLOps?**
Less than for research. You need enough statistics to understand evaluation metrics, sampling and drift tests. Software engineering, cloud and data skills matter more.

**Are MLOps certifications worth it?**
Cloud certifications (AWS, Google Cloud, Azure) help when a job requires that cloud. A public project with a working pipeline, deployment and monitoring usually says more.

## Where to go next

- Build project 1 from [Projects to build](#projects-to-build) this week, then add one stage per week.
- Work through [Made With ML](https://madewithml.com/) or join the next [MLOps Zoomcamp](https://github.com/DataTalksClub/mlops-zoomcamp) cohort.
- Read *Designing Machine Learning Systems*, then *AI Engineering* if you are building on LLMs.
- For large-scale training infrastructure, read the [ML Engineering open book](https://github.com/stas00/ml-engineering).
- Join [DataTalks.Club](https://datatalks.club/) and read other teams' postmortems; they teach more than tool docs.

## Contributing

Contributions are welcome. Please:

- Add a tool only if it is actively maintained (commits in the last 6 months) and say what it is best for, in one plain sentence.
- Mark licenses honestly (OSS, open core, source available, paid) and note acquisitions or maintenance-mode status.
- Keep links to official sites, docs or repos. No affiliate links.
- Remove or flag dead and archived projects when you spot them.

## License

Content is licensed under [CC BY 4.0](LICENSE).

If this helped you, a star helps others find it.

## More free resources
Part of the [Ralpberry Labs](https://github.com/Ralpberry-Labs) open-source collection. See also [Top 100 Open Source](https://github.com/Ralpberry-Labs/top-100-oss).
