# Content Creator Pack

**Your AI-powered content team that never sleeps.**

A strategy → script → distribution content team for Claude Code. Three agents work as a pipeline: one plans the strategy, one writes the script, and one fans it out into posts across every platform. Each agent is an expert in its stage and carries a dedicated skill. They cover **Instagram, TikTok, Reels, YouTube, and X**.

## Install

Install into the current directory (or pass a target path):

```bash
# macOS / Linux
curl -fsSL https://content.leonard.solutions | bash

# or clone-free, into a specific project
curl -fsSL https://raw.githubusercontent.com/LeonardM01/content-team-pack/main/install.sh | bash -s -- ~/projects/my-brand
```

```powershell
# Windows (PowerShell)
irm https://raw.githubusercontent.com/LeonardM01/content-team-pack/main/install.ps1 | iex
```

The installer downloads the pack, merges the three agents and their skills into your project's `.claude/`, adds a filtered `.mcp.json`, and appends a **Content Creator Pack** block to your `CLAUDE.md`. If the Claude CLI is installed, it then runs a one-time **brand analysis** pass that fills in the Brand Voice & Audience section from your project files.

- **Existing files always win** — re-running never overwrites your edits. To change a choice, delete the relevant file and re-run.
- **MCP selection** (bash) — pick which servers to enable (`context7`, `figma`) interactively, or set `CONTENT_TEAM_MCPS=context7` / `none` / `all`.
- **Non-interactive:** `CONTENT_TEAM_NONINTERACTIVE=1 bash install.sh`. Run `bash install.sh --help` for all options.

## The Team

| Nickname | Agent | Role | Skill |
| -------- | ----------------- | ------------------------------------------------- | ----------------- |
| Mia | content-strategist | Strategy, calendars, hooks, video concepts, funnels | trending-scanner |
| Blake | script-writer | YouTube + short-form scripts, hooks, production bibles | script-formatter |
| Jordan | social-manager | Repurposing into 10+ posts, publishing cadence | thread-maker |

- **Mia** finds what's hot with `trending-scanner` and turns business goals into content plans.
- **Blake** writes the script and formats it for production with `script-formatter`.
- **Jordan** repurposes one piece into many platform-native posts with `thread-maker`.

## Pipeline

```
Mia (strategy)  ──►  Blake (script)  ──►  Jordan (distribution)
content-strategist   script-writer        social-manager
trending-scanner     script-formatter     thread-maker
```

Content flows downstream: Mia hands a brief to Blake, Blake hands a finished script to Jordan, and Jordan ships the distribution plan. Jordan is the terminus — the pipeline ends with posts ready to publish.

## How to Use

You have two ways to work with the team:

**Invoke an agent directly** by nickname when you only need one stage:

- "Hey Mia, build me a 30-day launch strategy for my SaaS on X and YouTube."
- "Blake, write a 10-minute YouTube script from this outline."
- "Jordan, turn this script into a Twitter thread and IG carousel."

**Start at the top and let them hand off** when you want the full pipeline. Give Mia the goal and let the work flow Mia → Blake → Jordan automatically — strategy becomes a script becomes a week of posts, with no manual relay in between.

## Where Deliverables Land

By default, each agent writes markdown into the `content/` folder:

- `content/calendars/` — strategy docs and content calendars (Mia)
- `content/scripts/` — YouTube and short-form scripts (Blake)
- `content/posts/` — threads, captions, carousels, and publishing schedules (Jordan)

## Ground Rules

- Hook-first writing — earn attention in the first beat.
- One consistent brand voice across every platform.
- One clear CTA per deliverable, tied to a funnel stage.
- No fabricated stats — numbers come from research or from you.
