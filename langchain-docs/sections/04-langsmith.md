# LangSmith: tracing, datasets, and evaluation

LangSmith records end-to-end traces for debugging, monitoring, and evaluation. LangChain and LangGraph tracing is enabled with environment variables.

## Setup and tracing

```python
# pip install -U langsmith langchain-openai
```

```python
import os
from langchain.agents import create_agent

os.environ["LANGSMITH_TRACING"] = "true"
os.environ["LANGSMITH_API_KEY"] = "<key>"
os.environ["LANGSMITH_PROJECT"] = "my-agent"
os.environ["OPENAI_API_KEY"] = "<key>"

agent = create_agent("openai:gpt-5.5", tools=[])
agent.invoke({"messages": [{"role": "user", "content": "Hello"}]})
```

For manual instrumentation, decorate application functions with `@traceable`. For provider SDKs, use the provider wrapper (for example `wrappers.wrap_openai`). Use `LANGSMITH_WORKSPACE_ID` when an API key belongs to multiple workspaces.

## Custom traces and metadata

```python
from langsmith import traceable

@traceable(run_type="tool", name="answer_question")
def answer_question(question: str) -> str:
    return chain.invoke(question)
```

Use LangChain `RunnableConfig` (`tags`, `metadata`, `run_name`) or LangGraph config to label runs. Never put secrets in prompts, metadata, or trace inputs.

## Datasets

```python
from langsmith import Client

client = Client()
dataset = client.create_dataset(
    dataset_name="agent-smoke-tests",
    description="Representative agent questions",
)
client.create_examples(
    dataset_id=dataset.id,
    examples=[
        {
            "inputs": {"question": "Where is Mount Kilimanjaro?"},
            "outputs": {"answer": "Tanzania"},
        },
    ],
)
```

Keep examples representative: normal requests, edge cases, expected tool trajectories, refusals, and regression cases. Version datasets when changing task definitions.

## Offline evaluation

```python
from langsmith import evaluate

def target(inputs: dict) -> dict:
    result = agent.invoke({
        "messages": [{"role": "user", "content": inputs["question"]}],
    })
    return {"answer": result["messages"][-1].text}

def exact_answer(inputs: dict, outputs: dict, reference_outputs: dict) -> dict:
    expected = reference_outputs["answer"].lower()
    actual = outputs["answer"].lower()
    return {"key": "exact", "score": float(expected in actual)}

results = evaluate(
    target,
    data="agent-smoke-tests",
    evaluators=[exact_answer],
    experiment_prefix="agent-v1",
    max_concurrency=4,
)
```

Use `aevaluate()` for larger asynchronous Python jobs. Evaluators can be code, LLM-as-judge, composite, pairwise, or trajectory-oriented. Test evaluator logic locally with `upload_results=False` when results should not be uploaded.

## Online evaluation and monitoring

Attach code or LLM evaluators to a tracing project/dataset to score production traces. Use filters and sampling for cost control. Keep online evaluator output stable: define a feedback key and numeric/boolean score semantics.

## Agent-specific evaluation

Evaluate both final quality and trajectory quality: tool selection, tool arguments, ordering, handoffs, latency, token use, safety approvals, and failure recovery. Store reference trajectories where the path—not only the answer—is part of correctness.

## References

- [Tracing quickstart](https://docs.langchain.com/langsmith/observability-quickstart)
- [Trace LangChain applications](https://docs.langchain.com/langsmith/trace-with-langchain)
- [Evaluation quickstart](https://docs.langchain.com/langsmith/evaluation-quickstart)
- [Evaluate an LLM application](https://docs.langchain.com/langsmith/evaluate-llm-application)
- [Evaluation types](https://docs.langchain.com/langsmith/evaluation-types)
- [Local evaluation](https://docs.langchain.com/langsmith/local)
- [Python SDK reference](https://reference.langchain.com/python/langsmith/)
