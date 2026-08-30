# LangChain Python documentation

Compact, implementation-oriented notes for the current Python ecosystem:

1. [LangChain agents and building blocks](sections/01-langchain.md)
2. [LangGraph runtime and graph API](sections/02-langgraph.md)
3. [Multi-agent systems and orchestration](sections/03-multi-agent.md)
4. [LangSmith tracing and evaluation](sections/04-langsmith.md)
5. [Deep Agents SDK](sections/05-deepagents.md)
6. [Python integrations](sections/06-integrations.md)
7. [Deployment and remote orchestration](sections/07-deployment.md)

## Scope

- Python only. Examples use current LangChain v1 / LangGraph APIs where the official docs expose them.
- Provider-specific services are listed only as integration targets; use their linked reference for provider details.
- Pin compatible package versions in the application and re-check version-sensitive APIs against the linked references.

## Package map

| Need | Package / import surface |
| --- | --- |
| Agents, tools, middleware | `langchain`, `langchain.agents`, `langchain.tools` |
| Models | `langchain.chat_models`, provider packages such as `langchain-openai` |
| Graphs, persistence, interrupts | `langgraph` |
| Tracing, datasets, evaluation | `langsmith` |
| Planning/filesystem/subagents harness | `deepagents` |

## Source policy

Claims and examples are grounded in first-party LangChain documentation and API references. Links in each file are the source index for that section.

The underlying research memo is [../research-notes/langchain-ecosystem.md](../research-notes/langchain-ecosystem.md).

## Version note

The research pass accessed the API references on 2026-08-31, which displayed `langchain` 1.3.15, `langgraph` 1.2.11, `langsmith` 0.11.0, and `deepagents` 0.7.6. These are reference snapshots, not a universal lockfile. LangChain/LangGraph v1 APIs are the target; DeepAgents is pre-1.0 and may change between minor releases. See [versioning](https://docs.langchain.com/oss/python/versioning) before upgrading.

For v1 migrations, use `langchain.agents.create_agent`; the former `langgraph.prebuilt.create_react_agent` is deprecated. The v1 migration also uses `system_prompt`, middleware hooks, and `TypedDict` custom agent state.
