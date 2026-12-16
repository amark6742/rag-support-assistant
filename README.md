# RAG Support Assistant

A document Q&A assistant built with Spring Boot, PostgreSQL (pgvector) and Kafka.
Users upload documents, the system ingests them asynchronously, and answers
questions grounded in those documents, with streamed responses.

> **Status:** work in progress (started Week 1 of my interview-prep plan)

## Features (planned)

- [ ] Document upload API
- [ ] Async ingestion pipeline over Kafka: upload, chunk, embed, store
- [ ] Vector search with pgvector
- [ ] RAG answer generation with source citations
- [ ] Streaming responses over Server-Sent Events (SSE)
- [ ] Tool / function calling (for example, fetch order status from a REST endpoint)
- [ ] Structured outputs mapped to Java records
- [ ] Resilience: timeouts, retries with backoff, circuit breaker, fallbacks
- [ ] Guardrails: prompt-injection checks, PII handling, output validation
- [ ] Evaluation: small golden question set and regression tests
- [ ] Observability: token usage, latency metrics, request tracing

## Architecture

```
Client
  |
  v
Spring Boot API --upload--> Kafka topic: documents.ingest
  |                              |
  |                              v
  |                       Ingestion consumer
  |                  (chunk -> embed -> store)
  |                              |
  |                              v
  +--question--> Retrieval --> PostgreSQL + pgvector
                    |
                    v
               LLM provider (streamed answer + citations)
```

## Tech stack

| Area | Choice |
|---|---|
| Language | Java 17 |
| Framework | Spring Boot, Spring AI or LangChain4j |
| Database | PostgreSQL with pgvector |
| Messaging | Apache Kafka |
| Testing | JUnit 5, Mockito, Testcontainers, WireMock |
| Packaging | Docker, Docker Compose |

## Getting started

### Prerequisites
- Java 17
- Docker and Docker Compose
- An API key for your LLM provider

### Run locally

```bash
# 1. Start PostgreSQL (pgvector) and Kafka
docker compose up -d

# 2. Set your API key
export LLM_API_KEY=your-key-here

# 3. Run the application
./mvnw spring-boot:run
```

## Design decisions

Add short notes here as you build. Interviewers like these.

- **Why pgvector instead of a separate vector database?** Reuses existing PostgreSQL operations and tooling.
- **Why Kafka for ingestion?** Decouples upload from slow chunking and embedding work, and allows retries and replay.
- **Chunking strategy:** _(decide and record: size, overlap, why)_
- **Failure handling:** _(retries, DLQ, idempotent consumers)_

## Roadmap

| Week | Milestone |
|---|---|
| 1 | Repo and README, first plain REST call to an LLM from Java |
| 2 | Embeddings stored and searched in pgvector |
| 3 | Kafka ingestion, retrieval, SSE streaming, tool calling, Docker setup |
| 4 | Evaluation set, guardrails, cost and latency metrics |

## Testing

```bash
./mvnw test
```

## License

MIT
