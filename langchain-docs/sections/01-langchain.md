# LangChain: agents and building blocks

## Install and initialize a model

Use `init_chat_model` for provider-independent code; use a provider class when provider-specific parameters are required.

```python
from langchain.chat_models import init_chat_model

model = init_chat_model(
    "openai:gpt-5.5",
    temperature=0,
    timeout=30,
    max_retries=3,
)

message = model.invoke("Explain LangGraph in one sentence.")
print(message.text)
```

Provider model identifiers use `provider:model`; direct classes include `ChatOpenAI`, `ChatAnthropic`, and `ChatGoogleGenerativeAI`. Install the provider integration separately.

## Runnables and composition

Models, prompts, parsers, retrievers, and tools expose composable runnable interfaces. The pipe operator builds a runnable sequence:

```python
from langchain_core.output_parsers import StrOutputParser
from langchain_core.prompts import ChatPromptTemplate

prompt = ChatPromptTemplate.from_messages([
    ("system", "Answer in one sentence."),
    ("human", "{question}"),
])
chain = prompt | model | StrOutputParser()
answer = chain.invoke({"question": "What is an agent?"})
```

Use LCEL/runnables for deterministic pipelines; use an agent when the model must decide which tools or steps to take.

## Create an agent

`create_agent` is the standard production agent. It runs a model/tool loop and returns a LangGraph-compatible compiled graph.

Core parameters are `model`, `tools`, `system_prompt`, `middleware`, `response_format`, `state_schema`, `context_schema`, `checkpointer`, `store`, `interrupt_before`, `interrupt_after`, `debug`, `name`, `cache`, and `transformers`. See the [API reference](https://reference.langchain.com/python/langchain/agents/factory/create_agent) for the version-specific generic signature.

```python
from langchain.agents import create_agent
from langchain.tools import tool

@tool
def get_weather(city: str) -> str:
    """Return the current weather for a city."""
    return f"Sunny in {city}."

agent = create_agent(
    model="openai:gpt-5.5",
    tools=[get_weather],
    system_prompt="You are a concise weather assistant.",
)

result = agent.invoke({
    "messages": [{"role": "user", "content": "Weather in Paris?"}],
})
print(result["messages"][-1].text)
```

Tools may be synchronous or asynchronous Python callables. Their names, type annotations, and docstrings form the model-facing schema. An empty `tools=[]` creates a model-only agent.

## Tool context, state, and control flow

Use `ToolRuntime` for read-only context/state access. Return `Command` when a tool must update graph state or route execution.

```python
from langchain.tools import ToolRuntime, tool
from langgraph.types import Command

@tool
def set_priority(priority: str, runtime: ToolRuntime) -> Command:
    """Set the current support priority."""
    return Command(update={"priority": priority})
```

For custom agent state, extend `AgentState` (a `TypedDict`) and pass it with `state_schema`. Prefer middleware for state fields owned by a middleware feature.

## Structured output

The final state stores validated output under `structured_response`.

```python
from pydantic import BaseModel, Field
from langchain.agents import create_agent
from langchain.agents.structured_output import ToolStrategy

class Contact(BaseModel):
    name: str
    email: str
    confidence: float = Field(ge=0, le=1)

agent = create_agent(
    model="openai:gpt-5.5",
    response_format=ToolStrategy(Contact),
)
result = agent.invoke({
    "messages": [{"role": "user", "content": "John Doe, john@example.com"}],
})
contact: Contact = result["structured_response"]
```

Passing the schema type directly lets LangChain select `ProviderStrategy` when the model supports native structured output and otherwise use `ToolStrategy`. Use either strategy explicitly when the choice matters. Do not pre-bind tools on a model used with structured output.

## Short-term memory

Attach a checkpointer and reuse a `thread_id` for conversation memory.

```python
from langchain.agents import create_agent
from langgraph.checkpoint.memory import InMemorySaver

agent = create_agent(
    "openai:gpt-5.5",
    tools=[],
    checkpointer=InMemorySaver(),
)
config = {"configurable": {"thread_id": "user-42"}}
agent.invoke({"messages": [{"role": "user", "content": "My name is Ada."}]}, config)
answer = agent.invoke({"messages": [{"role": "user", "content": "What is my name?"}]}, config)
```

Use a database-backed checkpointer in production (for example `PostgresSaver` from `langgraph-checkpoint-postgres`). A thread is short-term memory; use LangGraph Store or Deep Agents memory for cross-thread data.

## Middleware and guardrails

Middleware can inspect/modify model requests, tool calls, state, and errors. Common hooks include `before_model`, `after_model`, `wrap_model_call`, and `wrap_tool_call`.

```python
from langchain.agents import create_agent
from langchain.agents.middleware import HumanInTheLoopMiddleware
from langgraph.checkpoint.memory import InMemorySaver

agent = create_agent(
    "openai:gpt-5.5",
    tools=[get_weather, send_email],
    middleware=[HumanInTheLoopMiddleware(
        interrupt_on={"send_email": True, "get_weather": False},
    )],
    checkpointer=InMemorySaver(),
)
```

Human-in-the-loop requires persistence. Resume an interrupt with `Command(resume=...)` using the same thread configuration; see [02-langgraph.md](02-langgraph.md).

## Streaming and testing

Agents support `invoke`, `ainvoke`, `stream`, and `astream`.

```python
for message, metadata in agent.stream(
    {"messages": [{"role": "user", "content": "Say hello."}]},
    stream_mode="messages",
):
    if message.text:
        print(message.text, end="", flush=True)
```

Use `GenericFakeChatModel` and `InMemorySaver` for deterministic unit tests without provider API calls.

## Retrieval and RAG

LangChain retrieval is composed from document loaders, splitters, embeddings, vector stores, retrievers, and a model. A retriever can also be exposed as a tool to an agent:

```python
from langchain.tools import tool

retriever = vector_store.as_retriever(search_kwargs={"k": 4})

@tool
def search_docs(query: str) -> str:
    """Search the knowledge base and return relevant passages."""
    docs = retriever.invoke(query)
    return "\n\n".join(doc.page_content for doc in docs)
```

For a fixed question-answering pipeline, use a retrieval chain; for adaptive retrieval and other tools, use an agent. Keep retrieved content untrusted and delimit it in prompts.

## References

- [Agents](https://docs.langchain.com/oss/python/langchain/agents)
- [Models](https://docs.langchain.com/oss/python/langchain/models)
- [Tools](https://docs.langchain.com/oss/python/langchain/tools)
- [Structured output](https://docs.langchain.com/oss/python/langchain/structured-output)
- [Short-term memory](https://docs.langchain.com/oss/python/langchain/short-term-memory)
- [Guardrails](https://docs.langchain.com/oss/python/langchain/guardrails)
- [Retrieval](https://docs.langchain.com/oss/python/langchain/retrieval)
- [Unit testing](https://docs.langchain.com/oss/python/langchain/test/unit-testing)
- [Runnable interface](https://docs.langchain.com/oss/python/langchain/runnables)
