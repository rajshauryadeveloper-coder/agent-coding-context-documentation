# Multi-agent systems and orchestration

Choose the architecture by who owns routing and whether workers talk to the user:

| Pattern | Use when | Control |
| --- | --- | --- |
| Subagents / supervisor | Distinct domains, centralized control, context isolation | Main agent calls workers as tools |
| Handoffs | Sequential states and direct user interaction | Tools/state switch active behavior |
| Router | Clear classification and parallel fan-out | Deterministic router dispatches agents |
| Skills | One agent needs specialized knowledge on demand | Agent loads instructions progressively |
| Custom workflow | Deterministic + agentic stages, loops, branches | LangGraph owns the topology |

## Supervisor calling subagents as tools

Workers return a compact result to the supervisor; they do not share the supervisor’s message history unless you explicitly pass context.

```python
from langchain.agents import create_agent
from langchain.tools import tool

researcher = create_agent(
    "openai:gpt-5.5",
    tools=[search_web],
    system_prompt="Research facts and return a cited, concise summary.",
)

@tool
def research(topic: str) -> str:
    """Research a topic and return findings to the supervisor."""
    result = researcher.invoke({
        "messages": [{"role": "user", "content": topic}],
    })
    return result["messages"][-1].text

supervisor = create_agent(
    "openai:gpt-5.5",
    tools=[research, billing_lookup],
    system_prompt="Delegate to the specialist that owns each domain; synthesize results.",
)
```

For parallel worker calls, let the supervisor emit multiple tool calls when supported, or use a LangGraph `Send` fan-out when the workflow must guarantee parallelism. Keep worker outputs bounded and explicit.

## Router

Use a structured classification step, then dispatch to specialized agents. A router can return multiple destinations for parallel work; preserve a shared correlation ID and aggregate results in a reducer.

```python
from typing import Literal
from pydantic import BaseModel

class Route(BaseModel):
    destinations: list[Literal["billing", "technical"]]

route_model = model.with_structured_output(Route)

def classify(state):
    decision = route_model.invoke(state["messages"])
    return {"destinations": decision.destinations}
```

If the conversation must retain context across turns, wrap a stateless router in a stateful parent agent or manage history explicitly.

## Handoffs

Handoffs change active behavior using a state field such as `active_agent` or `current_step`. Implement them as tools that return `Command(update=..., goto=...)`, or as multiple agent subgraphs connected in LangGraph.

```python
from langchain.tools import tool
from langgraph.types import Command

@tool
def transfer_to_billing() -> Command:
    """Transfer the conversation to billing support."""
    return Command(update={"active_agent": "billing"}, goto="billing")
```

Use handoffs when the user should experience a change of specialist. Use subagents when the supervisor should remain the only user-facing agent.

## Custom workflow

Call a LangChain agent inside a LangGraph node to mix fixed stages and agentic behavior:

```python
from langchain.agents import create_agent
from langgraph.graph import START, END, StateGraph

writer = create_agent("openai:gpt-5.5", tools=[])

def write_node(state):
    result = writer.invoke({"messages": state["messages"]})
    return {"draft": result["messages"][-1].text}

builder = StateGraph(WorkflowState)
builder.add_node("write", write_node)
builder.add_edge(START, "write")
builder.add_edge("write", END)
workflow = builder.compile()
```

Add explicit validation, retry, approval, and persistence nodes around agents. Prefer deterministic edges for safety-critical transitions.

## Context engineering rules

- Pass only the input a worker needs; avoid duplicating full histories.
- Describe worker capabilities precisely; descriptions are routing prompts.
- Require workers to put their result in the final message because the supervisor may only receive that message.
- Make tool and worker outputs typed or clearly delimited.
- Give each worker only the tools, credentials, and state it needs.
- Trace every worker as a child run and include agent/role metadata.

## References

- [Multi-agent overview](https://docs.langchain.com/oss/python/langchain/multi-agent)
- [Subagents](https://docs.langchain.com/oss/python/langchain/multi-agent/subagents)
- [Handoffs](https://docs.langchain.com/oss/python/langchain/multi-agent/handoffs)
- [Router](https://docs.langchain.com/oss/python/langchain/multi-agent/router)
- [Custom workflow](https://docs.langchain.com/oss/python/langchain/multi-agent/custom-workflow)
