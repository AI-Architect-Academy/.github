# AI Architect Academy

Hands-on AI architecture labs, system design tracks, and operator training built with coding agents.

**Website:** [frankx.ai/academy](https://frankx.ai/academy) / **Ecosystem:** [Starlight Intelligence](https://github.com/Starlight-Intelligence) / [Starlight Systems](https://github.com/Starlight-Intelligence-Systems) / [Arcanea Labs](https://github.com/Arcanea-Labs) / [GenCreator](https://github.com/GenCreator-ai) / [FrankX](https://github.com/FrankX-AI)

---

## Overview

AI Architect Academy provides structured learning tracks, architecture kata labs, and capstone blueprints for engineers learning to design and operate production AI systems with coding agents.

## System topology

```mermaid
flowchart LR
  AAA["ai-architect-academy<br/>Public curriculum & labs"] --> LAB["Architecture Katas<br/>Memory, RAG, MCP & Swarms"]
  LAB --> CAP["Capstone Systems<br/>Verified production builds"]
```

## Flagship repositories

| Repository | Purpose | Link |
| :--- | :--- | :--- |
| [**track-01-memory-that-holds**](https://github.com/AI-Architect-Academy/track-01-memory-that-holds) | **Start here.** Build a retrieval memory that cites its sources and refuses when it has no evidence. 8 modules, no API key, no vector database. Ends in a runnable artifact plus a check command you run yourself. | [Run the check](https://github.com/AI-Architect-Academy/track-01-memory-that-holds#start) |
| [**ai-architect-academy**](https://github.com/AI-Architect-Academy/ai-architect-academy) | Learn AI architecture by building real systems with coding agents: labs, rubrics, and reference blueprints. | [Website](https://frankx.ai/academy) |

## Quickstart

```bash
# Clone the AI Architect Academy lab repository
git clone https://github.com/AI-Architect-Academy/ai-architect-academy.git
cd ai-architect-academy
```

## Engineering standards

Every repository in **AI Architect Academy** follows the Starlight estate engineering contract:

1. **Draft-first pull requests**: Open pull requests in draft mode (`gh pr create --draft`). CI workflows run only when a pull request is marked ready for review or lands on `main`.
2. **Independent verification**: Maker harness and Checker harness must differ (`Maker-Harness` != `Checker-Harness`).
3. **Zero committed secrets**: Credentials live in local environment files or Infisical. Pre-commit and CI gates reject secret patterns.
4. **Editorial clarity**: Public documentation uses sentence case headings, concrete verbs, and verified metrics.

---

<sub>Maintained by <a href="https://github.com/frankxai">Frank Riemer (frankxai)</a> / Built on the <a href="https://github.com/Starlight-Intelligence-Systems/Starlight-Intelligence-System">Starlight Intelligence Protocol (SIP)</a></sub>

---

## Start here

**New? Pick one thing and do it in five minutes.**

- **Browse what's public** — the repositories below are organised by intent, not alphabet.
- **Try one** — every project README states what it does, what it needs, and how to verify
  it works. If one doesn't, that's a bug worth reporting.
- **Ask or contribute** — open an issue with the template. Bounded, real work is labelled
  `good first issue`, and issues get a reply within 72 hours.

**Not sure where you fit?** Open an issue titled "where do I start" and describe what you
are trying to do. That question is welcome, not noise.

<sub>Part of the FrankX estate — AI architecture, agent skills, and creative systems, built so you can check the work. Front door: <a href="https://github.com/frankxai">github.com/frankxai</a></sub>

