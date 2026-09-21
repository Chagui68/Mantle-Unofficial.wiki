# Port status

*Español: [Estado del port](es-Estado-del-Port)*

## Verified

| Check | Result |
|---|---|
| `:1.21.1-neoforge:compileJava` | passes, 0 errors |
| `:1.21.1-neoforge:build` | passes, produces jar + sources jar |
| Access transformer, validation enabled | passes |
| `:1.21.1-neoforge:runData` | passes — mod loads, 5 data providers run |

## Defects found and fixed

The tree already compiled when this work started. It would still not have run. Each of the three
faults below was invisible to the compiler and surfaced only by adding a check the build did not
previously perform.

### 1. The mod would never have loaded

The repository still shipped the Forge 1.20.1 `META-INF/mods.toml`. NeoForge 1.21 reads
`META-INF/neoforge.mods.toml`, and `processResources` was configured to expand *that* filename —
which did not exist. So `${loader_range}` and `${forge_range}` were never substituted, and the
metadata that did ship declared a dependency on `forge`.

Fixed by adding a correct `neoforge.mods.toml` (NeoForge schema, `type="required"`, `neoforge`
dependency) and removing the obsolete file.

### 2. `loaderVersion` pointed at the wrong version

It was set to the NeoForge range. It is the version of the **`javafml` language provider**, which
is on its own 4.x line. Loading failed with:

```
Mod File ... needs language provider javafml:21.1.77 or above to load
We have found 4.0.31
```

Fixed to `[4,)`. Nothing but an actual load test would have caught this — the value is a plain
string as far as compilation is concerned.

### 3. The access transformer was inert and stale

It was never registered in the `neoForge` block, so it was not applied at all. It was also
thoroughly out of date: all **60** of its entries used SRG names (`f_97726_`, `m_280092_`), which
Minecraft has not resolved since 1.20.2 moved to official Mojang mappings. With validation turned
on, NeoForm rejected every one.

They were **removed rather than remapped**. The ported sources compile with only the nine
`FlowingFluid` entries that were already written in Mojang names, so the remaining 51 were dead
weight carried over from the 1.20.1 tree. `validateAccessTransformers` is now enabled, so the file
is checked against Minecraft on every build and cannot rot silently again.

## Remaining work

1. **Client run.** `runData` proves the common-side load path. Launching the client is still needed
   to validate rendering, custom model loaders and the book screens.
2. **More Minecraft versions.** The scaffold supports the 1.21.1–1.21.11 range, but only
   `1.21.1-neoforge` is declared. The expensive jumps will be **1.21.2** (item models, entity
   rendering) and **1.21.5** (the model system rewrite).
3. **Publishing.** Tinkers' Construct currently consumes the jar straight from this checkout's
   build output, matched by filename because the version embeds a git hash. Publishing to a Maven
   repository would replace that arrangement with a proper coordinate.

## Commit history

| Commit | What |
|---|---|
| `8e00b7cb` | Stonecutter multi-version scaffold; Gradle 9.7.1; `neoforge.mods.toml` |
| `ba4c6dca` | Make the target actually load, and verify it; access transformer rewrite |
| `b2a527fa` | Stop tracking run artifacts; drop the unused Forge scaffold |
