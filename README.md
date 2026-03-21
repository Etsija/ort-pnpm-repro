# ORT PNPM Repro

This repository reproduces ORT issue [#11382](https://github.com/oss-review-toolkit/ort/issues/11382),
where the Node / PNPM analyzer fails with:

```text
The following references do not actually refer to packages
```

The reproduction target is based on the dependency graph shape seen in DigiTransit-v2, but reduced into
a smaller standalone repository.

It intentionally uses:

- PNPM lockfile v9
- `node-linker=hoisted` in `.npmrc`
- a peer-heavy Expo / React Native dependency graph
- peer-qualified package IDs in `pnpm-lock.yaml`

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

## Observed failure

ORT fails in `DependencyGraphBuilder.checkReferences()` with a large set of package references like:

- `NPM::expo-router:55.0.7`
- `NPM::react-native:0.83.2`
- `NPM::graphql-request:7.4.0`
- `NPM:@testing-library:react-native:13.3.3`

while PNPM lockfile entries use peer-qualified package IDs. The current hypothesis is that ORT creates
plain package references, but the hoisted PNPM lockfile resolves many packages to qualified package nodes,
and those no longer match.

## Next step

The next task for this repository is minimization: remove as many dependencies as possible while keeping
the failure reproducible, with special attention to whether `.npmrc` alone is the critical trigger.
