# AGENTS.md — athan-core-ts

Public TypeScript port of `athan-core-java`, which is the source of truth for prayer times, Qibla and Hijri conversion.
Used by `athar-web` and `athar-mobile-app`. Details and usage: `README.md`.

## Ground rules

- Change the calculation in `athan-core-java` first, then mirror it here. Never let the two ports diverge.
- Pure and stateless, no runtime dependencies. Must also run on Hermes (React Native).
- New or changed calculations need reference tests against the Java values.

## Checks

`npm run typecheck && npm test` (Node >= 22). `npm run drift` compares against the live API and needs network access.
A pushed `v*` tag starts the publish workflow: only on explicit request.
