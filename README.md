# LLM Skills

A collection of skills for LLM-powered coding agents.

## Installation

Clone this repo to your agent's skills directory:

```bash
git clone https://github.com/giovanni-d/llm-skills.git ~/.claude/skills
```

Adjust the path based on your agent's configuration.

## Available Skills

| Skill | Description |
|-------|-------------|
| [`/rubberduck`](rubberduck/SKILL.md) | Think through problems before solving them. Helps clarify what you're actually trying to do. |

## Creating New Skills

Each skill is a folder containing a `SKILL.md` file:

```
skill-name/
└── SKILL.md
```

See [agentskills.io](https://agentskills.io) for the full specification.
