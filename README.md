 Iterative Workflow: Generate → Evaluate → Optimize

A LangGraph project that demonstrates an **iterative LLM refinement loop** — generating a social media post, evaluating it against quality rules, and optimizing it repeatedly until it's approved or a max iteration limit is reached.

## How It Works

```
                 ┌─────────┐
                 │  START  │
                 └────┬────┘
                      │
                      ▼
              ┌──────────────┐
              │   GENERATE   │
              │     (LLM)    │
              └──────┬───────┘
                     │
                     ▼
              ┌──────────────┐
              │   EVALUATE   │◄──────────────┐
              │     (LLM)    │               │
              └──────┬───────┘               │
                     │                       │
             ┌───────┴────────┐              │
             │                │              │
          Approved      Needs Improvement    │
             │                │              │
             ▼                ▼              │
          ┌─────┐      ┌────────────┐        │
          │ END │      │  OPTIMIZE  │────────┘
          └─────┘      │    (LLM)   │
                       └────────────┘
```

The graph starts by generating a draft post on a given topic, then loops between **evaluate** and **optimize** until the evaluator approves the post or the iteration limit is hit.

## Nodes

| Node | Purpose |
|---|---|
| `generate` | Writes an initial ~10-line post/tweet on the given topic (intentionally left "unfinished" so it needs refinement). |
| `evaluate` | Reviews the post for clarity, engagement, audience fit, and style. Returns a structured `approved` / `needs_improvement` decision plus feedback (via a Pydantic schema and `with_structured_output`). |
| `optimize` | Rewrites the post based on the evaluator's feedback, keeping the original topic and intent. |
| `check_evaluation` | Conditional edge: routes to `END` if approved or max iterations reached, otherwise routes back to `optimize`. |

## State

The workflow's shared state (`LLMState`) tracks:
- `topic` — subject of the post
- `post` — current draft
- `evaluation` — latest verdict (`approved` / `needs_improvement`)
- `feedback` — latest evaluator feedback
- `iteration` / `max_iteration` — loop counters
- `post_history` / `feedback_history` — accumulated lists (via `Annotated[list, operator.add]`) of every draft and every piece of feedback across iterations

## Requirements

- Python 3.10+
- [`langgraph`](https://pypi.org/project/langgraph/)
- [`langchain-core`](https://pypi.org/project/langchain-core/)
- [`langchain-groq`](https://pypi.org/project/langchain-groq/)
- `pydantic`
- `python-dotenv`

Install with:

```bash
pip install langgraph langchain-core langchain-groq pydantic python-dotenv
```

## Setup

1. Create a `.env` file in the project root with your Groq API key:
   ```
   GROQ_API_KEY=your_key_here
   ```
2. Open and run `iterative_workflow.ipynb` cell by cell in Jupyter.

All three LLM roles (generation, evaluation, optimization) currently use the same Groq model, `llama-3.3-70b-versatile`, for simplicity — in production these could be swapped for models better suited to each task.

## Usage

The final cell invokes the workflow with a topic and iteration budget:

```python
workflow.invoke({
    "topic": "Pakistan's Railway",
    "iteration": 1,
    "max_iteration": 5
})
```

This returns the final state, including the approved (or best-effort) post and the full history of drafts and feedback generated along the way.

## Known Issue

In the `optimize` node, the code does `opt_llm.invoke(messages).content` and then re-accesses `.content` on the resulting string (`response.content`), which will raise an `AttributeError` since `response` is already a string. Fix by using `response` directly instead of `response.content` in the return dict.

## Project Structure

```
.
├── iterative_workflow.ipynb   # Main notebook (graph definition + run)
├── .env                       # API keys (not committed)
└── README.md
```
