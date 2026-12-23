# Night Shift

An experiment in proactive AI agents: what useful work can an agent discover and complete while its user sleeps?

Night Shift is a project-agnostic [Agent Skill](https://agentskills.io/) that asks an agent to identify worthwhile tasks from authorized context, work within clear boundaries, verify results, and prepare a concise morning report. Unlike a task queue, a predefined backlog is optional.

## Try it

Read [SKILL.md](SKILL.md), copy its contents into your agent, or place the folder in a skills directory supported by your agent. Start with a small, explicit scope and ask it to run Night Shift until a defined stopping time.

This is an instruction skill, not a background service or permission system. It needs a host with appropriate tools and unattended execution support for a real overnight run. It does not grant access, schedule jobs, or bypass the host's safeguards. Results vary by agent and environment.

## Install

The skill is listed on [skills.sh](https://skills.sh/interstellarnerd8760/night-shift/night-shift). To install it into a compatible agent:

```sh
npx skills add InterstellarNerd8760/night-shift --skill night-shift
```

Claude Code also has a community marketplace manifest in this repository (requires a recent Claude Code supporting a root-level skill):

```text
/plugin marketplace add InterstellarNerd8760/night-shift
/plugin install night-shift@westonrosch-night-shift
```

The Claude marketplace manifest is provided for testing; it is not an official Anthropic directory listing. The skills.sh/Codex installation was verified; other clients have not been exercised end to end.

## Inspiration

Existing overnight workflows helped shape the experiment: [Ralph](https://github.com/snarktank/ralph), [Nightcrawler](https://github.com/thebasedcapital/nightcrawler), [Overnight Agents](https://github.com/grundwerk/overnight-agents), and [AWIS](https://github.com/tongriyaotxt/AWIS). Night Shift focuses on autonomous task discovery, bounded execution, and useful handoffs. It is experimental; no comparative benchmark or guaranteed outcome is claimed.

By Weston Rosch · [westonrosch.com](https://westonrosch.com/)
