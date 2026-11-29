<p align="center">
  <a href="https://blogllm.com/?utm_source=github&utm_medium=readme&utm_campaign=blogllm_repo"><img src="assets/home-desktop.jpg" alt="BlogLLM homepage" width="820"></a>
</p>

<h1 align="center">BlogLLM</h1>

<p align="center"><b>Deep dives into LLMs and AI agents, in plain language, with sources.</b><br>
Free courses, hands-on practice problems and long-form series.</p>

<p align="center">
  <a href="https://blogllm.com/?utm_source=github&utm_medium=readme&utm_campaign=blogllm_repo"><b>Read on blogllm.com</b></a> ·
  <a href="https://blogllm.com/courses/build-ai-agents-python?utm_source=github&utm_medium=readme&utm_campaign=blogllm_repo">Free agent course</a> ·
  <a href="https://blogllm.com/practice?utm_source=github&utm_medium=readme&utm_campaign=blogllm_repo">Practice</a> ·
  <a href="ARTICLES.md">All articles</a>
</p>

---

## What is BlogLLM?

[BlogLLM](https://blogllm.com/?utm_source=github&utm_medium=readme&utm_campaign=blogllm_repo) explains how large language models and AI agents actually work. Every article starts from a real problem, explains it without jargon, shows working code where it helps and ends with a list of sources.

It covers:

- **How models work:** tokens, embeddings, attention, context windows, scaling
- **Building agents:** agent loops, tools, MCP, memory, multi-agent setups and browser agents
- **Running models:** inference, KV cache, GPUs, quantization, local models and cost
- **Keeping agents safe:** prompt injection, tool poisoning and data leaks
- **What's new:** new models, papers and benchmarks, read carefully

Articles come with diagrams, short animations and interactive 3D scenes where a picture explains it faster than a paragraph.

This repository is the public home of the project. The site's own source code is private; what lives here is the guide to what's on the site, the full article index and the place to report problems or ask for topics.

## Start here

New to the site? These are the best places to begin:

1. [Why Can't a Chatbot Count the Letters in Strawberry?](https://blogllm.com/p/why-cant-a-chatbot-count-the-letters-in-strawberry?utm_source=github&utm_medium=readme&utm_campaign=blogllm_repo): how tokens shape what a model can see
2. [What Is an Embedding, and Why Does Every AI App Use One?](https://blogllm.com/p/what-is-an-embedding-and-why-does-every-ai-app-use-one?utm_source=github&utm_medium=readme&utm_campaign=blogllm_repo): the idea behind search, RAG and recommendations
3. [Why Do Bigger AI Models Get Smarter?](https://blogllm.com/p/why-do-bigger-ai-models-get-smarter?utm_source=github&utm_medium=readme&utm_campaign=blogllm_repo): scaling, in plain words
4. [A Transformer Is a Network That Lets Its Inputs Talk to Each Other](https://blogllm.com/p/transformer-lets-inputs-talk-to-each-other?utm_source=github&utm_medium=readme&utm_campaign=blogllm_repo): the transformer, minus the jargon
5. [Why a Long AI Chat Forgets How It Started (Context Window Explained)](https://blogllm.com/p/context-window-explained?utm_source=github&utm_medium=readme&utm_campaign=blogllm_repo): why long chats forget how they started
6. [Why AI Models Run Out of GPU Memory as Chats Get Longer (KV Cache Explained)](https://blogllm.com/p/what-is-kv-cache?utm_source=github&utm_medium=readme&utm_campaign=blogllm_repo): why GPU memory runs out as chats grow
7. [Why do LLMs hallucinate](https://blogllm.com/p/why-llms-hallucinate?utm_source=github&utm_medium=readme&utm_campaign=blogllm_repo): where made-up answers come from
8. [RAG in plain English](https://blogllm.com/p/rag-in-plain-english?utm_source=github&utm_medium=readme&utm_campaign=blogllm_repo): giving a model your own documents
9. [How an AI agent works, step by step: think, act, observe, repeat (the agent loop)](https://blogllm.com/p/agent-loop-explained?utm_source=github&utm_medium=readme&utm_campaign=blogllm_repo): think, act, observe, repeat
10. [What is loop engineering, and why did developers stop prompting their agents?](https://blogllm.com/p/what-is-loop-engineering?utm_source=github&utm_medium=readme&utm_campaign=blogllm_repo): the shift from prompting to building loops
11. [Loop or graph: which should you build your AI agent on?](https://blogllm.com/p/loop-vs-graph-when-to-use-which?utm_source=github&utm_medium=readme&utm_campaign=blogllm_repo): picking the right shape for an agent
12. [What is MCP, in plain English](https://blogllm.com/p/what-is-mcp?utm_source=github&utm_medium=readme&utm_campaign=blogllm_repo): the protocol that plugs tools into models
13. [What Makes an AI Agent Leak Your Data? The Lethal Trifecta, Explained](https://blogllm.com/p/what-makes-an-ai-agent-leak-your-data-the-lethal-trifecta?utm_source=github&utm_medium=readme&utm_campaign=blogllm_repo): the three ingredients of an agent data leak
14. [Can a Tool Description Hijack Your AI Agent? How MCP Tool Poisoning Works](https://blogllm.com/p/can-a-tool-description-hijack-your-ai-agent-mcp-tool-poisoning?utm_source=github&utm_medium=readme&utm_campaign=blogllm_repo): MCP tool poisoning
15. [What Situational Awareness Actually Argues, and Where It Could Be Wrong](https://blogllm.com/p/what-situational-awareness-actually-argues?utm_source=github&utm_medium=readme&utm_campaign=blogllm_repo): the essay, read carefully
16. [Why Is a Robot Harder to Build Than a Chatbot?](https://blogllm.com/p/why-is-a-robot-harder-to-build-than-a-chatbot?utm_source=github&utm_medium=readme&utm_campaign=blogllm_repo): why robotics lags behind chat

The full list, grouped by topic, is in [ARTICLES.md](ARTICLES.md).

## Free courses

| Course | What you build |
|---|---|
| [Build an AI Agent in Python](https://blogllm.com/courses/build-ai-agents-python?utm_source=github&utm_medium=readme&utm_campaign=blogllm_repo) | An agent from scratch, lesson by lesson: the loop, tools, memory, RAG, planning, budgets and multi-agent setups. Each lesson has a quiz and a coding problem, with a [roadmap](https://blogllm.com/courses/build-ai-agents-python/roadmap?utm_source=github&utm_medium=readme&utm_campaign=blogllm_repo) and a [final exam](https://blogllm.com/courses/build-ai-agents-python/exam?utm_source=github&utm_medium=readme&utm_campaign=blogllm_repo). |
| [Lean 4 Fundamentals](https://blogllm.com/courses/lean-4-fundamentals?utm_source=github&utm_medium=readme&utm_campaign=blogllm_repo) | Proofs and functional programming in Lean 4, from the first theorem up. With a [roadmap](https://blogllm.com/courses/lean-4-fundamentals/roadmap?utm_source=github&utm_medium=readme&utm_campaign=blogllm_repo) and a [final exam](https://blogllm.com/courses/lean-4-fundamentals/exam?utm_source=github&utm_medium=readme&utm_campaign=blogllm_repo). |

## Practice

<a href="https://blogllm.com/practice?utm_source=github&utm_medium=readme&utm_campaign=blogllm_repo"><img src="assets/practice-desktop.jpg" alt="BlogLLM practice page" width="720"></a>

[Practice](https://blogllm.com/practice?utm_source=github&utm_medium=readme&utm_campaign=blogllm_repo) is where you write the code that runs inside language models and agents. Problems run Python in your browser and check your function against tests. No sign-in, nothing to install.

- [LLM architecture track](https://blogllm.com/practice/llm-architecture?utm_source=github&utm_medium=readme&utm_campaign=blogllm_repo): GQA, sliding-window attention, MoE routing, RoPE, RMSNorm, KV cache memory, int8 quantization
- Timed mock interviews: [ML Engineer (45 min)](https://blogllm.com/practice/mock/ml-engineer?utm_source=github&utm_medium=readme&utm_campaign=blogllm_repo) and [AI Engineer (40 min)](https://blogllm.com/practice/mock/ai-engineer?utm_source=github&utm_medium=readme&utm_campaign=blogllm_repo)
- Study plans: [AI Engineer in 4 weeks](https://blogllm.com/practice/plans/ai-engineer-4-weeks?utm_source=github&utm_medium=readme&utm_campaign=blogllm_repo), [ML Engineer in 6 weeks](https://blogllm.com/practice/plans/ml-engineer-6-weeks?utm_source=github&utm_medium=readme&utm_campaign=blogllm_repo), [LLM internals in 3 weeks](https://blogllm.com/practice/plans/llm-internals-3-weeks?utm_source=github&utm_medium=readme&utm_campaign=blogllm_repo)

## Series

Long topics are split into series. Most start with a glossary, so you can learn the words before the ideas.

| Series | Parts | What it covers |
|---|---|---|
| [AI Agents: From the First Loop to Production](https://blogllm.com/series/ai-agents-from-first-loop-to-production?utm_source=github&utm_medium=readme&utm_campaign=blogllm_repo) | 9 | from a first agent loop to running agents in production |
| [How LLM Inference Works](https://blogllm.com/series/how-llm-inference-works?utm_source=github&utm_medium=readme&utm_campaign=blogllm_repo) | 11 | what happens between your prompt and the first token |
| [Run LLMs on Your Own Machine](https://blogllm.com/series/run-llms-on-your-own-machine?utm_source=github&utm_medium=readme&utm_campaign=blogllm_repo) | 5 | local models on a laptop or a single GPU |
| [Debugging GPUs That Fall Off the PCIe Bus](https://blogllm.com/series/debugging-gpus-that-fall-off-the-pcie-bus?utm_source=github&utm_medium=readme&utm_campaign=blogllm_repo) | 6 | a hands-on guide to a classic GPU server failure |
| [Build an AI Agent in Python From Scratch](https://blogllm.com/series/build-an-ai-agent-in-python?utm_source=github&utm_medium=readme&utm_campaign=blogllm_repo) | 15 | the article version of the free agent course |
| [Voice AI Over SIP: Phone Lines, Tata and India Telephony](https://blogllm.com/series/voice-ai-over-sip-and-india-telephony?utm_source=github&utm_medium=readme&utm_campaign=blogllm_repo) | 12 | phone lines, SIP and voice agents in India |
| [Real-Time Voice AI Agents, From Glossary to Production](https://blogllm.com/series/real-time-voice-ai-agents?utm_source=github&utm_medium=readme&utm_campaign=blogllm_repo) | 11 | real-time voice agents, glossary to production |
| [Loop and Graph Engineering for AI Agents](https://blogllm.com/series/loop-and-graph-engineering-for-ai-agents?utm_source=github&utm_medium=readme&utm_campaign=blogllm_repo) | 5 | loops vs graphs for agent design |
| [How Muse Works, and How to Build One](https://blogllm.com/series/how-muse-works-and-how-to-build-one?utm_source=github&utm_medium=readme&utm_campaign=blogllm_repo) | 10 | how a personal AI agent works inside, with rebuild code |
| [Deep Agents in Python, From Glossary to a Working Research Agent](https://blogllm.com/series/deep-agents?utm_source=github&utm_medium=readme&utm_campaign=blogllm_repo) | 13 | LangChain's deepagents library, up to a working research agent |
| [How Browser Agents Work: Browser Use, Deeply](https://blogllm.com/series/how-browser-agents-work-browser-use?utm_source=github&utm_medium=readme&utm_campaign=blogllm_repo) | 11 | how browser agents see and click, using Browser Use |

## Topics

[LLM fundamentals](ARTICLES.md#llm-fundamentals) · [AI agents and MCP](ARTICLES.md#ai-agents-and-mcp) · [Voice AI](ARTICLES.md#voice-ai) · [Inference, GPUs and cost](ARTICLES.md#inference-gpus-and-cost) · [Benchmarks and evals](ARTICLES.md#benchmarks-and-evals) · [AI security and safety](ARTICLES.md#ai-security-and-safety) · [Lean and theorem proving](ARTICLES.md#lean-and-theorem-proving) · [Robotics and research](ARTICLES.md#robotics-and-research) · [The AI industry](ARTICLES.md#the-ai-industry) · [More](ARTICLES.md#more)

## Open-source companions

Some series come with code you can run yourself:

- [tinymuse](https://github.com/NafiGit/tinymuse): a small open-source rebuild of how a personal AI agent works, covering memory, tools and approvals. Companion to the [How Muse Works](https://blogllm.com/series/how-muse-works-and-how-to-build-one?utm_source=github&utm_medium=readme&utm_campaign=blogllm_repo) series. Live demo at [tinymuse.vercel.app](https://tinymuse.vercel.app).
- [deepagents-examples](https://github.com/NafiGit/deepagents-examples): working examples for the [Deep Agents](https://blogllm.com/series/deep-agents?utm_source=github&utm_medium=readme&utm_campaign=blogllm_repo) series, including a research agent demo at [deepagents-examples.vercel.app](https://deepagents-examples.vercel.app).

## How it's built

In general terms:

- Next.js, running on Cloudflare Workers through OpenNext
- Cloudflare D1 for posts, series and progress
- Manim for the short explainer animations, three.js for the 3D scenes and Mermaid for diagrams
- Practice problems run Python in the browser

The phone version is designed first:

<p align="left"><a href="https://blogllm.com/?utm_source=github&utm_medium=readme&utm_campaign=blogllm_repo"><img src="assets/home-phone.jpg" alt="BlogLLM on a phone" width="260"></a></p>

## Follow along

- Site: [blogllm.com](https://blogllm.com/?utm_source=github&utm_medium=readme&utm_campaign=blogllm_repo)
- Instagram: [@blog.llm](https://www.instagram.com/blog.llm/)
- LinkedIn: [BlogLLM](https://www.linkedin.com/company/110192755/)

## Report a problem or suggest a topic

- Found a mistake, a broken link or a page that looks wrong? [Open an issue](../../issues/new).
- Want an article on something? Open an issue with the topic.
- Billing or account questions go through the [support form](https://blogllm.com/support?utm_source=github&utm_medium=readme&utm_campaign=blogllm_repo).

See [CONTRIBUTING.md](CONTRIBUTING.md) for what helps.

## License

The text and images in this repository are under [CC BY 4.0](LICENSE). Articles, courses and other content on blogllm.com remain the site's own.
