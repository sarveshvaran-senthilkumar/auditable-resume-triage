# auditable-resume-triage

**Auditable Resume Triage: Evidence-Backed Shortlisting from Email, with Built-In Guardrails**

A local pipeline that turns a recruiter's inbox into a prioritized, explained
shortlist, and keeps a verifiable record of how each decision was reached.
Resume content never leaves your infrastructure: all LLM calls go to a
self-hosted model.

> Status: under active development. Results below are filled in as each
> module is evaluated.

## Why this exists

Recruiters receive hundreds of resumes per opening, often by email and often
duplicated across staffing vendors. Keyword filters miss equivalent wording,
and many AI screeners give unexplained scores, send candidate data to third
parties, or can be steered by hidden text in a resume. Published audits also
show that embedding-based screening can shift rankings based on demographic
signals in names.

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
- **Guards** every stage: hidden-text and prompt-injection defense,
  protected-attribute filtering, output verification, human approval before
  anything is sent
- **Audits** every decision (criteria, versions, evidence, human overrides)
  and handles reclassification and deletion without leaving stale traces

## Design principles

1. Deterministic code first, trained model second, LLM last
2. Scenarios live in data and config, not in code branches
3. Never guess: uncertain cases go to a review queue
4. Supports a recruiter's decision; it does not make one
5. Every claim in this README links to a reproducible script

## Architecture

Layered: presentation, API and access, orchestration, guardrails,
intelligence (parse, classify, rank, RAG), knowledge (taxonomy, embeddings,
FAISS), ingestion, and a single-source-of-truth data layer.


## Evaluation

| Area | Metric | Result |
|---|---|---|
| Classification | Role macro-F1, level accuracy | _TBD_ |
| Parsing | Experience error (years) | _TBD_ |
| Ranking | Precision@5, NDCG | _TBD_ |
| RAG | Retrieval hit rate, faithfulness | _TBD_ |
| Cost | Tokens per resume, accuracy vs. tokens | _TBD_ |
| Fairness | Rank shift under name swaps, with and without blind mode | _TBD_ |
| Robustness | Injection success rate, defenses off vs. on | _TBD_ |

## Tech stack

Python, FastAPI, Pydantic, pdfplumber, scikit-learn, sentence-transformers,
FAISS, MongoDB, Streamlit, pytest, Docker, and a self-hosted Qwen model via an
OpenAI-compatible endpoint.

## Scope and limitations

Not an automated hiring or rejection system. English, text-based resumes
only. Does not claim to be bias-free: it measures and reports bias. Not legal
advice or a compliance guarantee.

