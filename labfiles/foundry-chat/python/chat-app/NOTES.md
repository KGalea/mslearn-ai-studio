# Notes: `chat-app.py` and `chat-async.py`

**Exercise:** [Instructions/Exercises/03-foundry-sdk.md](../../../../Instructions/Exercises/03-foundry-sdk.md), *Create a generative AI chat app*

**Approach used in this lab:** call a deployed model **directly** through the OpenAI Python SDK, which points at the Foundry resource's Azure OpenAI **v1** endpoint (`https://<resource>.openai.azure.com/openai/v1/`). The code creates no agent and uses no tools. The app manages the conversation itself.

**The other approach:** host the same behaviour as a **Foundry agent** with `azure-ai-projects` (`AIProjectClient`). The agent definition (model + instructions + tools) is stored server-side and versioned. Its conversations are tracked by the service, and capabilities are added as tools: built-in tools such as file search or web search, or an **MCP tool** that points at a remote MCP server.

> 🎯 marks an item that maps to the **AI-103** skills outline ([study guide, skills measured as of April 16, 2026](https://learn.microsoft.com/credentials/certifications/resources/study-guides/ai-103)). The skill area is quoted after the flag.

---

## 1. Configuration: `load_dotenv()` / `os.getenv(...)`

| | |
|---|---|
| **Library** | `python-dotenv` |
| **Key values** | `AZURE_OPENAI_ENDPOINT` (the **Azure OpenAI endpoint**, *not* the project endpoint), `MODEL_DEPLOYMENT` (the **deployment name**, which can differ from the model name) |
| **Why** | Keeps the endpoint and deployment name out of the code. No key is stored because auth is keyless (see §2). |
| **Agent equivalent** | You need the **project endpoint** instead (`https://<resource>.services.ai.azure.com/api/projects/<project>`). The model deployment name goes into the agent definition rather than every request. |

🎯 *Plan and manage → Set up AI solutions in Foundry → "Configure an application to connect to a Foundry project"* (also listed under *Build generative applications*).

---

## 2. Authentication: `DefaultAzureCredential` + `get_bearer_token_provider`

```python
token_provider = get_bearer_token_provider(DefaultAzureCredential(), "https://ai.azure.com/.default")
```

| | |
|---|---|
| **Library** | `azure-identity` (`azure.identity`; the async version in `chat-async.py` is `azure.identity.aio`) |
| **`DefaultAzureCredential()`** | Tries a chain of credential sources in order: environment variables, workload identity, **managed identity**, Azure CLI (`az login`), azd, VS Code, and so on. Locally it uses your `az login` session. In Azure it uses the app's managed identity, so the code doesn't change. |
| **`get_bearer_token_provider(credential, scope)`** | Returns a *callable* that fetches and refreshes a Microsoft Entra ID access token for the given **scope**. |
| **`scope="https://ai.azure.com/.default"`** | The token audience for Foundry. Older docs use `https://cognitiveservices.azure.com/.default`, which is still accepted by the Azure OpenAI endpoint. |
| **Why** | **Keyless** auth: no API key to leak or rotate, and access is controlled by RBAC. The signed-in identity needs a role such as *Azure AI User* or *Cognitive Services OpenAI User* on the resource. |
| **REST equivalent** | `az account get-access-token --resource https://ai.azure.com --query accessToken -o tsv` → send `Authorization: Bearer <token>`. (Key-based alternative: `api-key: <key>` header.) |
| **Agent equivalent** | `AIProjectClient(endpoint=PROJECT_ENDPOINT, credential=DefaultAzureCredential())`. You pass the credential object itself, and the SDK handles scopes. An **MCP tool** that needs auth gets it from a **project connection** (`project_connection_id=`), so secrets for the MCP server live in Foundry rather than in your app. |

🎯 *Manage, monitor, and secure AI systems → "Configure security, including managed identity, private networking, **keyless credentials**, and role policies"*

---

## 3. Client: `OpenAI(base_url=..., api_key=token_provider)`

| | |
|---|---|
| **Library** | `openai` (the standard OpenAI SDK, **not** the legacy `AzureOpenAI` class) |
| **`base_url`** | The Azure OpenAI v1 endpoint. Because it's the **v1** API, no `api-version` query parameter is required. |
| **`api_key`** | Here this is the **token provider callable**, not a key string. The SDK calls it before each request to get a fresh bearer token. |
| **Why** | The v1 endpoint is OpenAI-compatible, so the same SDK and code work against OpenAI, Azure OpenAI, and other Foundry Models that support the v1 API (for example, DeepSeek or Grok via chat completions). |
| **REST equivalent** | There is no client object. Every call is an HTTPS request to `{endpoint}/openai/v1/...` with the auth header from §2. |
| **Agent equivalent** | `project.get_openai_client()` returns a pre-configured `OpenAI` client that is already pointed at the project and authenticated. `project.get_openai_client(agent_name=...)` also binds it to a specific agent. |

🎯 *Build generative applications → "Deploy and consume LLMs…" and "Integrate generative workflows into applications by using **Foundry SDKs** and connectors"*

---

## 4. ChatCompletions API: `openai_client.chat.completions.create(...)` *(first step of the exercise)*

The final `chat-app.py` uses the Responses API, but the exercise starts with this:

```python
completion = openai_client.chat.completions.create(
    model=model_deployment,
    messages=[{"role": "system", "content": "..."}, {"role": "user", "content": input_text}],
)
print(completion.choices[0].message.content)
```

| Parameter | Purpose |
|---|---|
| `model` | The **deployment name**, not the base model name. |
| `messages` | The complete conversation as a list of `{role, content}`. The **system** message sets behaviour and the **user** message carries the prompt. The API is **stateless**: to keep context you must resend all prior messages yourself. |
| Result | `completion.choices[0].message.content` |

| | |
|---|---|
| **Why** | A widely supported, model-agnostic API, and the most portable option. |
| **REST equivalent** | `POST {endpoint}/openai/v1/chat/completions` with body `{"model": "...", "messages": [...]}` |
| **Agent equivalent** | Not applicable. Agents run on the Responses API. The system message corresponds to the agent's `instructions`. |

🎯 *Optimize and operationalize → "Tune generation behavior, such as prompt engineering and adjusting model parameters"*. The system prompt is the prompt-engineering lever, and `temperature`, `top_p` and `max_tokens` are optional parameters here.

---

## 5. Responses API: `openai_client.responses.create(...)`

```python
response = openai_client.responses.create(
    model=model_deployment,
    instructions="You are a helpful AI assistant ...",
    input=input_text,
    previous_response_id=last_response_id,   # added in "Add conversation tracking"
    stream=True,                             # added in "Implement streaming responses"
)
```

| Parameter | Purpose |
|---|---|
| `model` | Deployment name. |
| `instructions` | System-level guidance, which replaces the `system` message. It applies to this request only and is **not** carried forward by `previous_response_id`, so the code resends it each turn. |
| `input` | The user prompt, given as a string or a list of input items (text, images, files, tool results). |
| `previous_response_id` | **Server-side conversation chaining.** The service looks up the earlier response and includes its context, so the app sends only the new turn. It's `None` on the first turn. |
| `stream` | `True` returns an iterator of server-sent events instead of one final object (see §6). |
| Result | `response.output_text` (convenience concatenation of text output), `response.id` (store it for the next turn) |

| | |
|---|---|
| **Why** | This is the newer, recommended API for Azure OpenAI. It has simpler syntax, built-in state (`previous_response_id`), and native **tool** support (used in the *tools-app* lab). Stored responses are retained for 30 days by default and can be retrieved or deleted. |
| **REST equivalent** | `POST {endpoint}/openai/v1/responses` with body `{"model": "...", "instructions": "...", "input": "...", "previous_response_id": "resp_..."}`. Also `GET /openai/v1/responses/{id}` and `DELETE /openai/v1/responses/{id}`. |
| **Agent equivalent** | `instructions` and `model` move into the agent definition: `project.agents.create_version(agent_name=..., definition=PromptAgentDefinition(model=..., instructions=..., tools=[...]))`. At run time you call `openai.responses.create(input=..., conversation=conversation.id, extra_body={"agent_reference": {"name": agent.name, "type": "agent_reference"}})`, or omit `agent_reference` when the client was created with `get_openai_client(agent_name=...)`. |

🎯 *Build agents → "Define agent roles, goals, **conversation-tracking approach**, and tool schemas"*. Choosing `previous_response_id` (app holds the ID) over a manual message history (ChatCompletions) or a service-managed **Conversation** object (agents) is exactly this design decision.

### Conversation tracking compared

| Approach | Who holds state | How |
|---|---|---|
| ChatCompletions | Your app | Resend the full `messages` list every turn |
| Responses API (this lab) | Service, keyed by response ID | `previous_response_id=last_response_id` |
| Foundry agent | Service, as a durable Conversation | `conversation = openai.conversations.create()` then `responses.create(conversation=conversation.id, ...)` |

---

## 6. Streaming: `stream=True` and iterating events

```python
for event in stream:
    if event.type == "response.output_text.delta":
        print(event.delta, end="")
    elif event.type == "response.completed":
        last_response_id = event.response.id
```

| Event | Meaning |
|---|---|
| `response.output_text.delta` | A chunk of generated text in `event.delta`. Print it as it arrives. |
| `response.completed` | The final event. `event.response` is the full response object, so the **ID for chaining comes from here**, because no single return value is available when streaming. |
| Others you can handle | `response.created`, `response.output_item.done` (useful for reading tool calls and citation annotations), and error events |

| | |
|---|---|
| **Why** | Shows text immediately instead of waiting for long completions, which improves perceived latency. |
| **REST equivalent** | Same `POST /openai/v1/responses` with `"stream": true`. The response is `text/event-stream` (SSE), with `event:` and `data:` lines for each event. |
| **Agent equivalent** | Identical: `openai.responses.create(stream=True, conversation=..., ...)` emits the same event types, plus tool-related items such as `mcp_call` and `file_search_call`. |

🎯 *Optimize and operationalize → "Set up observability by implementing tracing, token analytics, safety signals, and **latency breakdowns**"*. Streaming is the primary way to reduce time-to-first-token. `response.usage` on the completed event gives token counts for analytics.

---

## 7. Async: `AsyncOpenAI` + `azure.identity.aio` (`chat-async.py`)

| | |
|---|---|
| **Classes** | `openai.AsyncOpenAI`, plus `azure.identity.aio.DefaultAzureCredential` and `get_bearer_token_provider`. These are the async credential types. Mixing in the sync ones will fail. |
| **Call** | `response = await async_client.responses.create(...)` takes the same parameters as §5. |
| **Cleanup** | `await credential.close()` (as in the exercise) and also `await async_client.close()` (added here). Both release HTTP sessions. The async credential uses `aiohttp`, which is why it's listed in `requirements.txt`. |
| **Why** | The event loop isn't blocked while waiting on the model. This is useful in web servers (FastAPI and similar) or when running several model or agent calls concurrently with `asyncio.gather`. |
| **REST equivalent** | Any async HTTP client (`httpx.AsyncClient`, `aiohttp`) calling the same endpoints. |
| **Agent equivalent** | `azure.ai.projects.aio.AIProjectClient` with `azure.identity.aio.DefaultAzureCredential`, then `await project.get_openai_client()` and so on. Concurrency matters most when orchestrating multiple agents. |

🎯 *Optimize and operationalize → "Orchestrate multiple models, flows, or hybrid LLM and rules engines"* and *Build agents → "Implement orchestrated multi-agent solutions"*. Async is the building block for running these in parallel.

---

## Side by side: this lab as an agent with an MCP tool

```python
from azure.ai.projects import AIProjectClient
from azure.ai.projects.models import PromptAgentDefinition, MCPTool
from azure.identity import DefaultAzureCredential

with AIProjectClient(endpoint=PROJECT_ENDPOINT, credential=DefaultAzureCredential()) as project:
    agent = project.agents.create_version(
        agent_name="chat-agent",
        definition=PromptAgentDefinition(
            model=MODEL_DEPLOYMENT,
            instructions="You are a helpful AI assistant that answers questions and provides information.",
            # Optional: give the agent external capabilities through a remote MCP server
            tools=[MCPTool(server_label="docs", server_url="https://learn.microsoft.com/api/mcp",
                           require_approval="never")],
        ),
    )
    with project.get_openai_client(agent_name=agent.name) as openai:
        conversation = openai.conversations.create()          # replaces last_response_id
        response = openai.responses.create(conversation=conversation.id, input="Tell me about ELIZA")
        print(response.output_text)
    project.agents.delete_version(agent_name=agent.name, agent_version=agent.version)
```

| Concern | Direct SDK/REST (this lab) | Agent + MCP tool |
|---|---|---|
| Where instructions live | In app code, sent every request | In a **versioned agent definition** in the project |
| Conversation state | `previous_response_id` held by the app | Service-managed `conversations` |
| Adding capabilities | You write the integration code | Attach tools: built-in, OpenAPI, function, or **MCP** |
| Tool governance | n/a | `require_approval` (`"always"` / `"never"`), `allowed_tools`, project connections for secrets |
| Endpoint | Azure OpenAI endpoint | Project endpoint |
| Packages | `openai`, `azure-identity` | `azure-ai-projects`, `azure-identity` (`openai` comes through `get_openai_client`) |

🎯 *Implement responsible AI → "Govern agent behavior with oversight modes, constraints, and **tool-access controls**"*. MCP `require_approval` and `allowed_tools` are the concrete controls.
🎯 *Plan and manage → "Choose appropriate memory, tool, and knowledge integration services for agent solutions"*

---

## AI-103 mapping summary

| Lab element | AI-103 skill |
|---|---|
| `.env` endpoint and deployment config | Configure an application to connect to a Foundry project |
| `DefaultAzureCredential` + bearer token | Configure security: managed identity, **keyless credentials**, role policies |
| `OpenAI` client on the v1 endpoint | Deploy and consume LLMs; integrate workflows by using Foundry SDKs |
| ChatCompletions vs Responses | Choose appropriate Foundry services for generative tasks |
| `instructions` / system prompt | Tune generation behavior (prompt engineering, model parameters) |
| `previous_response_id` | Define agent… **conversation-tracking approach** |
| `stream=True` | Observability: latency breakdowns / token analytics |
| `AsyncOpenAI` | Orchestrate multiple models or flows (concurrency foundation) |

## References

- [Use the Azure OpenAI Responses API](https://learn.microsoft.com/azure/foundry/openai/how-to/responses)
- [Azure OpenAI v1 API](https://learn.microsoft.com/azure/foundry/openai/api-version-lifecycle)
- [Responses REST reference](https://learn.microsoft.com/rest/api/microsoft-foundry/azureopenai/responses)
- [Connect agents to MCP servers](https://learn.microsoft.com/azure/foundry/agents/how-to/tools/model-context-protocol)
- [AI-103 study guide](https://learn.microsoft.com/credentials/certifications/resources/study-guides/ai-103)
