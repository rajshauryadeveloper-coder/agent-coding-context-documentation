# Deployment and remote orchestration

Deploy compiled LangGraph graphs as assistants/agents and call them from Python with `langgraph-sdk`. The server handles persistence infrastructure and exposes threads, runs, streaming, cron jobs, and store operations.

## Threadless run

```python
# pip install -U langgraph-sdk
from langgraph_sdk import get_sync_client

client = get_sync_client(
    url="https://your-deployment.example",
    api_key="ls_...",
)

for chunk in client.runs.stream(
    None,
    "agent",
    input={"messages": [{"role": "human", "content": "Hello"}]},
    stream_mode="updates",
):
    print(chunk.event, chunk.data)
```

Use `get_client` in async applications. Use a server-side thread for resumable, multi-turn, or interruptible work:

```python
thread = client.threads.create()
run = client.runs.stream(
    thread["thread_id"],
    "agent",
    input={"messages": [{"role": "human", "content": "Continue the task."}]},
    stream_mode="updates",
)
```

## Remote orchestration concerns

- Use assistant/graph names as stable deployment contracts.
- Use thread IDs for per-user state and an idempotency/multitask strategy for concurrent writes.
- Stream `updates` for state deltas; choose message/subgraph/debug modes when the client needs richer progress.
- Resume interrupts by sending a `Command`-compatible resume input to the same thread.
- Keep credentials and authorization checks server-side; do not trust client-supplied user IDs.
- Trace deployed runs with LangSmith and attach deployment/environment metadata.

## References

- [LangGraph deployment](https://docs.langchain.com/oss/python/langgraph/deploy)
- [Python SDK reference](https://reference.langchain.com/python/langgraph-sdk/)
- [SDK client quickstart](https://docs.langchain.com/oss/python/langgraph/application-structure)
- [Agent Server API](https://docs.langchain.com/langsmith/server-api-ref)
