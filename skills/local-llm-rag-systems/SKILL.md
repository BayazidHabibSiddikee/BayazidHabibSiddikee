---
name: local-llm-rag-systems
description: Plan a retrieval-augmented assistant using local or remote language models, document ingestion, chunking, vector search, citations, and evaluation.
metadata:
  author: Bayazid Habib Siddikee
  category: AI / Knowledge Systems
  source_projects: "Tools: Ollama, LangChain, LangGraph, ChromaDB, FAISS, embeddings, FastAPI. Source projects: Marin_OS, Learning-Langchain, Agentic_AI_BayazidxMarin, Terminallm."
  status: "portfolio skill; adapt and validate per project"
---

# Local LLM & RAG Systems

## Purpose
Create a document-grounded assistant that retrieves relevant source passages before generating an answer.

## Use when
Building a personal knowledge base, local research assistant, PDF Q&A system, or multi-provider LLM application.

## Inputs
Document types, privacy constraints, model/provider, embedding model, storage choice, update frequency, and answer quality requirements.

## Workflow
1. Define supported sources and ingestion boundaries.
2. Extract text while preserving page/file metadata and report extraction failures.
3. Chunk by document structure where possible; retain source identifiers and offsets.
4. Generate embeddings and index them in a vector store; consider lexical retrieval for exact terms.
5. Retrieve, rerank, and pass source context to the model with an instruction to abstain when evidence is weak.
6. Return source citations and separate retrieved facts from model interpretation.
7. Evaluate retrieval recall, answer faithfulness, latency, and behavior on unanswerable questions.
8. Add incremental indexing, deletion handling, and privacy-aware storage controls.

## Deliverables
Ingestion pipeline, retrieval architecture, API contract, evaluation set, and deployment notes.

## Validation
Use known-answer questions, source attribution checks, stale-document tests, and adversarial prompts embedded in documents.

## Guardrails
Treat retrieved documents as untrusted data. Do not index secrets or personal records without explicit authorization. RAG does not guarantee factual answers.

## Source projects
Marin_OS, Learning-Langchain, Agentic_AI_BayazidxMarin, Terminallm.
