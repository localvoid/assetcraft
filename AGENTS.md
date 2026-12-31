# assetcraft

TypeScript library for managing static web assets.

## File Structure

```
README.md
src/
  manifest.ts   # Manifest types, constants, and `importManifests` helper
  manifest/
    build.ts    # ManifestBuilder
    diff.ts     # diffManifests, isEqualManifestEntry
    prune.ts    # pruneDir, collectManifestPaths
    validate.ts # validate/parse manifest entries
  deploy.ts     # prepareDeploy (plan+persist+embed + DeployFile types)
  file.ts       # FileSystem utils
  compress.ts   # Compression utils
  http.ts       # Cache-Control / response header helpers
```

## Commands

- `bun lint` - Type-aware lint + type check (typeAware/typeCheck in bunfig.toml)
