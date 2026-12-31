# Hi, I'm Narasimha Saladi

**AI engineer. I build LLM inference engines and AI agents, and I measure whether they work.**

I'm an AI/ML Backend Engineer at A.P. Moller - Maersk, where I build MCP tools and LangGraph assistants on top of billing services. In my own time I work on LLM serving, desktop agents and small-model training, mostly on a 4 GB laptop GPU.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-narasimha--saladi-0A66C2?style=flat-square)](https://www.linkedin.com/in/narasimha-saladi)
[![Hugging Face](https://img.shields.io/badge/Hugging_Face-NarasimhaSaladi-FFD21E?style=flat-square&logo=huggingface&logoColor=black)](https://huggingface.co/NarasimhaSaladi)

## Open source: vLLM

**[`vllm swap`: serve several models on one small GPU](https://github.com/vllm-project/vllm/pull/78787)** (pull request, under review)

One endpoint serves models that do not fit in GPU memory together. It routes each request by model name, queues requests while models switch, and checks free memory before each load. On an RTX 3050 4 GB, a switch takes **about 0.4 s, against 71 to 176 s** by restarting the server.

## Projects

| Project | What it is | Result |
| :--- | :--- | :--- |
| **[Serving-LLM](https://github.com/NarasimhaSaladi/Serving-LLM)** | LLM inference engine in PyTorch: continuous batching, paged KV cache, prefix caching and an OpenAI-compatible API. Based on mini-sglang. | **1.6x** the throughput of Hugging Face static batching on 16 queued requests, with identical output |
| **[Skydeck](https://github.com/NarasimhaSaladi/skydeck)** | Voice-driven Windows agent with separate planner, pointer and judge models. Built on the open-source Freefall agent. | Takes spoken corrections mid-task and asks before risky steps |
| **[open-jev](https://github.com/NarasimhaSaladi/open-jev)** | Qwen3-0.6B fine-tuned with LoRA to choose between options in one pass. [Model on Hugging Face](https://huggingface.co/NarasimhaSaladi/open-jev) | **61.6%** accuracy on 2,000 held-out questions (random: 34.7%), and the same answer in any option order |
| **[Think-on-Graph](https://github.com/NarasimhaSaladi/think-on-graph-agent)** | Agent that answers questions by walking a Neo4j knowledge graph, after the [ICLR 2024 paper](https://arxiv.org/abs/2307.07697). Built with [Akhilesh Malthi](https://github.com/AkhileshMalthi/think-on-graph-agent). | Shows the path of facts behind each answer |
| **[pi-bugfix-grpo](https://github.com/NarasimhaSaladi/pi-bugfix-grpo)** | GRPO training for a 1.7B coding agent, scored by hidden tests. *In progress: the full training run is still to come.* | A 4,096-token training step cut from 7.8 GB to **3.0 GB** |

## Tools I use

- **Inference:** PyTorch, CUDA, vLLM, SGLang
- **Agents:** LangGraph, MCP, RAG, computer-use agents
- **Training:** LoRA/PEFT, GRPO, Hugging Face Transformers
- **Evaluation:** LangSmith, Langfuse, DeepEval, pytest
- **Backend:** Python, Java, FastAPI, Spring Boot, Temporal, PostgreSQL, Neo4j, Docker, Kubernetes
