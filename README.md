# CCMS skills

The official skills and Claude plugin for [CCMS](https://ccms.build), a website engine made for AI agents.

| Skill | What it does |
| --- | --- |
| [`ccms`](skills/ccms/SKILL.md) | Builds a new website, shows what CCMS can do and connects CCMS |
| [`ccms-manage`](skills/ccms-manage/SKILL.md) | Runs a site's forms, shop, booking, newsletters and statistics |

## Install

In Claude Code, the plugin adds the skills and the connection to CCMS Admin:

```sh
claude plugin marketplace add CehlinSolutions/ccms-skills
claude plugin install ccms@ccms
```

Then run `/mcp`, choose `ccms` and sign in. You approve the assistant in CCMS Admin, and can take the approval back there.

In other assistants that read the open [Agent Skills](https://agentskills.io) format, copy the folders in `skills/` to where the assistant keeps its skills, and add `https://api.ccms.build/connect/v1/mcp` as a remote MCP server.

## Try it

- `I want to ccms.build a new website!`
- `ccms.build help`

## Changes

This repository is a copy. The source is kept with CCMS Admin, where every tool and command the skills name is tested against the real ones. Tell us what is wrong at hello@ccms.build.

MIT license. CCMS Core has its own license: https://ccms.build/license
