# Architecture

## Approach: Retrieval-Augmented Generation (RAG)

The chatbot does not train or fine-tune a language model. It combines an existing LLM with a curated knowledge base of documents related to Lee Kuan Yew.

When a user submits a question:

1. The system searches the knowledge base for the most semantically relevant passages.
2. Those passages are given to the LLM as additional context.
3. The LLM generates a response using that context, guided by a custom system prompt.

This helps the chatbot answer from documented material rather than relying entirely on the model's pre-existing knowledge.

## Persona Layer

A customized system prompt ([../prompts/system-prompt.md](../prompts/system-prompt.md)) instructs the model to:

- Simulate Lee Kuan Yew's direct, pragmatic, and analytical communication style.
- Respond in the first person for historical events he personally experienced.
- Avoid fabricated memories, opinions, or quotations.
- Label answers about post-lifetime events as hypothetical interpretations.
- Add a short source note when relevant.

It is a historical persona simulation, not an authentic representation of Lee Kuan Yew.

## Components

| Component | Tool | Role |
|---|---|---|
| LLM | Qwen3 4B | Generates conversational responses from the question, retrieved passages, and persona instructions |
| Embedding model | nomic-embed-text | Converts document passages and user queries into vectors for semantic similarity search |
| Runtime | Ollama | Runs the LLM and embedding model locally, with no external API calls |
| RAG platform | AnythingLLM | Manages the workspace, document ingestion, retrieval, and model integration |
| Vector database | LanceDB | Stores embeddings and performs similarity-based retrieval |

## Pipeline

```
Document Ingestion → Text Extraction and Chunking → Embedding Generation
→ Vector Storage → Semantic Retrieval → LLM Response Generation
```

1. **Document ingestion:** The six PDFs are uploaded to the AnythingLLM workspace.
2. **Text extraction and chunking:** The platform extracts text and splits it into smaller passages for efficient retrieval.
3. **Embedding generation:** `nomic-embed-text` converts each passage into a vector that captures its semantic meaning.
4. **Vector storage:** Embeddings are stored in LanceDB for similarity search.
5. **Semantic retrieval:** The user's question is embedded and compared against stored vectors to find the most relevant passages.
6. **Response generation:** The retrieved passages, the question, and the system prompt are passed to Qwen3 4B via Ollama, which generates a response in persona using the retrieved text as its primary reference.

## Query Flow

```
User Question
   → AnythingLLM Retrieval
   → LanceDB
   → Relevant Document Passages
   → Qwen3 4B (Ollama) + System Prompt
   → Generated Response
```

## Why Local?

Running locally avoids dependence on external model APIs: usage quotas, rate limits, and per-token costs. This allows repeated prompt experimentation and testing without consuming a paid API balance.

**Trade-offs:**

- Inference depends on local hardware. On a 16 GB RAM machine with integrated graphics (no dedicated GPU), responses can be slow.
- A 4B-parameter model has a limited context window and weaker instruction-following than larger models, which affects persona consistency and citation faithfulness.
