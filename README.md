# Insight Assistant – RAG Proof of Concept

Insight Assistant is a document-analysis prototype designed to ingest PDF and text files, retrieve relevant passages and answer questions with source-aware context. The recovered local implementation combines Chroma, OpenAI embeddings and chat completion, Streamlit, lightweight NLP analysis and MCP tools.

## Architecture recovered from the local mirror

```mermaid
flowchart LR
    A[PDF, text or Markdown files] --> B[Text extraction and overlapping chunks]
    B --> C[OpenAI embeddings]
    C --> D[Local Chroma collection]
    E[User question] --> F[Top-k semantic retrieval]
    D --> F
    F --> G[Context-bounded chat answer]
    F --> H[Keywords, sentiment, entities and statistics]
    G --> I[Streamlit interface]
    H --> I
    F --> J[MCP search and analysis tools]
```

## Recovered concepts

- PDF parsing with PyMuPDF and plain-text/Markdown ingestion
- 3,500-character overlapping chunks with deterministic document IDs
- `text-embedding-3-small` embeddings stored in a local Chroma collection
- top-k retrieval followed by `gpt-4o-mini` question answering
- YAKE keywords, VADER sentiment, spaCy entities and basic text statistics
- Streamlit upload, retrieval preview and answer interface
- MCP tools for document search, analysis and grounded answers
- a small illustrative FLAN-T5 LoRA fine-tuning script

## Publication status

The source history is not published on GitHub because GitHub push protection detected a committed API credential in the original history. Publishing that history or bypassing the warning would be unsafe.

Before the implementation can be released, the exposed credential must be revoked, the secret must be removed from every affected commit, dependencies must be pinned in a clean `requirements.txt`, and the rewritten history must be reviewed. This README documents the recovered design without exposing the credential-bearing source.

## Limitations

- No automated tests or measured retrieval-quality benchmark were present.
- Source citations rely on chunk text and filenames rather than a formal citation model.
- The Chroma configuration and ingestion behavior require validation against current library versions.
- The included LoRA example is illustrative and not an evaluation of the RAG pipeline.
