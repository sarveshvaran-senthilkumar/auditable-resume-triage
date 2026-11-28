# AUDITABLE RESUME TRIAGE SYSTEM

**Evidence-Backed Shortlisting from Email, with Built-In Guardrails**

A local pipeline that turns a recruiter's inbox into a prioritized, explained
shortlist, and keeps a verifiable record of how each decision was reached.
No resume content is sent to third-party LLM APIs: all LLM calls go to a
self-hosted model. (Resumes still arrive through Gmail, so this is a claim
about LLM processing, not about email transport.)


## Why this exists

Recruiters receive hundreds of resumes per opening, often by email and often
duplicated across staffing vendors. Keyword filters miss equivalent wording,
and many AI screeners give unexplained scores, send candidate data to third
parties, or can be steered by hidden text in a resume. Some published audits
also show that embedding-based screening can shift rankings based on
demographic signals in names (see [References](#references)).

This project focuses on what most open-source screeners skip: **measured
trust**. Accuracy, cost, fairness, faithfulness and injection resistance are
evaluated and reported, not assumed.

## What it does

- **Ingests** resumes from Gmail and upload, exactly once, with duplicate and
  vendor-resubmission handling
- **Parses** resumes mostly in plain Python: sections, dates, overlap-merged
  experience, taxonomy-based skill matching
- **Classifies** by role and experience level with a cascade: trained
  classifier first, LLM only for uncertain cases
- **Ranks** candidates against confirmed requirements using hybrid
  keyword + semantic scoring, with a per-candidate explanation
- **Answers** recruiter questions using quoted resume evidence, and abstains
  when the evidence isn't there
- **Guards** the pipeline at three points (input, retrieved context, output):
  hidden-text and prompt-injection defense, protected-attribute filtering,
  quote verification, and human approval before anything is sent
- **Audits** every decision (criteria, versions, evidence, human overrides)
  and handles reclassification and deletion across all stores

## Design principles

1. Deterministic code first, trained model second, LLM last
2. Scenarios live in data and config, not in code branches
3. Never guess: uncertain cases go to a review queue
4. Supports a recruiter's decision; it does not make one
5. Every claim in this README links to a reproducible script

## Architecture

Layered: presentation, API and access, orchestration, guardrails,
intelligence (parse, classify, rank, RAG), knowledge (taxonomy, embeddings,
FAISS), ingestion, and a single-source-of-truth data layer. Layers call
downward only.

![Layered architecture](docs/images/arch-layer.svg)

### Data flow

![End-to-end data flow](docs/images/data-flow-idea.svg)

- **Ingestion (async):** Gmail/upload → hash and dedupe → clean and parse →
  skills and dates → classify (LLM last) → store and index
- **Query:** auth and guards → cache and memory → hybrid filtered search →
  prompt and LLM → output guards → human approval → audit and cache write →
  response with evidence

### Edge cases by design

- **No job description:** browse and filter mode; no invented ranking
- **Short request ("3-5 yr Java dev"):** converted to criteria and confirmed
  by the recruiter before ranking
- **Reclassified candidate:** one record per candidate; role folders are
  generated views; recruiter overrides are never overwritten
- **Deleted candidate:** cascades through database, files, index, caches and
  memory; decision records are kept only in pseudonymized form

## Evaluation

| Area | Metric | 
|---|---|
| Classification | Role macro-F1, level accuracy | 
| Parsing | Experience error (years) | 
| Ranking | Precision@5, NDCG |
| RAG | Retrieval hit rate, faithfulness |
| Cost | Tokens per resume, accuracy vs. tokens |
| Fairness | Rank shift under name swaps, with and without blind mode | 
| Robustness | Injection success rate, defenses off vs. on | 


## Roadmap

- [ ] Evaluation set and baseline metrics for the legacy agent
- [ ] Ingestion and deterministic parsing
- [ ] Sanitizer (hidden text, injection)
- [ ] Classification cascade
- [ ] Storage, lifecycle and deletion cascade
- [ ] Embeddings, hybrid ranking and explanations
- [ ] Quote-verified RAG
- [ ] Fairness audit and blind mode
- [ ] Caching, tracing and cost dashboard
- [ ] API and recruiter UI

## Tech stack

Python, FastAPI, Pydantic, pdfplumber, scikit-learn, sentence-transformers,
FAISS, MongoDB, Gmail API, Streamlit, pytest, Docker, and a self-hosted Qwen
model via an OpenAI-compatible endpoint.

## Scope and limitations

Not an automated hiring or rejection system. English resumes only; scanned
documents are flagged for manual review rather than parsed. Does not claim to
be bias-free: it measures and reports bias. Not legal advice or a compliance
guarantee.

