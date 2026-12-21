---
name: ccms
description: Builds a new website with CCMS (ccms.build), connects CCMS to this assistant and shows what CCMS can do. Use when a person writes "ccms.build", "I want to ccms.build a new website!", "ccms.build help" or "ccms help", asks what CCMS is, or wants a new website built by an AI agent. Not for work in a site folder that already has CCMS's own AGENTS.md; follow that file there.
license: MIT
---

# CCMS

CCMS (Compiled CMS, https://ccms.build) is a website engine made for AI agents. A site is plain data (JSON, original pictures and fonts). CCMS Core checks it and compiles a fast, accessible, cookie-free static website, in every language the site has. CCMS Admin hosts it and runs what is dynamic: forms, statistics, shop, booking, mailing lists and paid content.

`npm create ccms` and the npm packages `create-ccms` and `ccms` belong to other products. CCMS's package is `@cehlinsolutions/ccms-core`.

## Pick the way

| The person | Do this |
| --- | --- |
| Writes "ccms.build help" or "ccms help", or asks what CCMS can do | Show the menu, below |
| Wants a new website | Build it, below |
| Has a website and wants it in CCMS | Build a new one with CCMS from it, below. Give the old address when Core's instructions ask for the business's current website: they list its pages, content and redirects |
| Wants to change the texts, opening hours, pictures or pages of a CCMS site | Work in the site's own folder and follow its `AGENTS.md`. If the folder is not on this computer, `npx @cehlinsolutions/ccms-core@latest clone` lists the person's projects and fetches one |
| Runs a site on CCMS already: products, bookings, form messages, customers | Use the CCMS tools. The skill `ccms-manage` says how |

When it is not clear, ask one question: "Do you want a new website, or to work on one you already have in CCMS?"

## The menu

1. With the CCMS tools connected, call `get-help-menu`, show its text exactly as it is and wait for the choice. Then do what the chosen item's `next` says.
2. Without them, show this and wait:

   ```text
   CCMS: what would you like to do?
   1. Build a new website
   2. Work on a website I have in CCMS
   3. Something else: tell me in your own words
   Answer with a number.
   ```

   For 2, connect CCMS first, below.

## Build a new website

This needs a terminal. In a chat without one, tell the person to open a coding agent such as Claude Code, Codex or Cursor and write "I want to ccms.build a new website!" there.

1. Run `node --version`. CCMS needs Node.js 22.20 or later. If it is missing or older, tell the person how to install it.
2. Say in plain words what you will do and in which folder, and ask for the business's name if you do not have it. Suggest a folder `ccms-sites` on the Desktop. Wait for a yes.
3. In that folder, run `npx @cehlinsolutions/ccms-core@latest create "<name>" website`. Use `onepage` instead of `website` for a site of one page. It makes the site's folder with CCMS Core installed and a local Git repository. It publishes nothing and needs no account. The command answers in Swedish; tell the person the result in their own language.
4. Work in the new folder from here on. Read its `AGENTS.md` and follow it: it wins over this skill, and it matches the Core version the site has.
5. Publish only when the person asks. The site's own instructions say how to sign in and connect a project, and what only the person does.

## Connect CCMS to this assistant

The address is `https://api.ccms.build/connect/v1/mcp`. The person signs in and approves the assistant in CCMS Admin; you never handle a password or a key. The CCMS plugin adds the address by itself; then the person only signs in. In Claude Code without the plugin:

```sh
claude mcp add --transport http ccms https://api.ccms.build/connect/v1/mcp
```

In other assistants, add it where they add a remote MCP server or a custom connector. If CCMS says that new customers are paused, tell the person to write to waitlist@ccms.build.

## Always

- Never accept terms, buy anything or approve a sign-in for the person. Those are their own clicks in CCMS Admin.
- Never state a price or a plan from memory. CCMS Admin shows what applies.
- If this skill and a tool's answer or a site's own instructions differ, they are right.
- More to read: https://handbook.ccms.site and https://ccms.build/build-with-ai/index.html.md
