---
title: Authorized Push Payment (APP) on IBM Z
description: LSTM-based Authorized Push Payment (APP) fraud detection solution template for IBM Z and LinuxONE, served with Triton Inference Server and IBM Telum AI acceleration.
---

# Authorized Push Payment (APP) { #ai-solution-patterns }

This solution blueprint describes how to train and serve an LSTM model for Authorized Push Payment (APP) fraud detection on IBM Z. The architecture and key features are described below.

<div class="blueprint-card" markdown>

## Solution Blueprint — Authorized Push Payment (APP) { #app-fraud-featured }

**LSTM Deep Learning for APP Fraud Detection on IBM Z. Developed by IBM in collaboration with MVI Technologies**

[View on GitHub](https://github.com/ambitus/aionz-st-payments-fraud-tis){ .md-button .md-button--primary } [Book a Workshop →](mailto:aionz@us.ibm.com?subject=Book%20a%20Workshop){ .md-button }

---

**IBM and MVI Technologies Collaboration**
{ .blueprint-subheading }

This solution template was developed jointly by IBM and MVI Technologies, combining AI innovation with deep payment-domain expertise. MVI helps banks and payment providers modernize payment infrastructure, replace aging legacy systems, and deploy resilient, high-throughput payment platforms on Linux on Z and z/OS.

Together, IBM and MVI provide a practical blueprint for embedding AI-driven fraud detection directly into modern payment environments while maintaining the security, availability, and performance required for mission-critical financial operations.

---

**Executive Summary**
{ .blueprint-subheading }

Banks continue to face rising Authorized Push Payment (APP) fraud, where customers unknowingly authorize fraudulent transactions. Traditional fraud controls often fail to detect these events because customer credentials, devices, and authentication checks all appear legitimate. At the same time, regulators are increasing consumer protections and shifting a greater share of fraud liability to financial institutions, as demonstrated by the Payment Systems Regulator (PSR) reimbursement requirements for UK Faster Payments and CHAPS participants.

This solution example uses AI-driven sequence analysis to identify suspicious payment behaviors across a series of transactions rather than evaluating each payment in isolation. By running directly on IBM Z and LinuxONE, institutions can perform real-time fraud detection close to payment processing systems, reducing latency and data movement while leveraging IBM Telum AI acceleration. The result is improved fraud detection, lower financial exposure, and a practical path to integrating AI into mission-critical payment operations.

---

**Architecture**
{ .blueprint-subheading }

This solution consists of three components. The model is trained once, exported as a unified ONNX file, and then served either directly in Jupyter or through Triton Inference Server.

```text
┌──────────────────────────────────────────────────────────────────────┐
│           PART 1: MODEL TRAINING                                     │
│           zST-model-training-jupyter/                                │
│           APP_Fraud_LSTM_model_training.ipynb                        │
└──────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│  IBM Synthetic Datasets                                     │
│  us_small_banks.csv · us_small_liquid_accts_people.csv      │
│  us_small_liquid_accts_companies.csv                        │
│  us_small_bank_xfers-chrono.csv                             │
└────────────────────┬────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────┐
│  Data Preparation & Feature Engineering                     │
│  - Join banks / accounts / transactions                     │
│  - Cyclical temporal encoding (month, day, hour)            │
│  - Boolean cast, NaN fill, categorical normalisation        │
└────────────────────┬────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────┐
│  Keras Preprocessing Model                                  │
│  - CyclicalEncoding + Normalization (temporal features)     │
│  - LogTransform + Normalization (amounts, counts)           │
│  - OnnxVocabOneHot (low-cardinality categoricals)           │
│  - OnnxVocabOrdinal + Normalization (high-cardinality)      │
│  - Boolean pass-through                                     │
└────────────────────┬────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────┐
│  LSTM Model Training  (Keras / TensorFlow)                  │
│  - 2 × LSTM(200) stacked layers                             │
│  - Focal loss · EarlyStopping on train F1                   │
│  - Chronological 50/30/20 train/val/test split              │
└────────────────────┬────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────┐
│  Unified ONNX Export                                        │
│  saved_model/fraud_detection_unified.onnx                   │
│  (preprocessing + LSTM + sigmoid — single file)             │
└──────┬──────────────────────────────────────┬───────────────┘
       │                                      │
       ▼                                      ▼
┌──────────────────────────────┐  ┌──────────────────────────────────┐
│  PART 2: SERVING (JUPYTER)   │  │  PART 3: SERVING (TRITON)        │
│  zST-model-serving-jupyter/  │  │  zST-model-serving-triton/       │
│  APP_Fraud_LSTM_model_       │  │  Dockerfile · serve.py ·         │
│    serving.ipynb             │  │    test_triton_client.py         │
│                              │  │                                  │
│  ONNX Runtime (direct)       │  │  NVIDIA Triton Inference Server  │
│  TelumExecutionProvider      │  │  ONNX Runtime backend            │
│    or CPUExecutionProvider   │  │  TelumExecutionProvider (opt.)   │
│  (auto-detected)             │  │                                  │
│  Peak fraud score across     │  │  HTTP · gRPC · Prometheus        │
│  7 timesteps                 │  │  Dynamic batching                │
└──────────────────────────────┘  └──────────────────────────────────┘
```

---

**Key Features**
{ .blueprint-subheading }

The solution template includes the following components and capabilities.

- **LSTM-based Deep Learning Model —** Recurrent neural network capturing temporal patterns across 7-transaction sliding windows
- **Unified ONNX Export —** Preprocessing (cyclical encoding, log transforms, normalisations, vocabulary lookups) and the two-layer LSTM are fused into a single self-contained ONNX file — no separate preprocessing step at serving time
- **Comprehensive Feature Engineering —** 15 numeric and 9 categorical features per transaction covering amounts, account characteristics, bank metrics, and temporal patterns
- **IBM Telum AI Acceleration —** On-chip AI acceleration via the IBM Z Integrated Accelerator for AI with ONNX Runtime
- **Triton Inference Server —** Production-ready model serving with HTTP/REST, gRPC, and Prometheus endpoints

</div>

---

## Additional Use Case Resources { #next-steps }

<div class="grid cards clickable-cards" markdown>

- **[Additional Solution Blueprints](ai-solution-template.md)**

    Explore more AI solution patterns covering generative AI, fraud detection, credit risk, health insurance claims, data preprocessing, and anti-money laundering — all with working code.

- **[Use Cases Overview](overview.md)**

    Understand the three AI entry points — Turnkey Solution, Select a Model, and Build Your Own — to identify the approach that best fits your organization.

- **[AI Lifecycle](../prepare-data/lifecycle-overview.md)**

    Follow the end-to-end AI lifecycle on IBM Z — from preparing data and training models to deploying, serving, and governing AI in production.

- **[Products & Tools](../products-tools/overview.md)**

    Browse the full catalog of IBM Z AI products and tools to identify what fits your use case and entry point.

</div>
