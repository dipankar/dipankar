# Dipankar Sarkar

**I build the infrastructure that makes AI agents safe and cheap to run in production, mostly in Rust.**

Founder of [Neul Labs](https://www.neullabs.com) · St Andrews, Scotland · 18+ years shipping production systems · 6 companies founded · ML systems serving 100M+ users at Hike · 90+ provisional patent filings · IIT Delhi, ASU

Author of [**AI for Everyday Automation**](https://www.packtpub.com/en-us/product/ai-for-everyday-automation-9781808089800) (Packt, 2026)

[dipankar.name](https://www.dipankar.name) · [LinkedIn](https://www.linkedin.com/in/dipankarsarkar) · [Publications](https://scholar.google.com/citations?user=t_ikr2UAAAAJ&hl=en) · [me@dipankar.name](mailto:me@dipankar.name)

---

## Now: the agent infrastructure layer

Coding agents can write code. What's missing is everything around them: shared state, isolation, rollback, model choice and cost control. That's the layer I build.

| Project | What it does | |
|---|---|---|
| [**grite**](https://github.com/tokenshore/grite) | An issue tracker that lives in your repo, built for AI agents. The shared state that parallel agents coordinate on. | Rust |
| [**brat**](https://github.com/tokenshore/brat) | Runs parallel coding agents on one repo, with crash-safe state and a merge queue, from one CLI. | Rust |
| [**agentvfs**](https://github.com/tokenshore/agentvfs) | Forks, checkpoints and rollback on real directories, so an agent's mistakes are cheap to undo. | Rust |
| [**fast-litellm**](https://github.com/neul-labs/fast-litellm) · [**fast-langgraph**](https://github.com/neul-labs/fast-langgraph) | Drop-in Rust acceleration for the two most-used Python agent libraries. LangGraph checkpoints run up to 700× faster in the repo's [benchmarks](https://github.com/neul-labs/fast-langgraph). | Rust/Py |

These ship under [**Tokenshore**](https://github.com/tokenshore), a software factory where a governed team of agents takes a scoped pitch to production, and [**Goodput**](https://github.com/goodput-dev), which picks the model for each agent step by cost per successful outcome. [**Neul Labs**](https://github.com/neul-labs) is the company behind them. It also builds production AI for regulated teams.

## Also building

- **Private, local AI.** [**local-llm.net**](https://github.com/local-llm-net) maintains open local inference runtimes: [unillm](https://github.com/local-llm-net/unillm) (Rust), [zigllm](https://github.com/local-llm-net/zigllm) (an LLM built from scratch in Zig) and [mullama](https://github.com/local-llm-net/mullama), a drop-in Ollama alternative. [**deputyOS**](https://github.com/deputyos) runs AI assistants on your own devices.
- **Research.** [**Cryptuon**](https://github.com/cryptuon) turns blockchain theory into shipped protocols. Its paper *Towards Universal Atomic Composability* was recognised by a16z's Crypto Startup School. [**sigc**](https://github.com/esploro-group/sigc) is a compiler that takes a quant's alpha idea to a production strategy.

## Track record

- **[OctoAI](https://github.com/octoai/octoAI)** (2016): an open-source "analytics hypervisor", Apache 2.0. 260+ stars.
- **Hike Messenger**: led ML systems serving 100M+ users.
- **[Kwippy](https://github.com/kwippy-com)**: one of the largest microblogging networks of its time, built around IM status messages.
- **Aveni** (2025–26): Principal AI Architect.
- **Author, [*AI for Everyday Automation*](https://www.packtpub.com/en-us/product/ai-for-everyday-automation-9781808089800)** (Packt, 2026): seven practical AI workflows for emails, meetings, research, reports and spreadsheets. Every workflow is packaged as an installable skill in the [companion repo](https://github.com/PacktPublishing/AI-For-Everyday-Automation).
- Author of *Nginx 1 Web Server Implementation Cookbook* (Packt, 2011).

## Work with me

- **Investors:** I'm happy to walk through the agent-infrastructure thesis and traction. [Email me](mailto:me@dipankar.name).
- **Teams shipping AI in production:** [Neul Labs](https://www.neullabs.com) takes on architecture and delivery work.
- **Open-source contributors:** start with [grite](https://github.com/tokenshore/grite) or [brat](https://github.com/tokenshore/brat). Issues are open.
