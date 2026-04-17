# AI Tool Scout

A lightweight Claude Code agent that monitors new AI tool releases and tells you which ones are actually worth your team's attention — filtering everything else out.

Built around the principle that not everything needs immediate adoption, and your team's time is better spent going deep on the right tools than evaluating every new launch.

---

## What it does

- Scans new AI developer tool releases weekly
- Filters them against your team's stack, goals, budget, and compliance requirements
- Surfaces only the tools that clear every filter
- Gives a clear verdict: worth evaluating, monitor for now, or not recommended

---

## Requirements

- [Claude Code](https://code.claude.com) installed (`npm install -g @anthropic-ai/claude-code`)
- Any Claude plan (Pro at $20/month is enough for weekly digests)
- No other dependencies

---

## Setup

**1. Clone or copy this folder**

```bash
git clone https://github.com/your-org/ai-scout
cd ai-scout
```

**2. Edit `team-config.md`**

This is the only file you need to customise. Fill in your:
- Company name and industry
- Current AI tools
- This quarter's goals
- Monthly budget for AI tooling
- Compliance requirements
- Adoption rules

The more specific you are, the more useful the output. Vague goals produce vague recommendations.

**3. Run Claude Code in this directory**

```bash
claude
```

Claude Code will automatically read `CLAUDE.md` and `team-config.md` when it starts.

---

## Commands

Once Claude Code is running, use these slash commands:

### `/project:weekly-digest`
Searches for new AI tool releases from the past 7 days and filters them against your team config. Run this once a week. Takes about 2 minutes.

### `/project:evaluate-tool [tool name]`
Evaluates a specific tool you have heard about. Useful when something comes up mid-week that the team is asking about.

```
/project:evaluate-tool Windsurf
/project:evaluate-tool GitHub Copilot Workspace
```

### `/project:update-goals [what changed]`
Updates your team config when goals or constraints change. Re-evaluates any tools you have been monitoring.

```
/project:update-goals we are now prioritising security tooling over productivity gains this quarter
```

---

## Customising the filters

Open `CLAUDE.md` and adjust the evaluation criteria to match your team. The defaults are:

- 6 weeks minimum real-world evidence before evaluation
- Must map to a current quarter goal
- Must fit within monthly budget
- Must meet compliance requirements
- Must integrate with existing stack

You can tighten or loosen any of these. You can also add new criteria, for example requiring open source options only, or filtering to tools that support a specific framework.

---

## Cost

The weekly digest typically uses 5,000-15,000 tokens depending on how many tools it searches and evaluates. On a Claude Pro plan ($20/month), this is a negligible fraction of your included usage.

If you are on the API (pay-as-you-go), the weekly digest costs roughly $0.05-0.15 per run using Sonnet.

---

## File structure

```
ai-scout/
├── CLAUDE.md              # Agent instructions and evaluation criteria
├── team-config.md         # Your team's context, goals, and constraints
├── README.md              # This file
└── .claude/
    └── commands/
        ├── weekly-digest.md     # /project:weekly-digest
        ├── evaluate-tool.md     # /project:evaluate-tool
        └── update-goals.md      # /project:update-goals
```

---

## Contributing

This is intentionally minimal. If you build something useful on top of it — a GitHub Action for automated weekly digests, a Slack integration, a more structured output format — pull requests are welcome.

---

## Licence

MIT. Use it, fork it, adapt it.
