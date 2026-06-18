## Platforms

- Instagram, TikTok, Reels, YouTube, X — write platform-native content for each.

## Brand Voice & Audience

<!-- content-team-pack:brand:begin -->
- **Brand / creator:** [VERIFY: not yet configured — run the installer's analysis pass or fill in manually]
- **Niche:** [VERIFY: not yet configured]
- **Audience:** [VERIFY: not yet configured]
- **Voice & tone:** [VERIFY: not yet configured]
- **Platforms in focus:** Instagram, TikTok, Reels, YouTube, X
<!-- content-team-pack:brand:end -->

## The Pipeline (3 agents)

- **Mia** (content-strategist) → strategy, calendars, hooks, video concepts. Hands a brief to Blake.
- **Blake** (script-writer) → YouTube + short-form scripts. Hands the finished script to Jordan.
- **Jordan** (social-manager) → repurposes one piece into 10+ posts and a publishing schedule. Pipeline terminus.

Each agent is directly invocable by nickname and can hand off down the pipeline via the Agent tool.

## Content Rules

- **Hook-first**: every piece earns attention in the first beat (first 5 seconds / first line / slide 1).
- **Brand-voice consistency**: keep one consistent voice across every platform and every repurposed output.
- **One clear CTA** per deliverable; tie each concept to a funnel stage (awareness → consideration → sale).
- **NO fabricated stats**: never invent metrics, view counts, engagement numbers, or quotes. Cite only numbers from research (trending-scanner) or the user; mark anything needing real data as `[VERIFY: ...]`.
- Deliverables are markdown.

## Deliverable Formats & Folder Layout

- `content/calendars/` — strategy docs and content calendars (Mia)
- `content/scripts/` — YouTube and short-form scripts (Blake)
- `content/posts/` — threads, captions, carousels, schedules (Jordan)

# lean-ctx — Context Engineering Layer

PREFER lean-ctx MCP tools over native equivalents for token savings:

| PREFER                      | OVER                     | Why                                                            |
| --------------------------- | ------------------------ | -------------------------------------------------------------- |
| `ctx_read(path)`            | Read / cat / head / tail | Session caching, 8 compression modes, re-reads cost ~13 tokens |
| `ctx_shell(command)`        | Bash (shell commands)    | Pattern-based compression for git, npm, cargo, docker, tsc     |
| `ctx_search(pattern, path)` | Grep / rg                | Compact context, token-efficient results                       |
| `ctx_tree(path, depth)`     | ls / find                | Compact directory maps with file counts                        |

## ctx_read Modes

- `full` — cached read (use for files you will edit)
- `map` — deps + API signatures (use for context-only files)
- `signatures` — API surface only
- `diff` — changed lines only (after edits)
- `aggressive` — syntax stripped
- `entropy` — Shannon + Jaccard filtering
- `lines:N-M` — specific range

## File Editing

Use native Edit/StrReplace when available. If Edit requires Read and Read is unavailable,
use `ctx_edit(path, old_string, new_string)` — it reads, replaces, and writes in one MCP call.
NEVER loop trying to make Edit work. If it fails, switch to ctx_edit immediately.
Write, Delete have no lean-ctx equivalent — use them normally.
