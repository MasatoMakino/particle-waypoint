# AGENTS.md

This file provides guidance to AI coding agents when working with code in this repository.

## Commands

Run git on the host. Run pnpm and the package scripts in the DevContainer:

```bash
devcontainer up --workspace-folder .
devcontainer exec --workspace-folder . pnpm install --frozen-lockfile
devcontainer exec --workspace-folder . pnpm test
devcontainer exec --workspace-folder . pnpm run coverage
devcontainer exec --workspace-folder . pnpm run build
```

Each worktree has its own DevContainer. In a new worktree, run `devcontainer up --workspace-folder .` once before the other commands.

For the container design, see [.devcontainer/DESIGN.md](.devcontainer/DESIGN.md).
