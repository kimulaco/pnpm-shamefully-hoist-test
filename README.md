## Overview

Docs say the default for `shamefullyHoist` is `false`, but this repo shows that omitting the setting vs explicitly setting `shamefullyHoist: false` can change whether `node_modules` contains top-level symlinks for indirect dependencies (dependencies of dependencies) after `pnpm install`.

## Differences by directory

### `shamefullyHoist_default/`

- `pnpm-workspace.yaml`: empty (no config)
- `node_modules/`:
  - symlinks for many indirect dependencies (dependencies of dependencies) are present at the top level (e.g. `react`, `chalk`, `wrap-ansi`)
  
  <img src="./screenshots/shamefullyHoist_default_node_modules.png" width="304" height="447">

- Import an indirect dependency (dependency of a dependency) without declaring it (`chalk`)
  
  ```bash
  ❯ node index.js
  Hello, world!
  ```

### `shamefullyHoist_false/`

- `pnpm-workspace.yaml`: `shamefullyHoist: false`
- `node_modules/`:
  - top-level contains only direct dependencies (e.g. `ink`), without symlinks for indirect dependencies (dependencies of dependencies)
  
  <img src="./screenshots/shamefullyHoist_false_node_modules.png" width="304" height="113">
- Import an indirect dependency (dependency of a dependency) without declaring it (`chalk`)
  
  ```bash
  ❯ node index.js
  Error [ERR_MODULE_NOT_FOUND]: Cannot find package 'chalk'
  code: 'ERR_MODULE_NOT_FOUND'
  ```