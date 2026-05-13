
<img width="243" height="150" alt="gluu_rag_architecture" src="https://github.com/user-attachments/assets/ec247de1-1411-413d-827c-0a0bd6a382f2" />


<img width="159" height="150" alt="gluu_assistant_architecture" src="https://github.com/user-attachments/assets/c4f33f8e-4380-4b21-b548-2d143190d0fa" />


## Phase 1 — Ingestion (runs once to build the knowledge base)

ingest.ts is the entry point that orchestrates everything. It calls scraper.ts to crawl docs.gluu.org and fetch markdown files from GitHub. The raw text is passed to chunker.ts, which splits it into ~500-character overlapping chunks so large docs become digestible pieces. Each chunk is sent to Ollama's nomic-embed-text model, which converts it into a vector (a list of numbers representing meaning). Those vectors are stored in ChromaDB at localhost:8000, persisted to disk, ready for searching.

## Phase 2 — Query (runs on every user question)

When a user asks a question — via the web UI, CLI, or REST API — assistant.ts takes over. It sends the question to the same nomic-embed-text model to embed it into a vector using the same "language" as the stored chunks. It then asks ChromaDB for the top-5 most semantically similar chunks (cosine similarity search). Those chunks become the context, which gets injected into a prompt sent to the LLM (llama3 or mistral). The model generates an answer grounded in that context, streamed back token by token via SSE (Server-Sent Events) to the browser, or printed directly in the terminal.

## Shared infrastructure

config.ts and .env are read by every module to know which Ollama models to use, where ChromaDB lives, chunk sizes, and the server port. Ollama and ChromaDB are both local services — nothing leaves your machine.

## Why this pattern (RAG)?

A plain LLM doesn't know Gluu's docs — its training data is general. RAG (Retrieval-Augmented Generation) solves this by fetching the relevant docs at query time and handing them to the LLM as context, so the model answers from your documentation rather than guessing.

