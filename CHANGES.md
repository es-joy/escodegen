# CHANGES for `@es-joy/escodegen`

## 5.0.2

- fix: support Node ^20.19.0 || ^22.13.0 || >=24
- chore: update jsdoccommen, estree, devDeps.

## 5.0.1

- fix(types): create overloads for `generate`
- docs: update README

## 5.0.0

BREAKING CHANGES:
- ESM only
- Requires Node ^22.16.0 || >=24.0.0

- chore: update to @es-joy/esutils; update @es-joy/jsdoccomment; bundle @types/estree

## 4.2.0

- feat: allow `format.json` to stringify output keys as JSON and
    force template literals to plain double-quoted strings if
    sufficiently simple

## 4.1.0

- perf: reduce package size by avoiding map files in dist

## 4.0.3

- fix: add `@es-joy/jsdoccomment` for types to deps.

## 4.0.2

- fix: add `@es-joy/jsdoccomment` for types to devDeps.

## 4.0.1

- fix: provide `default` in `package.json` `exports`

## 4.0.0

- feat: add TS support
- chore: update optionator, estraverse, source-map, and devDeps.

## 3.5.1

- fix: avoid parentheses around `Property` or multiline blocks

## 3.5.0

- feat: for TypeScript-flavored JSDoc type casts, ensure following expression
    wrapped in parentheses

## 3.4.1

- fix: ensure JSDoc blocks are followed by two newlines to avoid accidental
    associations

## 3.4.0

- feat: process any `jsdocBlocks` on `Program`

## 3.3.2

- chore: stop minifying Node build

## 3.3.1

- fix: for `jsdoc` on statements or expressions

## 3.3.0

- feat: check for `jsdoc` on statements or expressions

## 3.2.1

- fix: attempt to fix stale `dist` files

## 3.2.0

- feat: allow supplying own `CodeGenerator` factory

## 3.1.1

- fix: `exports` for `import` and `browser`

## 3.1.0

- feat: export `version` and export `browser: false` for Node
- chore: switch to `@es-joy/estraverse`

## 3.0.2

- fix: ESM `exports` paths

## 3.0.1

- docs: fix install target

## 3.0.0

Initial fork of [`escodegen`](https://github.com/estools/escodegen).

- feat: ESM
- chore: update `estraverse`, `optionator`, `esutils`, optional `source-map`
    and devDeps.
- chore: Restore `optionator` to a regular dep. (used in published binary file)
- chore: Drop unused `semver`, `minimist`
- chore: Drop `bluebird` in favor of ES Promises
