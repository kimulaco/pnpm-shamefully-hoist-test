## Overview

Docs say the default for `shamefullyHoist` is `false`, but this repo shows that omitting the setting vs explicitly setting `shamefullyHoist: false` can change whether `node_modules` contains top-level symlinks for dependencies beyond direct dependencies after `pnpm install`.

## Differences by directory

### `shamefullyHoist_default/`

- `pnpm-workspace.yaml`: empty (no config)
- `node_modules/`:
  - symlinks for many non-direct dependencies are present at the top level (e.g. `react`, `chalk`, `wrap-ansi`)

<img src="./screenshots/shamefullyHoist_default_node_modules.png" width="304" height="447">

### `shamefullyHoist_false/`

- `pnpm-workspace.yaml`: `shamefullyHoist: false`
- `node_modules/`:
  - top-level contains only direct dependencies (e.g. `ink`), without symlinks for many transitive dependencies

<img src="./screenshots/shamefullyHoist_false_node_modules.png" width="304" height="113">
