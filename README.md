# menace-lab

A modding reference and toolkit for **MENACE** (Overhype Studios), maintained against
**game version v0.7.14+20743** (IL2CPP dump hash `54aa8902c33cb03a…`).

This repository exists so that vanilla game data, schemas, and modding-tool fixes are
available in one queryable place — for humans and for AI assistants working on mod
projects. It contains **no game assets** (no models, textures, audio, or binaries):
only extracted numeric/text template data, generated schemas, and tool source code.

## Contents

```
data/extracted/     Vanilla template data extracted in-game (76 template types + references)
schemas/            schema.json regenerated for v0.7.14, plus the prior (March) schema for diffing
tools/              Repaired diff_schemas.py and related helper scripts
modkit/             Fixed source files for the Menace Modkit (armored DataExtractorMod.cs)
modpacks/           Hand-authored modpack manifests (experiments and working mods)
```

## Status log

- Extractor updated for v0.7.14: regenerated schema, added VirtualQuery-guarded memory
  reads, runtime-junk skip list. Full extraction: **76/79 types, 7,105 instances, 0 faults.**
- `diff_schemas.py` repaired (handles both enum storage shapes, diffs embedded classes).
- Squad-size research: vanilla ceiling is 9 elements (spiderlings, drones, player squads);
  values ≥ 15 produce per-frame `Element.Update` NREs. Exact wall between 10–14, TBD.

## Credits & licensing

- Tool source in `modkit/` and `tools/` is derived from
  [p0ss/MenaceAssetPacker](https://github.com/p0ss/MenaceAssetPacker) (GPL-3.0).
  This repository is licensed **GPL-3.0** accordingly — see `LICENSE`.
- Extracted game data in `data/` describes content that is **© Overhype Studios**.
  It is shared as a community modding/interoperability reference. This project is not
  affiliated with or endorsed by Overhype Studios or Hooded Horse. If a rights holder
  objects to any material here, it will be removed on request.

Maintained by Maemae.
