# Repository Guidelines

## Project Structure & Module Organization
- `back-end/` contains the Deno API, organized by `routes/`, shared `types/`, and reusable `utils/`. Entry point is `index.ts`, with tasks defined in `deno.json`.
- `front-end/` houses the React SPA. Source files live in `src/`, static assets in `public/`, and build artifacts in `out/` (generated). Shared generated types flow between both directories.
- Environment templates sit alongside each service; create `.env` files per directory to mirror Render deployments.

## Build, Test, and Development Commands
- Back end dev server: `cd back-end && deno task dev` (watches and reloads). Production parity: `deno task start`.
- Front end dev loop: `cd front-end && npm install` once, then `npm run dev` to watch Sass, TypeScript, and the build script; `npm run build && npm run serve` for a static preview.
- Static assets: `npm run statics` regenerates `out/` from `public/` when you need a one-off update.

## Coding Style & Naming Conventions
- TypeScript everywhere with strict configs (`deno.json` and `front-end/tsconfig.json`). Prefer named exports and PascalCase for React components, camelCase for utilities.
- Deno formatting rules disable semicolons and prefer single quotes; run `deno fmt` before committing back-end work.
- Front-end linting uses ESLint with `@typescript-eslint` plus import sorting; keep imports auto-sorted and avoid default exports unless required.

## Testing Guidelines
- Run `deno task check` in `back-end/` to execute type-checking and Deno tests (`*_test.ts` colocated with source). Add new tests beside the code they cover.
- Front-end relies on TypeScript and lint checks (`npm run check`). When adding runtime tests, prefer Deno or Playwright under `front-end/tests/` and wire them into the `check` script.

## Commit & Pull Request Guidelines
- Follow existing history: concise, imperative summaries under ~60 chars (e.g., `Fix cabins showing up on wrong festival`). Reference issue IDs when applicable.
- PRs should link the relevant `bd` issue, outline functional changes, call out migrations or env updates, and include screenshots/GIFs for UI tweaks. Confirm lint/tests in the description.

## Issue Tracking with bd (beads)

**IMPORTANT**: This project uses **bd (beads)** for ALL issue tracking. Do NOT use markdown TODOs, task lists, or other tracking methods.

### Why bd?

- Dependency-aware: Track blockers and relationships between issues
- Git-friendly: Auto-syncs to JSONL for version control
- Agent-optimized: JSON output, ready work detection, discovered-from links
- Prevents duplicate tracking systems and confusion

### Quick Start

**Check for ready work:**
```bash
bd ready --json
```

**Create new issues:**
```bash
bd create "Issue title" -t bug|feature|task -p 0-4 --json
bd create "Issue title" -p 1 --deps discovered-from:bd-123 --json
```

**Claim and update:**
```bash
bd update bd-42 --status in_progress --json
bd update bd-42 --priority 1 --json
```

**Complete work:**
```bash
bd close bd-42 --reason "Completed" --json
```

### Issue Types

- `bug` - Something broken
- `feature` - New functionality
- `task` - Work item (tests, docs, refactoring)
- `epic` - Large feature with subtasks
- `chore` - Maintenance (dependencies, tooling)

### Priorities

- `0` - Critical (security, data loss, broken builds)
- `1` - High (major features, important bugs)
- `2` - Medium (default, nice-to-have)
- `3` - Low (polish, optimization)
- `4` - Backlog (future ideas)

### Workflow for AI Agents

1. **Check ready work**: `bd ready` shows unblocked issues
2. **Claim your task**: `bd update <id> --status in_progress`
3. **Work on it**: Implement, test, document
4. **Discover new work?** Create linked issue:
   - `bd create "Found bug" -p 1 --deps discovered-from:<parent-id>`
5. **Complete**: `bd close <id> --reason "Done"`

### Auto-Sync

bd automatically syncs with git:
- Exports to `.beads/issues.jsonl` after changes (5s debounce)
- Imports from JSONL when newer (e.g., after `git pull`)
- No manual export/import needed!

### MCP Server (Recommended)

If using Claude or MCP-compatible clients, install the beads MCP server:

```bash
pip install beads-mcp
```

Add to MCP config (e.g., `~/.config/claude/config.json`):
```json
{
  "beads": {
    "command": "beads-mcp",
    "args": []
  }
}
```

Then use `mcp__beads__*` functions instead of CLI commands.

### Important Rules

- ✅ Use bd for ALL task tracking
- ✅ Always use `--json` flag for programmatic use
- ✅ Link discovered work with `discovered-from` dependencies
- ✅ Check `bd ready` before asking "what should I work on?"
- ❌ Do NOT create markdown TODO lists
- ❌ Do NOT use external issue trackers
- ❌ Do NOT duplicate tracking systems

For more details, see README.md and QUICKSTART.md.
