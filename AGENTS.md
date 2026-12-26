# Forma

Level: Installed by others

Use `KofTwentyTwo/standards` on `main` at `~/.local/share/standards`. For a fresh copy, run `git clone --depth 1 --branch main git@git.kof22.com:KofTwentyTwo/standards.git ../kof-standards` in bash.
Read `CORE.md`, `practice/agents.md`, `code/README.md` and `practice/changes.md`. For the files you change, see `code/typescript.md`.

## Commands

```bash
npm ci && npm run build && npm test && npm run lint
```

## Map

`packages/` contains the publisher workspaces. `action/` exposes publishing to CI.

## Traps

Check Markdown conversion without writing to a live Confluence space. Keep the CLI and action inputs aligned.

## Differences

The forge names `develop` as the default branch. Use it as the base for new work unless the project specifies a different target.
