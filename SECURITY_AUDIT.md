# Security Audit Report — Writing, Brand Voice & Copywriting Pipeline

**Audit Date:** 2026-12-31  
**Scope:** 16 curated GitHub repositories selected for the 4-stage Writing pipeline (Book 08 Writing + vetted social-writing additions `Jakeschincariol/linkedin-agent-skill` and `Jakeschincariol/instagram-agent-skill`).  
**Method:** Live GitHub API metadata inspection (stars, license, archive status, last push recency, recursive tree scan for `SKILL.md` vs executable scripts) + built-in static markdown scanner in `scripts/pipeline.py`.

## Security Tier Policy

| Tier | Definition | Install Rule |
|---|---|---|
| **Tier A** | Pure markdown skill repos (`0` executable scripts) | Safe to fetch `SKILL.md` directly after static scan. |
| **Tier B** | Low-script or official org repos (`<= 25` scripts) | Fetch `SKILL.md` markdown only by default; manually review scripts before running. |
| **Tier C** | Large multi-script / plugin ecosystems (`> 25` scripts) | **Do not bulk-install or execute hooks/scripts** without running **SkillSpector** or manual code review; fetch individual `SKILL.md` files only. |

## Vetted Repository Table

| Repo | Source | Tier | License | Last Push | Archived | `SKILL.md` Files | Scripts |
|---|---|---:|---|---|---|---:|---:|
| `blader/humanizer` | Saved | **A** | MIT | 2026-12-30 | No | 2 | 0 |
| `wondelai/skills` | Saved | **B** | MIT | 2026-12-31 | No | 202 | 1 |
| `Ootto-AI/claude-content-skills` | Saved | **B** | MIT | 2026-12-27 | No | 57 | 1 |
| `Jakeschincariol/linkedin-agent-skill` | Outside+ | **B** | MIT | 2026-09-17 | No | 11 | 2 |
| `mattpocock/skills` | Saved | **B** | MIT | 2026-12-28 | No | 39 | 5 |
| `Jakeschincariol/instagram-agent-skill` | Outside+ | **B** | MIT | 2026-09-13 | No | 13 | 6 |
| `anthropics/knowledge-work-plugins` | Workbook+ | **C** | Apache-2.0 | 2026-12-18 | No | 256 | 26 |
| `coreyhaines31/marketingskills` | Saved | **C** | MIT | 2026-12-29 | No | 53 | 33 |
| `genspark-ai/genoffice` | Workbook+ | **C** | Apache-2.0 | 2026-12-31 | No | 43 | 51 |
| `luongnv89/claude-howto` | Workbook+ | **C** | MIT | 2026-12-26 | No | 43 | 57 |
| `anthropics/skills` | Saved | **C** | Custom | 2026-12-22 | No | 20 | 79 |
| `JimLiu/baoyu-skills` | Saved | **C** | MIT | 2026-11-20 | No | 23 | 182 |
| `Leonxlnx/taste-skill` | Saved | **C** | MIT | 2026-12-28 | No | 17 | 282 |
| `bytedance/deer-flow` | Workbook+ | **C** | MIT | 2026-12-31 | No | 33 | 291 |
| `nexu-io/openmotion` | Saved | **C** | Apache-2.0 | 2026-12-31 | No | 432 | 412 |
| `affaan-m/ECC` | Saved | **C** | MIT | 2026-12-31 | No | 1,143 | 471 |
