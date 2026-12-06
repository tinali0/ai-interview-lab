# ai-interview-lab

My hands-on lab for learning AI engineering: from how neural networks and LLMs work inside, to building production-style LLM systems. Each project here is built from scratch, measured, and written up.

I'm a backend engineer (2 years on a real-money fantasy sports product). These projects lean on that background: data stores, latency, reliability, and cost, applied to LLM systems.

## Roadmap

### Phase A: How LLMs work (Dec 2026)
- [ ] Notes on neural networks and gradient descent (3Blue1Brown) → [`notes/`](notes/)
- [ ] [`micrograd/`](micrograd/): a tiny autograd engine and backprop by hand (Karpathy)
- [ ] [`makemore/`](makemore/): a character-level language model
- [ ] [`gpt/`](gpt/): a tiny GPT trained from scratch
- [ ] One-pager: "How an LLM answers a prompt"

### Project 1: RAG + evals (Jan–Feb 2027)
Question answering over a document set I know well, with answers that cite their sources.
- Postgres + **pgvector** for embeddings and retrieval
- Chunking, reranking, and citations in every answer
- An **eval set of 30–50 questions** with expected answers
- Compare 2–3 chunking strategies and publish the results table (retrieval hit rate, answer accuracy, latency, cost)

### Project 2: MCP server + tool-using agent (Feb 2027)
- An **MCP server** exposing 3–4 tools over an API/database I control
- An agent that calls those tools to complete multi-step tasks
- Error handling, retries, a max-step limit, and logs of every tool call

### Project 3: LLM gateway (Mar–Apr 2027)
An HTTP service that sits in front of LLM providers, like an API gateway for model calls.
- **Caching** (exact match first, then semantic)
- **Rate limiting** per client
- **Provider fallback** when a provider errors or times out
- Streaming responses
- **Per-request token and cost tracking**, with a small dashboard

## Repo layout

```
notes/       learning notes, one file per topic
micrograd/   Phase A: autograd + backprop
makemore/    Phase A: character-level LM
gpt/         Phase A: tiny GPT
```

The project folders get added as each one starts.
