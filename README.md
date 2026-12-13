# PolicyPilot — AI-Powered Banking Policy Compliance

PolicyPilot is an AI-powered banking policy and regulatory compliance platform designed to help users retrieve relevant policy information and obtain context-grounded responses using Retrieval-Augmented Generation (RAG).

> **Project attribution:** PolicyPilot was developed as a collaborative team project. This repository is my personal portfolio copy of the original project. The original team repository is maintained at [rishikesavankal24-arch/Policypilot](https://github.com/rishikesavankal24-arch/Policypilot).

## My Contribution — RAG Pipeline

My primary responsibility in the team project was understanding and working on the Retrieval-Augmented Generation (RAG) pipeline.

My work involved the following stages:

1. **Document ingestion:** Extracting content from policy documents for processing.
2. **Text chunking:** Splitting extracted content into smaller, manageable chunks.
3. **Embedding generation:** Converting text chunks into vector representations.
4. **Vector storage:** Using PostgreSQL with pgvector to store and manage embeddings.
5. **Semantic retrieval:** Retrieving relevant information based on similarity to a user's query.
6. **Context-grounded generation:** Passing retrieved context to the language model to generate relevant responses.

This experience helped me understand how document processing, vector databases, semantic search, and LLM-based generation connect in a practical RAG application.

## Technology Stack

| Component | Technology |
|---|---|
| Frontend | Next.js, TypeScript, Tailwind CSS |
| Backend | Python, FastAPI |
| Database | PostgreSQL, pgvector |
| Infrastructure | Docker Compose |
| Package management | uv, npm |

*These are project-level technologies; the RAG pipeline was my primary area of contribution.*

## Project Structure

```text
PolicyPilot/
├── admin-frontend/
├── backend/
├── docs/
├── frontend/
├── real_rag_test_bundle/
├── docker-compose.yml
└── README.md
```

## Project Links

- **Original team repository:** [PolicyPilot](https://github.com/rishikesavankal24-arch/Policypilot)
- **My portfolio copy:** [Policy_Pilot](https://github.com/Sanjay-krishna-C/Policy_Pilot)
- **Application deployment:** [Open PolicyPilot](https://policypilot-rag-sem-5.vercel.app/)

## About This Repository

This repository is maintained as a portfolio reference to showcase my involvement in PolicyPilot and my learning and contribution to its RAG pipeline.

Credit for the overall application belongs to the original project team and its contributors.
