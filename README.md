# pi-cost

Cost report extension for pi.

## Install

```bash
pi install npm:@ravshansbox/pi-cost
```

Add `-l` to install it in project settings.

## Usage

Pi loads the extension from `./index.ts`. Run `/cost` in the TUI to open the cost report UI above the editor, then use the tabs to switch between day, week, month, and all views. In other modes, `/cost` shows an error instead.

For example, run `/cost`, inspect the `week` tab for provider totals, and press `Backspace` on a selected provider to remove that provider's assistant messages from session logs, including mapped multi-provider entries such as Claude Multi.

## Development

```bash
pnpm install
pnpm run check
```

## Releases

A push to `main` that passes the release checks creates a release, even for docs or CI changes. Features and breaking changes keep their usual version bumps; other changes get a patch release. Rapid pushes can be combined into one release.
