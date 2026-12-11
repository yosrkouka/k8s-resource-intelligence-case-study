# K8s Resource Intelligence — Case Study

> **Resource forecasting and intelligent anomaly detection on a Red Hat OpenShift cluster**
> Engineering internship · NextStep IT · 2026

🔒 **The source code is confidential** (company property). This repository presents the project: context, architecture, approach and results. A live walkthrough or demo is available on request.

---

## The problem

Monitoring data on the cluster was used only reactively, and the existing alerting was saturated: over 24 hours, 14 distinct alerts were active, and 3 of them fired **permanently** (5,760 occurrences = every sample). During a real incident, the 3 relevant alerts appeared **once each**, drowned in 13 chronic alerts.

**Goal:** predict future resource usage, detect abnormal behaviour automatically, and assist administrators with a human-in-the-loop recommendation agent.

## Environment & constraints

- Red Hat OpenShift 4.x (Kubernetes), 3-node compact cluster, 48 vCPU, ~94 GiB RAM, 100+ projects
- Prometheus retention limited to **15 days**, on **ephemeral storage**, no Thanos long-term store
- ➜ Had to build an independent storage layer and back up the available history before it expired

## Architecture

| Component | Role |
|---|---|
| **CronJob collector** (every 15 min) | Queries Thanos Querier with 17 PromQL metrics (CPU, memory, storage, network, operational state, alerts) |
| **Shared PVC** (RWX, NFS) | Parquet dataset (~12 bytes/row after compression) |
| **Dev Deployment** (Python 3.11) | Feature engineering, model training, MLflow tracking |
| **Read-only ServiceAccount** | `cluster-monitoring-view` only — no secrets in code, least privilege verified with negative tests |
| **Streamlit dashboard** | Forecasts, anomaly scores, cluster state |
| **Diagnostic agent** | Reads alerts, node and control-plane state, proposes corrective actions — **human validation required** |

PromQL queries are externalized in YAML: adding a metric requires no code change.

## Methodology

**TDSP** (Team Data Science Process) + MLOps practices: versioned pipelines, reproducible experiments (MLflow), temporal train/test splits everywhere.

## Data

- One-off **backfill** of the available history + **continuous** automated collection
- ~4M raw rows → **2.8M** after deduplication, 17 metrics, cluster and namespace level
- **Chaos engineering campaign**: 152 controlled injections (79 memory, 45 CPU, 28 crash), 30.8 h of injected load, with a pre-check that aborts an injection if the cluster is already under load → **dated ground truth** for evaluating detection

## Key results

**1. CPU forecasting (+1 h, regression)** — Gradient Boosting beat the persistence baseline (MAE 2.13 vs 2.53, R² 0.35). Judged insufficient for operations on an erratic shared cluster → problem reframed as incident classification.

**2. Anomaly detection (13 algorithms compared)**

| Best model | Precision | Recall | F1 | AUC |
|---|---:|---:|---:|---:|
| HistGradientBoosting | **0.992** | 0.589 | **0.739** | **0.945** |

Precision went from **0.53 → 0.99** just by replacing a heuristic z-score label with the chaos-engineering ground truth (same models, same features): *the bottleneck was the target definition, not the algorithm.*

**3. Incident prediction 15 minutes ahead** — AUC **0.90** for natural cluster incidents vs 0.80 for randomly injected ones, consistent with progressive degradation having precursors. Most informative features: volatility and variation (rolling std, 60-min deltas), not absolute levels.

## Problems solved along the way

- **Silent data loss**: the collector deduplicated on the `instance` label only, so 112 of 113 namespaces were dropped at every run, with no error. Caught by a row-volume check.
- **Dev pod evicted every 60 s** with no resource pressure: root cause was the kube-descheduler operator profile. Found only through Kubernetes events — a good illustration of the limits of metrics-only monitoring.

## Tech stack

Python · pandas · scikit-learn · LightGBM · XGBoost · MLflow · Streamlit · PromQL · Prometheus / Thanos · Red Hat OpenShift / Kubernetes (CronJob, PVC, RBAC) · Parquet · Jupyter

## My role

End-to-end: data collection pipeline on the cluster, dataset consolidation, feature engineering, modelling and evaluation, chaos-engineering campaign, dashboard and diagnostic agent.

---

📫 Contact: [github.com/yosrkouka](https://github.com/yosrkouka)
