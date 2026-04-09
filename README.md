# dotdiscover

A Claude Code skill for solidifying ideas before writing specs.

**`/discover`** guides you through a structured discovery session — from vague idea to a clear direction — and outputs a markdown report ready for spec writing.

## What it does

```
/discover
  ↓
Interactive Q&A (problem → ideas → direction → rough design)
  ↓
discovery-YYYYMMDD.md
```

No competitive research. No tech stack decisions. Just clarity.

## Phases

| Phase | What happens |
|-------|-------------|
| 1. Hearing | Understand the problem and who it's for |
| 2. Diverge | Expand into 3–5 solution candidates |
| 3. Converge | Narrow to 1–2 directions with reasoning |
| 4. Rough design | List core features and define scope out |
| 5. Report | Output `discovery-YYYYMMDD.md` |

## Install

```bash
cp commands/discover.md ~/.claude/commands/discover.md
```

Then in Claude Code:

```
/discover
```

## Output format

```markdown
# Discovery Report — YYYY-MM-DD

## Problem & Background
## Solution Approach
## Direction & Rationale
## Core Features (overview)
## Out of Scope
## Next Steps
```

## Philosophy

- One or two questions at a time — no overwhelming
- Diverge before converging
- Competitive research and tech selection are out of scope (use other tools for those)
- Always ends with a real file, not just a chat summary

## License

MIT
