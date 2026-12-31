<img src="assets/banner.svg" width="100%" alt="Narasimha Saladi. LLM inference, agents, evaluation. Switching models on one 4 GB GPU takes 107 seconds by restart and 0.4 seconds with vllm swap, drawn to scale.">

I build LLM inference engines and AI agents, and I measure whether they work. At Maersk I build MCP tools and LangGraph assistants for billing.

In my own time I work on LLM serving, desktop agents and small-model training, mostly on a 4 GB laptop GPU.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-narasimha--saladi-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/narasimha-saladi) [![Hugging Face](https://img.shields.io/badge/Hugging_Face-open--jev-FFB454?style=for-the-badge&logo=huggingface&logoColor=black)](https://huggingface.co/NarasimhaSaladi/open-jev)

## Open source

**[`vllm swap`](https://github.com/vllm-project/vllm/pull/78787)**, a pull request to vLLM (under review). It serves several models on one small GPU from one endpoint. A switch takes about 0.4 s, against 71 to 176 s (median 107 s) by restarting the server.

## Projects

- **[Serving-LLM](https://github.com/NarasimhaSaladi/Serving-LLM)**: a PyTorch inference engine based on mini-sglang. **1.6x** the throughput of Hugging Face static batching on 16 queued requests, with identical output.
- **[Skydeck](https://github.com/NarasimhaSaladi/skydeck)**: a Windows agent you talk to, built on the open-source Freefall agent. It takes corrections mid-task and asks before risky steps.
- **[open-jev](https://github.com/NarasimhaSaladi/open-jev)**: Qwen3-0.6B fine-tuned to choose between options, with the same answer in any order. **61.6%** on 2,000 held-out questions (random: 34.7%).
- **[Think-on-Graph](https://github.com/NarasimhaSaladi/think-on-graph-agent)**: an agent that answers by walking a Neo4j knowledge graph and shows its path. Built with [Akhilesh Malthi](https://github.com/AkhileshMalthi/think-on-graph-agent).
- **[pi-bugfix-grpo](https://github.com/NarasimhaSaladi/pi-bugfix-grpo)**: GRPO for a 1.7B coding agent on a 4 GB GPU. In progress; the full training run is still to come.

## Tools

PyTorch · CUDA · vLLM · SGLang · LangGraph · MCP · LoRA · LangSmith · Langfuse · DeepEval · FastAPI · Spring Boot · Temporal · Neo4j · Kubernetes
