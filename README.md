# ORT PNPM Repro

This repository reproduces ORT issue [#11382](https://github.com/oss-review-toolkit/ort/issues/11382),
where the Node / PNPM analyzer fails with:

```text
The following references do not actually refer to packages
```

The reproduction started from the dependency graph shape seen in
[DigiTransit-v2](https://github.com/Etsija/DigiTransit-v2) and was then minimized
step by step into a much smaller standalone repository.

It intentionally uses:

- PNPM lockfile v9
- `node-linker=hoisted` in `.npmrc`
- a minimal Expo / React Native dependency set
- the lockfile topology produced by PNPM hoisting

Files:

- `.npmrc`
- `package.json`
- `pnpm-lock.yaml`

## Current finding

The decisive change was adding:

```ini
node-linker=hoisted
```

Before that change, the same dependency set was a PASS. After regenerating the lockfile with
`node-linker=hoisted`, ORT started failing immediately.

This strongly suggests that the bug is not caused only by the declared dependencies in `package.json`,
but by the exact PNPM lockfile topology produced by hoisted node linking.

At the current minimization point, the failure still reproduces with only these direct dependencies:

- `expo`
- `expo-router`
- `react`
- `react-dom`
- `react-native`

Many other packages were removed during minimization and the failure still remained.

## Reproducing

1. Remove existing install artifacts if needed:

```bash
rm -rf node_modules pnpm-lock.yaml
```

2. Install dependencies:

```bash
pnpm install
```

3. Run ORT:

```bash
pnpm run ort:analyze
```

The script runs:

```bash
docker run --rm -i -v .:/work -w /work ghcr.io/oss-review-toolkit/ort analyze -i . -o .
```

If `analyzer-result.yml` already exists, either remove it first or run ORT with a fresh output directory.

The current `package.json` dependency set is intentionally minimal:

```json
{
  "dependencies": {
    "expo": "~55.0.3",
    "expo-router": "~55.0.3",
    "react": "19.2.0",
    "react-dom": "19.2.0",
    "react-native": "0.83.2"
  }
}
```

## Observed failure

ORT fails in `DependencyGraphBuilder.checkReferences()`.

The current hypothesis is that ORT creates plain package references, but the hoisted PNPM lockfile
produces package identities and graph relationships that ORT does not reconcile correctly.

## Interpretation

- The direct dependency set alone is not enough to trigger the bug.
- The same dependency set without `node-linker=hoisted` was a PASS.
- The same dependency set with `node-linker=hoisted` was a FAIL.
- The bug appears to depend on the lockfile / package graph topology produced by PNPM hoisting.
- The current repro no longer depends on the earlier larger dependency graph from
  [DigiTransit-v2](https://github.com/Etsija/DigiTransit-v2).

## Status

This repository is now a strong minimal repro candidate for ORT contributors.

Further minimization may still be possible, but the current state already demonstrates that the failure
does not require the larger DigiTransit-v2 dependency graph.
