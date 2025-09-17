# **ImaginePro (AI Layer)** — Generative Image Editing SaaS  
_Object removal • Background change • Object recolor • Generative fill • Image restore • Credit billing_

[![LLM](https://img.shields.io/badge/GenAI-Cloudinary%20Generative-8A2BE2)](#)
[![Framework](https://img.shields.io/badge/Web-Next.js-000000?logo=nextdotjs&logoColor=white)](#)
[![Queue](https://img.shields.io/badge/Jobs-Background%20Workers-0ea5e9)](#)
[![Payments](https://img.shields.io/badge/Billing-Stripe%20Credits-6c3bf5)](#)
[![Privacy](https://img.shields.io/badge/Privacy-PII%20redaction%20%7C%20NSFW%20filters-10b981)](#)
[![License](https://img.shields.io/badge/License-MIT%20or%20Private-999999)](#)

> 🖼️ **Goal:** Make advanced generative edits **production-reliable**—clean APIs, safe defaults, deterministic params, credit metering, and exportable results.

---

## 📌 What this AI layer provides (developer view)

- **Unified API** for image actions: `remove_object`, `change_background`, `recolor`, `generative_fill`, `restore`.  
- **Mask pipeline** that accepts brush strokes, polygons, or binary masks; auto-normalizes to model expectations.  
- **Deterministic controls**: seeds, strength, CFG-like weights, resolution caps, aspect safety.  
- **Safety**: NSFW prefilter, prompt scrubber, watermark toggle, usage audit trail.  
- **Billing**: credit-based metering with **Stripe** webhooks and idempotent charge records.  
- **Observability**: stage spans, cost metrics, failure taxonomy.

---

## 🧭 Architecture

flowchart LR
  U[Next App] -->|REST| API[API Service]
  API --> CLD[Cloudinary GenAI]
  API --> STRIPE[Stripe Billing]
  API --> DB[MongoDB]
  API --> ST[Object Storage]
  API --> Q[Job Queue]
  Q --> WK[Worker Nodes]
  WK --> CLD
  WK --> ST
  WK --> DB
