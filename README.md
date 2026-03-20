# ORT PNPM Repro

This repository is a minimal reproduction candidate for ORT's PNPM analyzer issue where
dependency references are treated as "not actually refer[ring] to packages".

It intentionally uses:

- PNPM lockfile v9
- a peer-qualified importer reference: `graphql-request@7.4.0(graphql@16.13.1)`
- matching `packages` and `snapshots` sections

Files:

- `package.json`
- `pnpm-lock.yaml`

Suggested ORT check:

```bash
ort analyze -i /home/jyrki/projects/ort-pnpm-repro
```

If ORT does not fail on this reduced case, the next step is to add one more peer-heavy package such as
`@tanstack/react-query` or `expo-router` and regenerate / adjust the lockfile until the failure appears.
