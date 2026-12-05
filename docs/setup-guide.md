# Setup Guide

Tested on a machine with 16 GB RAM and integrated graphics (no dedicated GPU).

## 1. Install Ollama

1. Download and install Ollama from https://ollama.com/download.
2. Verify the installation:
   ```bash
   ollama --version
   ```

## 2. Pull the Models

```bash
ollama pull qwen3:4b
ollama pull nomic-embed-text
```

Confirm both are available:

```bash
ollama list
```

Ollama serves its API at `http://127.0.0.1:11434` by default.

## 3. Install AnythingLLM

Download AnythingLLM Desktop from https://anythingllm.com/desktop and install it.

## 4. Configure AnythingLLM

In **Settings**, configure the following:

| Setting | Value |
|---|---|
| LLM Provider | Ollama |
| Ollama Base URL | `http://127.0.0.1:11434` |
| Chat Model | `qwen3:4b` |
| Embedding Provider | Ollama |
| Embedding Model | `nomic-embed-text` |
| Vector Database | LanceDB (default, built-in) |

Add your chunk size, chunk overlap, context window, and Top-N / similarity threshold settings here, and see `screenshots/anythingllm-configuration.png`.

## 5. Create the Workspace and Ingest Documents

1. Create a new workspace, e.g. `Lee Kuan Yew`.
2. Upload the six PDFs listed in [data-sources.md](data-sources.md).
3. Move them into the workspace and click **Save and Embed**.
4. Wait for embedding to finish.

## 6. Add the System Prompt

1. Open the workspace settings, then **Chat Settings**.
2. Paste the full contents of [../prompts/system-prompt.md](../prompts/system-prompt.md) into **System Prompt**.
3. Save.

## 7. Test

Ask a few questions, such as:

- "Why did Singapore separate from Malaysia?"
- "What makes a good leader?"

Expect first-person, direct answers. Check the **Citations** panel under each answer to confirm which document passages were retrieved.

## Troubleshooting

- **Slow responses:** Expected on CPU or integrated graphics. Close other applications, or try a smaller model.
- **AnythingLLM cannot connect to Ollama:** Make sure Ollama is running and the base URL is correct.
- **Third-person or academic-style answers:** Check that the system prompt was saved to the correct workspace.
