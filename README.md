# AISKILL-orchestra-research_ai-research-skills-CREWAI

**CrewAI - Multi-Agent Orchestration Framework** — Multi-agent orchestration framework for autonomous AI collaboration. Upgraded from a skill originally authored by @Orchestra-Research on GitHub.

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

| | |
|---|---|
| Version | `1.0.0` |
| License | `MIT` |
| Author | Xamtastic |
| Homepage | https://openaiskillpackage.com/ |
| Spec | [Open AI Skill Package Specification](https://openaiskillpackage.com/) |

---

## What This Skill Does

Multi-agent orchestration framework for autonomous AI collaboration. Upgraded from a skill originally authored by @Orchestra-Research on GitHub. Upgraded from a skill originally authored by [@Orchestra-Research](https://github.com/Orchestra-Research) on GitHub — see **Origin** below for the full provenance trail.

---

## Prerequisites

Before using this skill, ensure the following are available in the AI agent's environment:

- Python with `pip install crewai` (add `[tools]` for the 50+ built-in tools)

---

## Quick Start

1. Download `CREWAI-1.0.0.aiskill` from the [Releases](https://github.com/Xamtastic/AISKILL-orchestra-research_ai-research-skills-CREWAI/releases) page
2. Give your AI agent the following prompt:

```
Using the Skill Package at /path/to/CREWAI-1.0.0.aiskill,
[describe what you want the skill to do]
```

---

## Skill Archive Contents

```
CREWAI-1.0.0.aiskill  (ZIP archive)
├── manifest.yaml          # identity & metadata
├── SYSTEM.md               # verification protocol (invariant)
├── SKILL.md               # AI entry point — execution instructions
├── README.md              # this file — byte-identical to the repo-root copy
├── CHANGELOG.md           # version history
├── LICENSE.txt            # original author's license, preserved
├── checksums.yaml         # SHA-256 integrity hashes
└── assets/
    ├── references/

```

---

## Origin

This package is a **converted** skill — not originally authored for the `.aiskill` format. Converted per the `.aiskill` v2.3.0 spec's [provenance rules](https://openaiskillpackage.com/#provenance):

- **Original repository:** [Orchestra-Research/AI-Research-SKILLs](https://github.com/Orchestra-Research/AI-Research-SKILLs)
- **Original skill path:** `14-agents/crewai`
- **Converted:** 2026-07-11
- **Original license:** MIT (preserved unchanged, not re-licensed)

The `.aiskill`-specific files (`manifest.yaml`, `SYSTEM.md`, this README's packaging sections, `checksums.yaml`) were added during conversion. The skill's actual instructions (`SKILL.md`) and reference material are the original author's content, unmodified beyond format conversion (YAML frontmatter → `manifest.yaml`, directory renames per `manifest.yaml`'s `source_*` fields, and `assets/`-prefixed path references).

---

## Development Workflow

To modify and repackage this skill:

```bash
# 1. Clone the source
git clone https://github.com/Xamtastic/AISKILL-orchestra-research_ai-research-skills-CREWAI.git
cd AISKILL-orchestra-research_ai-research-skills-CREWAI

# 2. Edit skill files in skill/
#    - skill/SKILL.md       — execution instructions
#    - skill/assets/        — scripts, references, templates

# 3. Run tests, if any (must pass before packaging)
python3 -m pytest skill/assets/tests/ -v

# 4. Package
python3 skill/assets/scripts/pack.py \
  --skill-dir skill/ \
  --dist-dir dist/

# 5. Bump version in skill/manifest.yaml, update skill/CHANGELOG.md

# 6. Commit, tag, and release
git add -A
git commit -m "feat: CREWAI v[NEW-VERSION]"
git push origin main
git tag v[NEW-VERSION]
git push origin v[NEW-VERSION]
gh release create v[NEW-VERSION] dist/CREWAI-[NEW-VERSION].aiskill \
  --title "v[NEW-VERSION]" --notes "..."
```

---

## Version History

See [CHANGELOG.md](CHANGELOG.md) for the full version history.

---

## License

MIT — original license from [Orchestra-Research/AI-Research-SKILLs](https://github.com/Orchestra-Research/AI-Research-SKILLs), preserved unchanged. See [LICENSE](LICENSE).

---

## Contact

**Xamtastic**
For questions or issues with this conversion, open an issue on [GitHub](https://github.com/Xamtastic/AISKILL-orchestra-research_ai-research-skills-CREWAI). For questions about the original skill content, see the [original repository](https://github.com/Orchestra-Research/AI-Research-SKILLs).
