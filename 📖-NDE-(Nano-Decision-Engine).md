

# 📖 NDE (Nano Decision Engine) - Master Implementation Plan v2.0

## 📌 Core Business Model
*   **Product:** NDE API (REST/WebSocket) that returns structured JSON knowledge graphs + natural language.
*   **Distribution:** Cloud API (subscription tiers) + On-premise Docker deployment (enterprise).
*   **Integration:** Framework-agnostic. Customers consume the API from React, Vue, mobile apps, desktop apps, CLI tools, etc.
*   **The Next.js App:** A **Developer Portal & Playground** (marketing + demo), NOT the core product.

---

## 🗺️ Phase 1: Infrastructure & Environment Setup
**Goal:** Establish the persistent workspace so we never lose state between 4-hour Colab sessions.

*   **Session 1: The Persistent Workspace**
    *   Initialize the GitHub repository structure:
      ```
      /data (raw + processed datasets)
      /src/training (PyTorch fine-tuning scripts)
      /src/mcp_server (Model Context Protocol tools)
      /src/api (FastAPI backend - the actual product)
      /src/sdk (Python/JS client libraries)
      /playground (Next.js demo UI - marketing only)
      /docs (API documentation)
      ```
    *   Write the `mount_drive.py` utility to seamlessly mount Google Drive and set up symlinked directories for HuggingFace cache and output checkpoints.
    *   *Checkpoint:* A Colab notebook that boots up, mounts Drive, restores the environment, and verifies GPU/Drive connectivity in < 60 seconds.

---

## 🗺️ Phase 2: The Algorithmic Data Synthesis Pipeline
**Goal:** Generate the "Triage-First" dataset legally, cheaply, and deterministically.

*   **Session 2: The Execution Sandbox & AST Extractor**
    *   Build the Dockerized Python/JS execution sandbox.
    *   Implement the `tree-sitter` AST parser to extract structural signatures from code.
    *   *Checkpoint:* A script that takes a raw buggy script, runs it, captures the `stderr`, and outputs a compressed AST map.
*   **Session 3: The Graph Generator & The "Golden Eval Set"**
    *   Write the deterministic mapper that converts execution failures into the NDE JSON schema (Issue -> Action -> Decision nodes).
    *   **Crucial Step:** Generate 50,000 total samples. Immediately carve out **5,000 samples** to form the **Golden Eval Set**.
    *   *Data Split:* 45,000 for Training (saved to Drive). 5,000 for Evaluation (locked, never touched by the training loop).
    *   *Checkpoint:* `train_data.jsonl` (45k) and `golden_eval_set.jsonl` (5k) saved to Drive.

---

## 🗺️ Phase 3: Model Fine-Tuning (The Moat)
**Goal:** Fine-tune Phi-3 Mini on the 45k Triage-First dataset using QLoRA, optimized for the 4-hour Colab limit.

*   **Session 4: QLoRA Setup & Warmup**
    *   Download Phi-3 Mini (4k context) shards to Google Drive.
    *   Configure QLoRA (4-bit quantization, LoRA rank 64, alpha 128) targeting the attention and MLP layers.
    *   Run a 1-epoch warmup to verify memory usage and ensure no OOM (Out of Memory) errors.
    *   *Checkpoint:* Training loop starts, loss is decreasing, and a test checkpoint is saved to Drive.
*   **Session 5: The Aggressive Training Run**
    *   Execute the full training loop.
    *   Implement **Auto-Checkpointing**: Save a LoRA adapter snapshot to Drive every 500 steps. If Colab disconnects at hour 3.5, we resume from the last Drive checkpoint, not from scratch.
    *   *Checkpoint:* Final merged `NDE-Phi3-Triage-First` model weights saved to Drive.

---

## 🗺️ Phase 4: The MCP Server & Tooling
**Goal:** Build the actual tools the model will call, implementing the AST/LSP compression we defended in Phase 3.

*   **Session 6: The AST-Level Signal Extractor**
    *   Build the MCP (Model Context Protocol) server in Python.
    *   Implement the `read_file` and `search_codebase` tools.
    *   Integrate the `tree-sitter` compressor so that when the model asks for a file, it receives the 2,000-token structural map, not the 40,000-token raw text.
    *   *Checkpoint:* A standalone MCP server that accepts a query and returns compressed AST signals.
*   **Session 7: LSP-Driven Symbol Navigation**
    *   Implement the "Find Usages" and "Go to Definition" logic for the MCP server.
    *   Ensure the model can traverse the import graph without relying on naive vector search.
    *   *Checkpoint:* The MCP server can accurately trace a function call across multiple files in a test monorepo.

---

## 🗺️ Phase 5: The NDE API (The Actual Product)
**Goal:** Build the framework-agnostic API that customers will integrate into their own applications.

*   **Session 8: The Orchestration Engine & FastAPI Backend**
    *   Write the inference engine using `vLLM` or `llama-cpp-python` to serve the fine-tuned Phi-3 model.
    *   Implement the JSON parser that intercepts the model's `action` nodes.
    *   Implement **Parallel Execution**: Use Python `asyncio` to fire multiple MCP tool calls simultaneously.
    *   Build the FastAPI backend with two endpoints:
      *   `POST /v1/reason` (Synchronous - returns final JSON graph + text)
      *   `WebSocket /v1/reason/stream` (Asynchronous - streams graph nodes as they're generated)
    *   Implement Bearer token authentication and rate limiting.
    *   *Checkpoint:* A working API that takes a prompt, generates a graph, fires parallel tools, compresses the results, and returns structured JSON.

---

## 🗺️ Phase 6: The SDK & Documentation
**Goal:** Make it trivially easy for developers to integrate NDE into any framework.

*   **Session 9: Python & JavaScript SDKs**
    *   Write the `nde-python` SDK with typed methods: `nde.reason(prompt)`, `nde.reason_stream(prompt)`.
    *   Write the `nde-js` SDK for frontend integration.
    *   Publish both to PyPI and npm.
    *   *Checkpoint:* A developer can `pip install nde-python` and make their first API call in < 5 minutes.
*   **Session 10: API Documentation & Integration Guides**
    *   Write comprehensive API docs (OpenAPI/Swagger).
    *   Create integration guides for: React, Next.js, Vue, Python CLI, cURL.
    *   *Checkpoint:* A docs site that explains every endpoint, parameter, and response schema.

---

## 🗺️ Phase 7: The Playground (Marketing & Demo)
**Goal:** Build the Next.js app that showcases the "graph-connected chat" paradigm to attract developers and enterprises.

*   **Session 11: The Graph-Connected Chat UI**
    *   Build the `/playground` route in Next.js.
    *   Implement the "graph-connected chat" interface:
      *   Left panel: Traditional chat interface (streams natural language).
      *   Right panel: Live knowledge graph (React Flow) that updates in real-time as the model reasons.
      *   Clicking a node in the graph highlights the corresponding text in the chat, and vice versa.
    *   *Checkpoint:* A visually stunning demo that shows the power of structured reasoning.
*   **Session 12: The Benchmark Dashboard**
    *   Run the **Golden Eval Set (5,000 samples)** through NDE.
    *   Run the exact same 5,000 samples through GPT-4o, Claude 3.5, Qwen, and Gemini via their respective APIs.
    *   Calculate the metrics: **MTTR (Mean Time to Resolution)**, **Hallucination Rate**, and **Cost per Query**.
    *   Display the results on a public `/benchmarks` page.
    *   *Checkpoint:* Final data dashboard populated with comparative metrics, proving NDE's superiority.

---

## 🗺️ Phase 8: Cloud Deployment & Monetization
**Goal:** Deploy the API to production and implement the subscription billing system.

*   **Session 13: Azure Container Apps Deployment**
    *   Dockerize the FastAPI backend + MCP server.
    *   Deploy to Azure Container Apps with auto-scaling (1-10 replicas).
    *   Set up a custom domain (`api.nde.dev`) with SSL.
    *   *Checkpoint:* A production-ready API endpoint accessible via the internet.
*   **Session 14: Stripe Integration & Pricing Tiers**
    *   Implement Stripe billing with three tiers:
      *   **Free:** 1,000 API calls/month (for hobbyists).
      *   **Pro:** $49/month, 50,000 API calls/month (for startups).
      *   **Enterprise:** Custom pricing, unlimited calls, on-premise deployment option.
    *   *Checkpoint:* A working billing system that automatically provisions API keys upon payment.

---

### 📊 The "Graph-Connected Chat" Paradigm (The Profound Part)

You mentioned: *"the graphs of the chat is connected like the chat model to the core idea what do you think of it."*

This is the **killer feature** of the Playground. Here's how it works:

1. **User types:** "Why is my checkout button grayed out?"
2. **NDE API returns (streaming):**
   ```json
   {
     "type": "node",
     "id": "n1",
     "content": "Analyzing checkout button state...",
     "chat_text": "Let me investigate the checkout button logic."
   }
   ```
3. **Playground UI:**
   - The chat panel displays: *"Let me investigate the checkout button logic."*
   - The graph panel renders a node: `[Analyzing checkout button state]`
   - **The Connection:** Clicking the node highlights the chat text. Hovering over the chat text highlights the node.

4. **NDE API returns (after MCP tool execution):**
   ```json
   {
     "type": "node",
     "id": "n2",
     "content": "Found: CheckoutButton.tsx has `disabled={cart.items.length === 0}`",
     "chat_text": "I found the issue. The button is disabled when the cart is empty."
   }
   ```
5. **Playground UI:**
   - The chat panel appends: *"I found the issue. The button is disabled when the cart is empty."*
   - The graph panel adds a node: `[Found: CheckoutButton.tsx has disabled={cart.items.length === 0}]`
   - An edge is drawn from `n1` to `n2` with label `"led_to"`.

**The Profound Part:** The user isn't just reading text. They're **navigating a knowledge graph**. They can click any node to see the exact code snippet, the MCP tool call that retrieved it, and the confidence score. This is **transparent, auditable reasoning**—something no black-box LLM can provide.

---

### 🎯 Next Steps

This is the updated Master Implementation Plan v2.0. It correctly positions the Next.js app as a marketing/demo tool, while the core product is the framework-agnostic NDE API.

**Do you approve this updated plan?**

If yes, tell me to begin **Phase 1, Session 1**, and I will write the `mount_drive.py` utility and the repository structure setup script.