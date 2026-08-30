# Deep Agents SDK

`deepagents` is a higher-level agent harness built on LangChain building blocks and the LangGraph runtime. Use it for complex, multi-step work needing planning, filesystem context, subagents, memory, permissions, or human approval. Use `create_agent` or raw LangGraph for simpler/fully custom systems.

## Quickstart

```python
# pip install -U deepagents langchain-openai
from deepagents import create_deep_agent

def get_weather(city: str) -> str:
    """Return weather for a city."""
    return f"Sunny in {city}."

agent = create_deep_agent(
    model="openai:gpt-5.5",
    tools=[get_weather],
    system_prompt="Plan briefly, verify important work, and be concise.",
)

result = agent.invoke({
    "messages": [{"role": "user", "content": "What is the weather in Delhi?"}],
})
```

## Configuration surface

```python
create_deep_agent(
    model=None,                    # str or BaseChatModel
    tools=[],
    system_prompt=None,
    middleware=(),
    subagents=None,
    skills=None,
    memory=None,
    response_format=None,
    permissions=None,
    interrupt_on=None,
    state_schema=None,
    context_schema=None,
    backend=None,
    checkpointer=None,
    store=None,
)
```

The exact signature is version-sensitive; consult the [Deep Agents API reference](https://reference.langchain.com/python/deepagents/). In the current reference, `model=None` is deprecated; pass a model explicitly. The important extension points are tools, middleware, subagents, virtual filesystem backend, skills, memory, structured output, and LangGraph persistence.

## Built-in filesystem tools and backends

Deep Agents provides `ls`, `read_file`, `write_file`, and `edit_file` against a virtual filesystem. The default `StateBackend` is ephemeral per thread. Other first-party backend types include `FilesystemBackend`, `LocalShellBackend`, `StoreBackend`, and `CompositeBackend`.

```python
from deepagents import create_deep_agent
from deepagents.backends import FilesystemBackend

agent = create_deep_agent(
    model="openai:gpt-5.5",
    backend=FilesystemBackend(root_dir="/absolute/path/agent-workspace"),
)
```

Use `LocalShellBackend` only with an explicit sandbox and least-privilege filesystem permissions. Select a backend that matches the required durability and isolation; virtual files are not automatically host files.

## Subagents

Subagents isolate context and specialize behavior. A synchronous custom subagent is a dictionary with `name`, `description`, `system_prompt`, and optional `tools`, `model`, `middleware`, `skills`, `response_format`, `interrupt_on`, and `permissions`.

```python
from deepagents import create_deep_agent

researcher = {
    "name": "researcher",
    "description": "Research facts and return a concise cited summary.",
    "system_prompt": "You are a research specialist.",
    "tools": [search_web],
}

agent = create_deep_agent(
    model="openai:gpt-5.5",
    subagents=[researcher],
)
```

For complex workflows, pass a compiled LangGraph graph as a `CompiledSubAgent`. Custom subagents do not inherit main-agent skills by default; configure `skills` explicitly. The general-purpose subagent inherits the main agent’s skills.

## Skills

Skills are on-demand procedural instructions stored as `SKILL.md` files. Memory (`AGENTS.md`) is persistent context loaded at startup; skills are loaded only when relevant.

```python
agent = create_deep_agent(
    model="openai:gpt-5.5",
    skills=["./skills/research/", "./skills/code-review/"],
)
```

The backend must contain the referenced skill files before the agent is created. Treat skill directories as executable policy: review contents and permissions like code.

## Long-term memory

Pass memory file paths; a backend controls persistence and namespace.

```python
from deepagents import create_deep_agent
from deepagents.backends import CompositeBackend, StateBackend, StoreBackend
from langgraph.config import get_config

agent = create_deep_agent(
    model="openai:gpt-5.5",
    memory=["/memories/AGENTS.md"],
    backend=CompositeBackend(
        default=StateBackend(),
        routes={
            "/memories/": StoreBackend(
                namespace=lambda ctx: (get_config()["metadata"]["assistant_id"],),
            ),
        },
    ),
)
```

Use agent-scoped namespaces for shared memory and user-scoped namespaces for private memory. Restrict write access and consider concurrent writes.

## Human-in-the-loop and permissions

Deep Agents uses LangGraph interrupts for approval and supports declarative filesystem/tool permissions. Persist the agent with a checkpointer when a run must pause/resume. Require approval for destructive shell, file, network, or external side-effect tools.

## References

- [Overview](https://docs.langchain.com/oss/python/deepagents/overview)
- [Quickstart](https://docs.langchain.com/oss/python/deepagents/quickstart)
- [Customization](https://docs.langchain.com/oss/python/deepagents/customization)
- [Subagents](https://docs.langchain.com/oss/python/deepagents/subagents)
- [Backends](https://docs.langchain.com/oss/python/deepagents/backends)
- [Memory](https://docs.langchain.com/oss/python/deepagents/memory)
- [Skills](https://docs.langchain.com/oss/python/deepagents/skills)
- [Permissions](https://docs.langchain.com/oss/python/deepagents/permissions)
- [Human-in-the-loop](https://docs.langchain.com/oss/python/deepagents/human-in-the-loop)
- [Deep Agents Python reference](https://reference.langchain.com/python/deepagents/)
