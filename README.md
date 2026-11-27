> [!NOTE]
> **This skill lives in the main collection: [milad-ahmd/agent-skills](https://github.com/milad-ahmd/agent-skills/tree/main/skills/copy-paste-detector)**. Please ⭐ star it there; that's where updates land first.
> Docs: **https://milad-ahmd.github.io/agent-skills/skills/copy-paste-detector/** · Claude Code: `/plugin install all-skills --marketplace milad-ahmd/agent-skills`

<div align="center">

# 👯 copy-paste-detector

**Finds copy-pasted code, groups it into clone families, flags drifted copies and merges only the real ones. An Agent Skill for Claude Code, Cline, Cursor, Codex and other AI coding agents.**

[![License: MIT](https://img.shields.io/github/license/milad-ahmd/copy-paste-detector)](LICENSE)
[![Stars](https://img.shields.io/github/stars/milad-ahmd/copy-paste-detector?style=social)](https://github.com/milad-ahmd/copy-paste-detector)
![Category](https://img.shields.io/badge/category-Refactoring-blue)
![Works with](https://img.shields.io/badge/works%20with-Claude%20Code%20%7C%20Cline%20%7C%20Cursor%20%7C%20Codex-8A2BE2)

[Install](#-install) · [Usage](#-usage) · [How it works](skills/copy-paste-detector/SKILL.md) · [All skills](https://github.com/milad-ahmd/agent-skills)

</div>

> Part of **[agent-skills](https://github.com/milad-ahmd/agent-skills)**, a growing collection of practical skills for AI coding agents.

## 📦 Install

**One command (installs the whole collection):**

```bash
curl -fsSL https://raw.githubusercontent.com/milad-ahmd/agent-skills/main/install.sh | bash -s -- copy-paste-detector
```

**Manually (Claude Code):**

```bash
git clone https://github.com/milad-ahmd/copy-paste-detector /tmp/copy-paste-detector
mkdir -p ~/.claude/skills && cp -r /tmp/copy-paste-detector/skills/copy-paste-detector ~/.claude/skills/
```

**Per project:** copy `skills/copy-paste-detector` into `<project>/.claude/skills/`.
**Any other agent:** paste [`SKILL.md`](skills/copy-paste-detector/SKILL.md) into your rules or system prompt.

## 💬 Usage

Just ask your agent:

```text
Find duplicated code in this repo and tell me which copies are worth merging
Add a CI check that fails if duplicate code goes above 5%
```

The full workflow, rules and output format are in [`SKILL.md`](skills/copy-paste-detector/SKILL.md).

## 🔎 Sample output

`find_clones.py` is plain Python 3 with no dependencies and only reads files. Real output on the agent-skills repo itself, where two skills deliberately ship identical copies so each works when installed alone:

```text
$ python3 find_clones.py . --top 2

Scanned 90 files, 27,349 code lines in 0.4s (clones of 6+ lines, 40+ tokens)
8.6% of code lines are exact copies (2,347 of 27,349)
Exact copies:   11 families, merging them would remove ~1,180 lines
Renamed copies: 27 more families, 410 more lines (names or literals changed)
Biggest family: #1, 2 copies x 1004 lines
Most copied:    #3, this block exists 4 times

#1  exact · 2 copies x 1004 lines · 1004 removable
    first line: """Map a codebase's import graph: modules, entry points, hub files, cycles and orphans. Stdlib only.
    skills/architecture-doctor/scripts/code_map.py:3-1492
    skills/codebase-explainer/scripts/code_map.py:2-1491

#2  exact · 2 copies x 95 lines · 95 removable
    first line: """KEEP IN SYNC: identical copy in skills/skills-doctor/ and skills/skill-creator-pro/ (CI enforces)
    skills/skill-creator-pro/scripts/skill_checks.py:1-123
    skills/skills-doctor/scripts/skill_checks.py:1-123
…
```

The agent merges a family only when the copies mean the same thing and change together, one family at a time with tests after each. `--fail-over 5` fails CI when exact duplication passes 5%, and `--svg clones.svg` draws the totals as a card.

## 🧩 More skills

See the full collection: **[milad-ahmd/agent-skills](https://github.com/milad-ahmd/agent-skills)**.

## 🤝 Contributing

This repo is a read-only mirror. Please open issues and PRs in **[milad-ahmd/agent-skills](https://github.com/milad-ahmd/agent-skills)**.

## 📄 License

[MIT](LICENSE) © Milad Ahmadi

<div align="center">

**If this skill saved you time, a ⭐ helps others find it.**

</div>
