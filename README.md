# opencode-subagent-preview

OpenCode Desktop V2 plugin that adds a collapsible live preview of parallel subagents above the composer (`ComposerPill`) and in a dockable side/bottom panel.

## What it does

- **Composer pill above the prompt:** Appears when a session has 2 or more subagents (configurable to show for 1 too). Shows running/total counts with a pulsing indicator while active, or done/failed summary once finished.
- **Collapsible preview popover:** Click the pill to see every child and nested subagent with live status, elapsed timer, recent tool calls, and the latest output tail. Active subagents auto-expand (up to 2) and click-to-open jumps straight into any subagent's tab.
- **Dockable side/bottom panel:** Click the pin icon in the popover (or run `/subagents`) to keep the live collapsible list open beside or below the timeline while you work.
- **Settings:** Configure under **Settings > General > Subagent preview** (enable/disable, keep finished subagents, show for single subagent).

## Development

```bash
bun install
bun run typecheck
bun test
bun run build
```

## Local install

Add the local directory to `~/.config/opencode/opencode.json`:

```jsonc
{
  "plugins": [
    "/Users/charlie/code/opencode-subagent-preview"
  ]
}
```
