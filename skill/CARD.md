# CrewAI - Multi-Agent Orchestration Framework

Multi-agent orchestration framework for autonomous AI collaboration. Upgraded from a skill originally authored by @Orchestra-Research on GitHub.

Covers CrewAI, a standalone multi-agent orchestration framework (no LangChain dependency)
for building teams of autonomous AI agents that collaborate via defined roles, goals, and
backstories -- supporting both autonomous "Crews" and event-driven "Flows", 50+ built-in
tools, and short/long-term/entity memory. Covers role-based task delegation and
sequential/hierarchical process execution, with guidance on when LangChain (general LLM
apps), LangGraph (complex stateful cyclic workflows), or AutoGen (Microsoft ecosystem)
fit a use case better.

Reach for this whenever a multi-agent system with specialized, role-based agents needs
building, or an existing single-agent workflow has grown complex enough to benefit from
task delegation across collaborating agents.

Converted from Orchestra-Research's AI-Research-SKILLs collection under an MIT license,
verified against the Cup and Ring Registry -- its content is unmodified from the original
author's instructions beyond the mechanical .aiskill packaging conversion.

**Version:** 1.0.0
**Author:** Xamtastic
**License:** MIT
**Package ID:** `com.xamtastic.ai-research-skills.crewai`
**Package UUID:** `13c6eca4-21fd-44ff-99ff-58512b2ba13e`
**Homepage:** https://openaiskillpackage.com/

---

## Capabilities

- `filesystem.read`
- `filesystem.write`
- `process.exec`

## Permissions

- **`filesystem.read`** — paths: `**/*.py`
- **`filesystem.write`** — paths: `out*/**`
- **`process.exec`** — commands: `pip install *`, `python *.py *`

---

*Generated deterministically by `build_card.py` from `manifest.yaml` — do not hand-edit.
Re-run `build_card.py` after any `manifest.yaml` change, before packaging.*
