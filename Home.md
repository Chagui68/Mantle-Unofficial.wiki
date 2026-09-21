![Mantle](assets/banner.svg)

# Mantle — Unofficial 1.21.X port

*Español: [Inicio](es-Inicio)*

This wiki documents the unofficial port of **Mantle** from Minecraft 1.20.1 / Forge to
**Minecraft 1.21.1 / NeoForge**. It is not affiliated with or endorsed by Slime Knights.

## Status

**Working.** The port is verified at three levels, not one:

| Check | Result |
|---|---|
| `:1.21.1-neoforge:compileJava` | passes, 0 errors |
| `:1.21.1-neoforge:build` | passes, produces jar + sources jar |
| Access transformer, with validation on | passes |
| `:1.21.1-neoforge:runData` | passes — the mod loads and runs all 5 data providers |

That last row is the one that matters. A mod can compile cleanly and still fail to load; data
generation boots the real mod-loading pipeline, so it proves construction and registration
actually work.

Environment: Java 21 · Gradle 9.7.1 · ModDevGradle 2.0.147 · Stonecutter 0.9.8 · NeoForge 21.1.77.

## Where to go next

* **[Build and run](Build-and-Run)** — get it compiling locally, and add a new Minecraft version.
* **[Build architecture](Build-Architecture)** — how the Stonecutter layout works and why Forge
  was dropped.
* **[Port status](Port-Status)** — what was fixed, what is verified, and what remains.

## Scope of this fork

This fork exists to carry Mantle onto 1.21.x so that
[Tinkers' Construct](https://github.com/Chagui68/TinkersConstruct-Unofficial) can be ported on top
of it. It targets **NeoForge only** — see [Build architecture](Build-Architecture) for the reason.
