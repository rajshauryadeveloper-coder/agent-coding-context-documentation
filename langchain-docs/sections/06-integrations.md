# Python integrations

LangChain keeps application code on common model/tool/retriever interfaces while provider-specific packages expose credentials and capabilities. Install only the integrations used by the application.

## Chat models

```python
from langchain.chat_models import init_chat_model

models = {
    "openai": init_chat_model("openai:gpt-5.5"),
    "anthropic": init_chat_model("anthropic:claude-sonnet-4-6"),
    "google": init_chat_model("google_genai:gemini-3.1-pro-preview"),
}
```

Common packages include:

| Provider / route | Package or class | Docs |
| --- | --- | --- |
| OpenAI | `langchain-openai`, `ChatOpenAI` | [OpenAI](https://docs.langchain.com/oss/python/integrations/chat/openai) |
| Anthropic | `langchain-anthropic`, `ChatAnthropic` | [Anthropic](https://docs.langchain.com/oss/python/integrations/chat/anthropic) |
| Google GenAI | `langchain-google-genai`, `ChatGoogleGenerativeAI` | [Google](https://docs.langchain.com/oss/python/integrations/chat/google_generative_ai) |
| Azure OpenAI | `langchain-openai`, `AzureChatOpenAI` | [Azure](https://docs.langchain.com/oss/python/integrations/chat/azure_chat_openai) |
| AWS Bedrock | `langchain-aws` | [Bedrock](https://docs.langchain.com/oss/python/integrations/chat/bedrock) |
| OpenRouter | `langchain-openrouter`, `ChatOpenRouter` | [OpenRouter](https://docs.langchain.com/oss/python/integrations/chat/openrouter) |
| Ollama | `langchain-ollama` | [Ollama](https://docs.langchain.com/oss/python/integrations/chat/ollama) |
| Hugging Face | `langchain-huggingface` | [Hugging Face](https://docs.langchain.com/oss/python/integrations/chat/huggingface) |

Provider capability differences matter for tool calling, structured output, multimodality, streaming usage metadata, and token accounting. Verify the provider page before relying on a feature.

## Embeddings, vector stores, and loaders

These are retrieval building blocks, not separate agent frameworks. Browse the Python integration catalog for the current package and class name:

- [Embeddings](https://docs.langchain.com/oss/python/integrations/embeddings)
- [Vector stores](https://docs.langchain.com/oss/python/integrations/vectorstores)
- [Document loaders](https://docs.langchain.com/oss/python/integrations/document_loaders)
- [Text splitters](https://docs.langchain.com/oss/python/integrations/splitters)

Keep the retriever interface stable in application code:

```python
retriever = vector_store.as_retriever(search_kwargs={"k": 5})
docs = retriever.invoke("What is our refund policy?")
```

## Tools and external systems

Any typed Python function can become a tool. For existing services, prefer a first-party LangChain integration when it provides a stable tool/API surface; otherwise wrap the service client with validation, timeouts, retries, and authorization checks.

```python
from langchain.tools import tool

@tool
def lookup_order(order_id: str) -> str:
    """Look up an order by its ID."""
    # Validate authorization before querying the service.
    return order_service.lookup(order_id)
```

## MCP and community integrations

Use the Python MCP integration when an MCP server is the intended tool boundary. Review tool schemas and server permissions before exposing them to an agent. Community packages may move faster than core APIs; pin versions and test contracts.

- [All Python integrations](https://docs.langchain.com/oss/python/integrations)
- [MCP](https://docs.langchain.com/oss/python/langchain/mcp)
- [Community package reference](https://python.langchain.com/api_reference/community/)

## Routing and gateways

Use dedicated router integrations for non-standard provider features. `ChatOpenAI(base_url=...)` targets the official OpenAI API specification; use a dedicated package for provider-specific response fields.

```python
from langchain.chat_models import init_chat_model

model = init_chat_model(
    "openrouter:anthropic/claude-sonnet-4-6",
)
```

## References

- [Providers and models](https://docs.langchain.com/oss/python/concepts/providers-and-models)
- [Chat model integrations](https://docs.langchain.com/oss/python/integrations/chat)
- [Python integration catalog](https://docs.langchain.com/oss/python/integrations)
