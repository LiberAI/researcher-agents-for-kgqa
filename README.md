# Towards Researcher Agents for Knowledge-Graph Question Answering

**Liber AI** — Submission to the [Second International TEXT2SPARQL Challenge](https://text2sparql.aksw.org/), Co-Located with Text2KG at ESWC 2026, Dubrovnik, Croatia.

> **Live demo:** [http://research.liberai.org:8000/](http://research.liberai.org:8000/)

---

## Overview

An agentic KGQA system that translates natural language questions into SPARQL queries via a multi-step pipeline:

1. **Question analysis** — LLM extracts named entities and ontology concepts
2. **Entity linking** — Redis-backed surface-form index maps entity mentions to resource URIs
3. **Ontology lookup** — Embedding-based search (OpenAI `text-embedding-3-small` + gensim KeyedVectors) over dbo/dbp terms
4. **SPARQL generation** — LLM generates a query from linked entities + ontology context
5. **Verify & revise** — Query is executed; if it returns 0 results, the LLM revises up to 2 times

Supports three datasets:
- **DBpedia 2015-10 (DB25)** — `https://text2sparql.aksw.org/2025/dbpedia/`
- **DBpedia 2015-10 (DB26)** — `https://text2sparql.aksw.org/2026/dbpedia/`
- **Corporate CK25** — `https://text2sparql.aksw.org/2026/corporate/`

---

## Architecture

```
Question
   │
   ▼
LLM Analysis (entities, concepts, answer type)
   │
   ├─► Entity Linking    (Redis surface forms  │  embedding instance index for CK25)
   │
   ├─► Ontology Lookup   (gensim KeyedVectors, OpenAI embeddings)
   │
   ▼
SPARQL Generation  (LLM with full URI rules, dbo-preference prompt)
   │
   ▼
Verify & Revise loop  (execute → 0 results → LLM revision, up to 2×)
   │
   ▼
Final SPARQL Query
```

---

## API

### Challenge endpoints

```
GET /answer?question=...&dataset=...
GET /m/{model}/answer?question=...&dataset=...
GET /stream?question=...&dataset=...
GET /m/{model}/stream?question=...&dataset=...
```

**Supported dataset values:**
- `https://text2sparql.aksw.org/2025/dbpedia/`
- `https://text2sparql.aksw.org/2026/dbpedia/`
- `https://text2sparql.aksw.org/2026/corporate/`

**Supported model slugs** (`{model}`):
`gemini-3-flash-preview`, `claude-sonnet-4.6`, `gpt-5.4-mini`, `deepseek-v3.2`, `qwen3.5-122b-a10b`, `gemma-3-27b-it`

### Utility endpoints

```
GET /models          — list available models
```

---

## Setup

### Requirements

- Python 3.11+, Pipenv
- Redis instance with DBpedia surface-form index
- OpenRouter API key (set `OPENROUTER_API_KEY` in `.env`)
- Oxigraph SPARQL endpoint with DBpedia 2015-10 loaded (set `DBPEDIA_SPARQL_ENDPOINT` in `.env`)

### Install & run

```bash
pipenv install
pipenv run uvicorn src.api:app --host 0.0.0.0 --port 8000 --reload
```

### Build ontology index (first time)

```bash
# DBpedia ontology + infobox properties
pipenv run python scripts/reindex_ontology.py

# Corporate CK25 dataset
pipenv run python scripts/build_corporate_index.py
```

### Deploy

```bash
bash scripts/deploy.sh
```

---

## Evaluation

The UI's **Evaluate** tab runs the agent against the full 100-question DBpedia benchmark, scored by Claude Sonnet 4.6 as LLM judge across four axes:

| Axis | What it measures |
|---|---|
| BGP Nodes | Correctness of entity/resource URIs |
| BGP Predicates | Correctness of property/predicate URIs |
| Inner ops | FILTER, OPTIONAL, UNION within WHERE |
| Outer ops | Query form (SELECT/ASK), COUNT, ORDER BY, LIMIT |

Best overall accuracy: **0.22** (v6/v8, DeepSeek V3.2, N=100).

---

## Citation

See [`CITATION.cff`](CITATION.cff).

---

## Authors

- **Tommaso Soru** — [tom@liberai.org](mailto:tom@liberai.org)
- **Abdulsobur Oyewale** — [abdulsobur@liberai.org](mailto:abdulsobur@liberai.org)

Liber AI Research, London, United Kingdom
