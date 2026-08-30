# LangGraph: runtime and graph API

LangGraph is the low-level orchestration runtime for long-running, stateful agents. Build a graph from Python node functions, edges, and a state schema; compile before invoking.

## Minimal graph

```python
from typing_extensions import TypedDict
from langgraph.graph import START, END, StateGraph

class State(TypedDict):
    text: str

def normalize(state: State) -> dict:
    return {"text": state["text"].strip().lower()}

builder = StateGraph(State)
builder.add_node("normalize", normalize)
builder.add_edge(START, "normalize")
builder.add_edge("normalize", END)
graph = builder.compile()

result = graph.invoke({"text": " Hello "})
```

Nodes return partial state updates; do not mutate state in place. Nodes may be sync/async functions, LangChain runnables, or compiled subgraphs.

## Message state and agents

For message accumulation, use a reducer such as `add_messages`; `create_agent` already supplies an agent message state.

```python
from typing import Annotated
from typing_extensions import TypedDict
from langchain.messages import AnyMessage
from langgraph.graph.message import add_messages

class ChatState(TypedDict):
    messages: Annotated[list[AnyMessage], add_messages]
```

An agent is itself a compiled graph, so it can be called from a graph node or inserted as a node in a custom workflow.

## Conditional edges, loops, and parallelism

```python
def route(state: State) -> str:
    return "done" if state["text"] else "retry"

builder.add_conditional_edges(
    "normalize",
    route,
    {"done": END, "retry": "normalize"},
)
```

Use `Send` for dynamic fan-out/map-reduce when the number of downstream tasks is discovered at runtime:

```python
from langgraph.types import Send

def fan_out(state):
    return [Send("worker", {"item": item}) for item in state["items"]]

builder.add_conditional_edges("prepare", fan_out)
```

Use `Command` when a node needs to update state and choose the next node together:

```python
from typing import Literal
from langgraph.types import Command

def decide(state) -> Command[Literal["approved", "rejected"]]:
    if state["score"] >= 0.8:
        return Command(update={"status": "ok"}, goto="approved")
    return Command(update={"status": "needs_review"}, goto="rejected")
```

## Persistence and threads

Compile with a checkpointer for durable execution, thread memory, interrupts, time travel, and fault recovery.

```python
from langgraph.checkpoint.memory import InMemorySaver

graph = builder.compile(checkpointer=InMemorySaver())
config = {"configurable": {"thread_id": "run-1"}}
graph.invoke({"text": " hello "}, config)
history = list(graph.get_state_history(config))
```

Use a production checkpointer package/database rather than `InMemorySaver`. A thread ID separates independent conversations and resumable runs.

## Interrupts and human approval

```python
from langgraph.types import Command, interrupt

def approve(state):
    decision = interrupt({"question": "Approve this action?", "action": state["action"]})
    return {"approved": decision}

config = {"configurable": {"thread_id": "approval-1"}}
result = graph.invoke({"action": "send_email"}, config)

if result.get("__interrupt__"):
    result = graph.invoke(Command(resume=True), config)
```

Interrupts persist graph state and pause indefinitely. Keep side effects before an interrupt idempotent; do not wrap `interrupt()` in `try/except`; keep interrupt call order stable.

## Subgraphs

Compile a child builder and add it as a node:

```python
child = child_builder.compile()
parent_builder.add_node("specialist", child)
```

Choose subgraph persistence deliberately:

| Compile setting | Behavior |
| --- | --- |
| `checkpointer=None` (default) | Per-invocation; inherits parent checkpointing during the call |
| `checkpointer=True` | Per-thread subgraph memory |
| `checkpointer=False` | Stateless; no interrupts or durable execution |

For parent updates from a child, return `Command(graph=Command.PARENT, update=...)` and define reducers for shared keys when multiple updates can arrive.

## Runtime, context, and observability

Keep immutable request context (user ID, permissions, dependencies) separate from graph state. Use runtime/config to pass it into nodes and tools. Stream with `graph.stream`/`graph.astream`; use modes such as `updates`, `values`, `messages`, `custom`, and `debug` as appropriate.

## References

- [Graph API overview](https://docs.langchain.com/oss/python/langgraph/graph-api)
- [Use the graph API](https://docs.langchain.com/oss/python/langgraph/use-graph-api)
- [Persistence](https://docs.langchain.com/oss/python/langgraph/persistence)
- [Interrupts](https://docs.langchain.com/oss/python/langgraph/interrupts)
- [Subgraphs](https://docs.langchain.com/oss/python/langgraph/use-subgraphs)
- [Streaming](https://docs.langchain.com/oss/python/langgraph/streaming)
- [LangGraph reference](https://reference.langchain.com/python/langgraph/)
