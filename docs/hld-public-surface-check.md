# MDK Public Surface Check (HLD)

> **Version:** 0.3.0  |  **Date:** 2026-12-02  |  **Status:** Draft
>
> Two CI checks for MDK's npm packages: a types diff of everything they export, and a rule that packages import each other only through `exports`. Companion to the [Release and Deprecation Policy](./release-and-deprecation-policy.md).

---

## 1. Problem

The policy promises that a Stable interface doesn't break outside a MAJOR. Nothing checks that promise.

- **A contract can change by accident.** `createMdkClient(config, opts)` can gain a third argument in a refactor, by a person or a coding agent, and no reviewer is prompted to ask whether callers break.
- **The backend has no types to diff.** The 12 published backend packages are JavaScript with no `.d.ts` files and little JSDoc.
- `exports` **defines what is public, but it can be bypassed.** Node rejects an unlisted `@tetherto/pkg/sub/path`, but not a relative path into a sibling package or a type-only import.

**Scope:** every package published to npm, and only what each `exports` map exposes. Internal files need no types and can change freely. Private packages (device workers, tests, examples), non-type surfaces (schemas, the HTTP API, CLI flags, error codes) and behaviour are out of scope.

---

## 2. Solution

### 2.1 Types diff

1. **Get declarations for each** `exports` **subpath.** Backend: `tsc --allowJs --declaration --emitDeclarationOnly` on the entry files, into a temp directory. UI and `mdk-skill`: the `.d.ts` they already ship.
2. **Extract the surface.** `ts-morph` walks what each subpath exports and writes one sorted JSON report per package. A type the surface refers to is expanded in place; a file nothing on the surface refers to never appears. Members starting with `_` or tagged `@internal` are left out.
3. **Compare with the committed baseline** in `api-surface/<package>.json`. Any difference fails until the author runs `--update` and commits it, so the baseline diff in a pull request is the list of what changes for users.
4. **Classify the difference** and require a changelog entry for anything that isn't additive.

```json
{
  "package": "@tetherto/mdk-client",
  "entrypoints": {
    ".": {
      "createMdkClient": {
        "kind": "function",
        "params": [
          { "name": "config", "optional": true, "type": "any" },
          { "name": "opts", "optional": true, "keys": { "timeout": "number", "transport": "any" } }
        ],
        "returns": { "members": { "close": "() => Promise<void>", "listWorkers": "() => Promise<any>" } },
        "deprecated": null
      }
    }
  }
}
```

| Change | Class |
| --- | --- |
| Export, subpath, method or returned member removed or renamed; kind changed | Breaking |
| Parameter removed, reordered or inserted; option key removed | Breaking |
| Parameter type narrowed, return type widened, literal constant value changed | Breaking |
| Parameter appended, or option key added | Additive if typed optional, Breaking if typed required, Review if untyped |
| `any` replaced by a real type; any other type change | Review |
| Anything added that existing callers don't have to use | Additive |
| `@deprecated` tag added | Deprecation: needs an `MDK-DEP-NNNN` ID |

**This works on the code as it is.** Tested on `mdk-prv` at `efa5dd251` (v0.14.0) with the installed TypeScript 7.0.2: 11 of the 12 backend packages emit with no errors, each in under 0.2 s. With no JSDoc, the output still carries export names, parameter names and count, option keys, class methods and returned members. Most types are `any` today; the baseline records them as `any`, and every type added later becomes part of the diff.

Alternatives rejected: runtime reflection (can't see what a factory returns, has no types), hand-written `.d.ts` (drifts from the code), API Extractor (not built for CommonJS `export =`), a TypeScript rewrite (too large).

### 2.2 Import boundary rule

| Import | Allowed |
| --- | --- |
| Relative path that stays inside the importing package | Yes |
| Bare specifier matching a subpath in the target's `exports` map | Yes |
| Bare specifier to a subpath not in `exports`, including a JSDoc `import()` type | No |
| Relative path that lands in another package's directory | No |

If another package needs something, the owning package adds it to `exports`, which puts it in the baseline. Nothing can be depended on without being recorded.

One script enforces it by resolving every `require` and `import` against the target's `exports` map. A script rather than a lint rule, because the backend lints with `bfx-lint-js` and the UI with `oxlint`, and neither reads JSDoc types. Tests follow the same rule; root tooling (`docs/scripts/`, `test/`) gets an explicit allowlist.

A scan of the repository found no violation in the runtime code of any published package, so the rule can be turned on after the few fixes in [§3](#3-gaps-to-fix).

### 2.3 Commands and CI gates

| Command | Does |
| --- | --- |
| `npm run check:package-boundaries` | The import rule |
| `npm run check:api-surface` | Regenerates the report and compares it with the baseline |
| `npm run check:api-surface -- --update` | Accepts a change; the author commits the baseline |

Both checks take `--json` for CI summaries and coding agents. The scripts live in `scripts/api-surface/`.

```mermaid
flowchart TD
  PR["Pull request"] --> I{"Cross-package imports<br/>go through exports?"}
  I -->|"no"| F0["Fail: name the import"]
  I -->|"yes"| A{"Report equals<br/>committed baseline?"}
  A -->|"no"| F1["Fail: run --update<br/>and commit"]
  A -->|"yes"| B{"Baseline differs<br/>from the PR base?"}
  B -->|"no"| P["Pass"]
  B -->|"yes"| CL{"Class of<br/>the difference"}
  CL -->|"Additive"| P
  CL -->|"Breaking, Review,<br/>Deprecation"| Q{"Entry under Unreleased<br/>in CHANGELOG.md?"}
  Q -->|"no"| F2["Fail: name the<br/>missing entry"]
  Q -->|"yes"| O["Pass; baseline owners<br/>must approve"]
```

| Gate | Rule |
| --- | --- |
| Pull request | A new `api-surface` job in `ci.yml`, as in the diagram |
| Review | `CODEOWNERS` gives `api-surface/` named owners |
| Release | A `surface` check in `npm run release:check` against the previous tag. PATCH: identical. MINOR: no Breaking. MAJOR: every removal was marked deprecated in the previous MAJOR's final baseline |
| Experimental packages | Recorded, but the changelog and release rules don't block |
| Before `1.0.0` | Classification is advisory; the import rule and baseline equality block |

---

## 3. Gaps to fix

Found while testing. The first group blocks turning the checks on; the second makes them sharper.

| Gap | Where | Fix |
| --- | --- | --- |
| **Blocks the checks** | | |
| A type crosses packages without being exported | `KernelManager` from `@tetherto/mdk-kernel/lib/kernel.manager`: a JSDoc import in `app-runtime/lib/authority.js`, and 2 `TS2883` emit errors in `@tetherto/mdk-core` (`getKernel`, `startKernel`) | Export the type from the kernel |
| A test reaches into another package by relative path | `gateway/tests/unit/lib/shared-responses-forwarding.test.js` imports `app-runtime/lib/protocol` and a fixture | Expose them from `app-runtime` (as `mdk-worker/testing` does) or move the test |
| Root tooling reads package internals | 18 relative imports in `docs/scripts/` and `test/` into `app-runtime`, `gateway`, `mdk-worker` | Allowlist them in the script |
| `exports` maps list subpaths that look internal | `mdk-worker` (`./lib/module-context`, `./lib/worker-runtime`, `./lib/schema-subset`), `mdk-app-runtime` (`./lib/*`, `./bin/run-app.js`), `mdk-gateway` (`./workers/lib/*`, `./workers/http.node.wrk`), `mdk-core` (`./lib/*`) | Decide each before `1.0.0`: keep and accept the promise, or remove. After `1.0.0`, removal from a Stable package needs a MAJOR |
| No TypeScript at the root | `typescript` is hoisted from the CLI; `ts-morph` is only in `ui/` | Add both as root dev dependencies |
| **Sharpens the checks** | | |
| A vague JSDoc tag hides the shape | `createRawMdkClient` is tagged `@returns {object}`, so its 42 methods are emitted as `object` | Remove the tag or replace it with a `@typedef` |
| Constant values are widened to `string` | `ACTIONS` and the other maps in `@tetherto/mdk-protocol` | `Object.freeze(...)` or `/** @type {const} */`; both keep the literal values in the emit |
| Exported functions are mostly `any` | All backend packages | JSDoc on exported functions only. Store the `any` count per package in the baseline and let it only go down |
| The backend ships no types | All backend packages | Ship the emitted `.d.ts` and add a `types` condition to `exports` |
| The UI check is partial | `ui/scripts/check-api-surface.mts` covers 3 of 4 packages, names and kinds only, and isn't in any CI workflow | The new extractor replaces it and covers `react-devkit` |

---
