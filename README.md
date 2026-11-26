# A.R.C. (Agentic Retrieval Companion)

Local-first agentic RAG system. Python, MLX, Apple Silicon.

Fully local by default, escalating to hosted API models only when the local path can't serve
the turn. Source is private; walkthrough available on request.

## Architecture

[diagram]

## How it works

- 600M Liquid AI LFM classifier routes each turn to a single-responsibility agent
  (retrieval, summarization, classification, tool execution)
- RAG over a local vector store — mxbai-embed-large-v1 embeddings, cosine similarity, top-k rerank
- Tiered inference behind an adapter that swaps backends without touching agent logic
- Test-first: injectable interfaces, pytest on deterministic components, structural assertions
  on generative ones
- Multi-tier memory: short-term buffer plus long-term compression

## Demo

Upon Request

## License

AGPL-3.0
