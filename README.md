# arrmatura-configs

arrmatura-configs holds the base `tsconfig` and Biome configs that the projects in `~/Projects` share. It has no code and no dependencies, so every project, a lib that arrmatura-support depends on included, can list it.

## Use

A project lists it as a devDependency and extends its files by package name. Both `tsc` and Biome resolve the name through `node_modules`:

```jsonc
// package.json: a lib uses "file:../arrmatura-configs"
"devDependencies": { "arrmatura-configs": "file://../../libs/arrmatura-configs" }

// tsconfig.json
"extends": "arrmatura-configs/tsconfig.json"

// biome.json
"extends": ["arrmatura-configs/biome.base.json"]
```

No `exports` map: an added one must list each file, or both tools stop resolving it.

## Files

| File | Purpose |
| --- | --- |
| `tsconfig.json` | Strict ESNext + DOM, bundler resolution, no emit. Projects add `include`, `types` and their own options. |
| `biome.base.json` | Biome settings every project shares: VCS ignore files, 2-space 120-column format, the house lint rules. A project's `biome.json` lists it in `extends` and keeps only `files.includes`, `overrides` and the rules of its own architecture (`useImportExtensions`, `noRestrictedImports`). Not named `biome.json`: Biome would take it for a second root config. Every project pins `@biomejs/biome` `^2.6.10` locally, so every key must load in that version. |
| `function-named-after-file.grit`, `biome-manifest.json` | The GritQL lint rule `functionNamedAfterFile`, which `biome.base.json` enables as a plugin: a file exports at most one function, and its name is the file's ([Code Folder structure](../arrmatura-web/skills/arrmatura/docs/code-folders.md)). It warns for now, and becomes an error once every project is clean. Biome resolves a package plugin through the manifest (`exports.biome`, Biome 2.6+). Only the single-file part of the structure fits a lint rule: `check:folders` holds the rest (homes, one call site). |
| `biome.node-boundary.json` | Opt-in second base: the [Node.js boundary](../arrmatura-support/README.md#nodejs-boundary) as a `noRestrictedImports` rule. A project that imports Node through arrmatura-host lists it after `biome.base.json` in `extends`. An `overrides` entry that sets `noRestrictedImports` replaces it, so that entry repeats the pattern. |

## Gotchas

- Never set `formatter.expand` in `biome.base.json`: an explicit `"auto"` re-wraps every `package.json` npm writes.
- A key unknown to a project's Biome version breaks that project: check each new key against `^2.6.10`.
- `biome.json` here is this repo's own lint config, not a shared one.
