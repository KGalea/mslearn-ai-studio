# Notes: `tools-app.py`

**Exercise:** [Instructions/Exercises/04a-use-own-data.md](../../../../Instructions/Exercises/04a-use-own-data.md), *Use tools to ground responses* (Margie's Travel)

**Approach used in this lab:** call the model **directly** with the OpenAI SDK's **Responses API** and attach **built-in tools** per request: `file_search` over a vector store of PDF brochures, plus `web_search`. The model decides which tool (if any) to call, and the service runs the tool and returns grounded text. This is RAG without managing an index yourself.

**The other approach:** define a **Foundry agent** (`azure-ai-projects`) whose definition includes the same tools (`FileSearchTool`, `WebSearchTool`), or reach your knowledge through an **MCP tool**, for example a Foundry IQ / Azure AI Search knowledge base exposed as an MCP endpoint.

> 🎯 marks an item that maps to the **AI-103** skills outline ([study guide, skills measured as of April 16, 2026](https://learn.microsoft.com/credentials/certifications/resources/study-guides/ai-103)).

For configuration, `DefaultAzureCredential`/token auth and the `OpenAI` client, see [`../../../foundry-chat/python/chat-app/NOTES.md`](../../../foundry-chat/python/chat-app/NOTES.md) §1–3. The code is identical.
🎯 *Configure security… keyless credentials* · *Configure an application to connect to a Foundry project*

---

## 1. Create a vector store: `openai_client.vector_stores.create(name=...)`

| | |
|---|---|
| **Client / method** | `OpenAI.vector_stores.create` |
| **Key parameters** | `name="travel-brochures"` (display name). Optional parameters: `file_ids=[...]` (attach already-uploaded files), `expires_after={"anchor": "last_active_at", "days": N}` (auto-cleanup), `chunking_strategy` (via file attach). |
| **Returns** | A vector store object. Its `vector_store.id` (`vs_...`) is passed to the tool later. |
| **Why** | A vector store is a **managed index**. The service chunks each file, creates embeddings, and stores them for semantic and keyword retrieval, so you don't need to provision Azure AI Search or write embedding code. |
| **REST equivalent** | `POST {endpoint}/openai/v1/vector_stores` with body `{"name": "travel-brochures"}` |
| **Agent equivalent** | Same call, usually through `project.get_openai_client().vector_stores.create(...)`, which uses `{PROJECT_ENDPOINT}/openai/v1`. In production you'd more often point the agent at an **Azure AI Search index** (`AzureAISearchTool`) or a **Foundry IQ knowledge base via `MCPTool`** so the index is governed and reusable across apps. |

🎯 *Plan and manage → "Choose an appropriate **method for retrieval and indexing**"* and *"Choose the appropriate Foundry services for … grounding, **vector search** …"*
🎯 *Information extraction → "Ingest and index content, such as documents…"*

> ⚠️ **Cost and housekeeping:** the script creates a **new** vector store on every run and never deletes it. Delete stores after testing with `openai_client.vector_stores.delete(vector_store.id)` (REST: `DELETE /openai/v1/vector_stores/{id}`), or set `expires_after`. This ties to 🎯 *"Manage quotas, scaling, rate limits, and **cost footprints**"*.

---

## 2. Upload files: `vector_stores.file_batches.upload_and_poll(...)`

```python
file_streams = [open(f, "rb") for f in glob.glob("brochures/*.pdf")]
file_batch = openai_client.vector_stores.file_batches.upload_and_poll(
    vector_store_id=vector_store.id, files=file_streams)
print(file_batch.file_counts.completed)
```

| | |
|---|---|
| **Client / method** | `OpenAI.vector_stores.file_batches.upload_and_poll` (an SDK helper) |
| **Key parameters** | `vector_store_id` (target store), `files` (list of open binary file handles), optional `chunking_strategy` (`{"type": "static", "static": {"max_chunk_size_tokens": 800, "chunk_overlap_tokens": 400}}`) |
| **What it does** | (1) uploads each file (`purpose="assistants"`), (2) creates a **file batch** attaching them to the store, (3) **polls** until ingestion (parse → chunk → embed) finishes. |
| **Returns** | Batch object. `file_counts` has `completed`, `failed`, `in_progress` and `total`, so **check `failed`** in real code. |
| **Why** | Ingestion is asynchronous server-side. Polling makes the code wait until search is ready, so the first question doesn't hit an empty index. |
| **REST equivalent** | Three steps: `POST /openai/v1/files` (multipart, `purpose=assistants`) for each file → `POST /openai/v1/vector_stores/{id}/file_batches` with `{"file_ids": [...]}` → `GET /openai/v1/vector_stores/{id}/file_batches/{batch_id}` repeatedly until `status == "completed"`. |
| **Agent equivalent** | Identical upload. For a single file use `vector_stores.files.upload_and_poll(vector_store_id=..., file=...)`. With an MCP or Azure AI Search knowledge source, ingestion happens in the **search pipeline** (indexers, skillsets, OCR) instead. |

🎯 *Information extraction → "Configure **RAG ingestion flow**, including documents and using OCR"*
🎯 *Plan and manage → "Monitor **data ingestion quality**, search index health, and relevance performance"*. `file_counts.failed` is the simplest ingestion-quality signal.

---

## 3. Grounded response with tools: `responses.create(..., tools=[...])`

```python
response = openai_client.responses.create(
    model=model_deployment,
    instructions="You are a travel assistant ... use the provided travel brochures ... Search the web for general information ...",
    input=input_text,
    previous_response_id=last_response_id,
    tools=[
        {"type": "file_search", "vector_store_ids": [vector_store.id]},
        {"type": "web_search"},
    ],
)
print(response.output_text)
last_response_id = response.id
```

| Parameter | Purpose |
|---|---|
| `model` | Deployment name. |
| `instructions` | Defines the **role** and tells the model **when to use which tool** (brochures for Margie's Travel services, the web for current destination information). This routing guidance is prompt engineering. |
| `input` | User question. |
| `previous_response_id` | Chains turns, so the follow-up *"What hotels does Margie's Travel offer **there**?"* resolves "there" from the previous turn. |
| `tools[0]` `file_search` | Built-in retrieval over `vector_store_ids`. Optional settings: `max_num_results`, `ranking_options` (`score_threshold`), `filters` (metadata filters). |
| `tools[1]` `web_search` | Built-in web grounding (Bing-backed in Foundry). Results come back with `url_citation` annotations. |
| Optional | `tool_choice` (`"auto"` default, `"required"`, or force a specific tool), `include=["file_search_call.results"]` to return the retrieved chunks for inspection |
| Result | `response.output` is a list of items such as `file_search_call`, `web_search_call` and `message`. The message's `content[].annotations` holds `file_citation` / `url_citation` entries, and `output_text` is the plain text. |

| | |
|---|---|
| **Why** | **Tool-augmented generation**: the model plans whether to retrieve, the service executes the tools **server-side** (no tool-call loop in your code), and the answer is grounded in your documents or live web data, with citations. |
| **REST equivalent** | `POST {endpoint}/openai/v1/responses` with body `{"model": "...", "instructions": "...", "input": "...", "previous_response_id": "...", "tools": [{"type": "file_search", "vector_store_ids": ["vs_..."]}, {"type": "web_search"}]}` |
| **Agent equivalent** | Move the tools into the definition, `PromptAgentDefinition(model=..., instructions=..., tools=[FileSearchTool(vector_store_ids=[vs.id]), WebSearchTool()])`, then `openai.responses.create(conversation=conv.id, input=..., extra_body={"agent_reference": {"name": agent.name, "type": "agent_reference"}})`. See below. |

🎯 *Build generative applications → "Implement **retrieval-augmented generation (RAG)** in an application"*
🎯 *Build generative applications → "Design workflows, **tool-augmented flows**, and multistep reasoning pipelines"*
🎯 *Build agents → "Build agents that integrate **retrieval**, function-calling, and **conversation memory**"* (file_search + previous_response_id)
🎯 *Build agents → "Integrate agent tools, including APIs, **knowledge stores, search**…"*
🎯 *Information extraction → "Connect retrieval pipelines directly to workflows and agent tools"*
🎯 *Plan and manage → "Monitor model performance, drift, safety events, and **grounding quality**"*. Inspect annotations and `include=["file_search_call.results"]` to verify answers are actually grounded.
🎯 *Build generative applications → "Evaluate models and apps, including **detecting fabrications**, relevance…"*. Groundedness evaluators compare `output_text` with the retrieved chunks.

### Function tools vs built-in tools vs MCP

| Tool kind | Who executes it | Your code's job |
|---|---|---|
| Built-in (`file_search`, `web_search`, `code_interpreter`), used in this lab | Foundry / OpenAI service | Nothing; results arrive in one call |
| `function` tool (your JSON schema) | **Your app** | Read `function_call` items, run the function, send `function_call_output` back in the next `responses.create` |
| `mcp` tool (`{"type": "mcp", "server_label": ..., "server_url": ...}`) | The **remote MCP server**, called by the service | Optionally approve the call (`mcp_approval_request` → `mcp_approval_response`) |

The Responses API accepts an MCP tool **directly** too, with no agent needed:
`tools=[{"type": "mcp", "server_label": "kb", "server_url": "https://.../mcp", "require_approval": "never"}]`.

🎯 *Build agents → "Define agent roles, goals, conversation-tracking approach, and **tool schemas**"*
🎯 *Build agents → "Build autonomous or semiautonomous workflows with safeguards and **approval flow controls**"* (MCP `require_approval`)

---

## Side by side: this lab as an agent (built-in tools, or MCP)

```python
from azure.ai.projects import AIProjectClient
from azure.ai.projects.models import PromptAgentDefinition, FileSearchTool, WebSearchTool, MCPTool
from azure.identity import DefaultAzureCredential

with AIProjectClient(endpoint=PROJECT_ENDPOINT, credential=DefaultAzureCredential()) as project:
    openai = project.get_openai_client()

    vs = openai.vector_stores.create(name="travel-brochures")
    # ... upload_and_poll exactly as in the lab ...

    agent = project.agents.create_version(
        agent_name="margies-travel-agent",
        definition=PromptAgentDefinition(
            model=MODEL_DEPLOYMENT,
            instructions="You are a travel assistant for Margie's Travel ...",
            tools=[
                FileSearchTool(vector_store_ids=[vs.id]),
                WebSearchTool(),
                # OR replace FileSearchTool with a governed knowledge base over MCP:
                # MCPTool(server_label="knowledge-base",
                #         server_url=f"{SEARCH_ENDPOINT}/knowledgebases/{KB}/mcp?api-version=...",
                #         allowed_tools=["knowledge_base_retrieve"],
                #         require_approval="never",
                #         project_connection_id=SEARCH_CONNECTION),
            ],
        ),
    )

    conversation = openai.conversations.create()
    response = openai.responses.create(
        conversation=conversation.id,
        input="What hotels does Margie's Travel offer in San Francisco?",
        extra_body={"agent_reference": {"name": agent.name, "type": "agent_reference"}},
    )
    print(response.output_text)

    project.agents.delete_version(agent_name=agent.name, agent_version=agent.version)
    openai.vector_stores.delete(vs.id)
```

| Concern | Direct Responses + tools (this lab) | Agent + built-in or MCP tools |
|---|---|---|
| Tool config | Sent with **every** request | Stored once in a **versioned** agent definition |
| Knowledge source | Ad-hoc vector store created by the script | Same store, or **Azure AI Search / Foundry IQ** via `AzureAISearchTool` or `MCPTool` (shared, governed, refreshed by indexers) |
| Conversation memory | `previous_response_id` | `conversations` (durable, service-managed) |
| Tool access control | Whatever the request includes | `allowed_tools`, `require_approval`, **project connections** hold credentials |
| Observability | Your own logging | Agent traces in Foundry (tool calls, latency, tokens) via Application Insights |
| Reuse | Single script | Same agent callable from apps, other agents, or a multi-agent workflow |

🎯 *Plan and manage → "Choose appropriate memory, **tool, and knowledge integration services** for agent solutions"*
🎯 *Implement responsible AI → "Govern agent behavior with oversight modes, constraints, and **tool-access controls**"*
🎯 *Implement responsible AI → "Implement auditing through **trace logging, provenance metadata**…"*. Citations (`file_citation`/`url_citation`) are provenance, and agent traces are the audit log.
🎯 *Build agents → "Integrate **monitoring** into deployed agents, evaluate agent behavior…"*

---

## AI-103 mapping summary

| Lab element | AI-103 skill |
|---|---|
| Token auth + `.env` | Keyless credentials; connect an app to a Foundry project |
| `vector_stores.create` | Choose a method for retrieval and indexing; vector search for grounding |
| `file_batches.upload_and_poll` | Ingest and index content; configure RAG ingestion flow; monitor ingestion quality |
| `file_search` tool | **Implement RAG**; connect retrieval pipelines to agent tools |
| `web_search` tool | Integrate agent tools (search) |
| `instructions` routing between tools | Define agent roles, goals, and tool schemas; prompt engineering |
| `previous_response_id` | Conversation memory / conversation-tracking approach |
| Citations / `include` file search results | Grounding quality; detecting fabrications; provenance |
| Undeleted vector stores | Cost footprints |
| Agent + MCP alternative | Tool, memory and knowledge integration services; tool-access controls and approval flows |

## References

- [File search tool for agents](https://learn.microsoft.com/azure/foundry/agents/how-to/tools/file-search)
- [Web search tool](https://learn.microsoft.com/azure/foundry/agents/how-to/tools/web-search)
- [Connect agents to MCP servers](https://learn.microsoft.com/azure/foundry/agents/how-to/tools/model-context-protocol)
- [Connect a Foundry IQ knowledge base to an agent](https://learn.microsoft.com/azure/foundry/agents/how-to/foundry-iq-connect)
- [Use the Azure OpenAI Responses API](https://learn.microsoft.com/azure/foundry/openai/how-to/responses)
- [AI-103 study guide](https://learn.microsoft.com/credentials/certifications/resources/study-guides/ai-103)
