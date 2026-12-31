# Writing, Brand Voice & Copywriting Skill Pipeline

An end-to-end, security-vetted **4-stage Writing, Brand Voice & Copywriting AI skill pipeline** built from **Book 08 (Writing)** of Charlie Hills' Claude Skills Book — powering brand voice governance, social posts/captions, video scripts, newsletters, and anti-AI-slop humanization.

## Pipeline Architecture

```mermaid
flowchart LR
    S1["1. Brand Voice & Beats"] --> S2["2. Hooks & Social/Sales Copy"]
    S2 --> S3["3. Articles & Newsletters"]
    S3 --> S4["4. Humanizer & Polish QA"]
```

## Quickstart

Requires Python 3.10+ (zero external dependencies) and `gh` CLI (only for `fetch`).

```bash
# 1. Inspect all 4 stages, routed repos, and security tiers
python3 scripts/pipeline.py status

# 2. Generate a tailored writing plan
python3 scripts/pipeline.py plan --project "Weekly LinkedIn & IG Batch" --type social-copy
# Supported types: social-copy | scripts-hooks | newsletter-blog | brand-voice

# 3. Preview verified SKILL.md files (Tier A & B)
python3 scripts/pipeline.py fetch --stage all --tier B --dry-run

# 4. Safely download markdown-only SKILL.md files into .skills-cache/ (auto-scanned)
python3 scripts/pipeline.py fetch --stage all --tier B

# 5. Re-run static security audit on cached skills
python3 scripts/pipeline.py audit
```
