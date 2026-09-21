# Build architecture

*Español: [Arquitectura del build](es-Arquitectura-del-Build)*

![Build architecture](assets/build-pipeline.svg)

## One source tree, many targets

The build is controlled by [Stonecutter](https://stonecutter.kikugie.dev/), a Gradle plugin for
multi-version projects. There is a single source tree; each build target is a **node** under
`versions/`, named `<mcVersion>-<loader>`.

| File | Role |
|---|---|
| `settings.gradle.kts` | declares the version nodes and binds each to a per-loader buildscript |
| `stonecutter.gradle.kts` | the controller: sets the active node, declares plugin versions once, exposes loader constants to the sources |
| `build.neoforge.gradle.kts` | the NeoForge build itself |
| `versions/<node>/gradle.properties` | that node's Minecraft, NeoForge and dependency versions |

Sources can branch on version or loader through Stonecutter's comment syntax, so a divergence
between 1.21.1 and 1.21.4 is a few annotated lines rather than a forked file.

## Why NeoForge only

Forge support was attempted and abandoned for a concrete, reproducible reason.

* **ForgeGradle 6.0.54** — the only route to MinecraftForge on 1.21.x — rejects Gradle 9 outright:
  *"Found Gradle version Gradle 9.7.1. Versions Gradle 9.0 and newer are not supported yet."*
* **Stonecutter 0.9.8** refuses to apply on anything below Gradle 9.

A Gradle build has exactly one Gradle version, so these two cannot coexist. Supporting Forge would
require a **second, independent build** with its own wrapper pinned to Gradle 8, duplicating the
build chain for a loader whose 1.21 modpack ecosystem has largely moved to NeoForge.

Beyond the toolchain, the APIs themselves have diverged: Forge remains on `net.minecraftforge.*`
with classic capabilities, while NeoForge uses `net.neoforged.*` with `BlockCapability` and data
attachments. A single jar serving both was never on the table; it would need a loader abstraction
layer across the whole codebase.

The Forge scaffold that was written before this was discovered remains in the git history if the
second-build approach is ever revisited.

## Toolchain versions and why they are pinned

| Component | Version | Reason |
|---|---|---|
| Gradle | 9.7.1 | Stonecutter's floor |
| ModDevGradle | 2.0.147 | first line with solid Gradle 9 support |
| Stonecutter | 0.9.8 | multi-version control |
| Java | 21 | required from Minecraft 1.20.5 onward |

`io.freefair.lombok` was removed: it targets Gradle 8, and Lombok works without it when declared
directly as `compileOnly` + `annotationProcessor`.

## Mod metadata

NeoForge 1.21 reads `META-INF/neoforge.mods.toml`. Two things there are easy to get wrong and
compile perfectly either way:

* `loaderVersion` is the **`javafml` language provider** version — `[4,)` — not the NeoForge
  version. Putting the NeoForge range there produces *"needs language provider javafml:21.1.77 or
  above to load"* at startup.
* Dependencies use `type="required"`, not the 1.20.1 `mandatory=true`, and depend on `neoforge`
  rather than `forge`.
