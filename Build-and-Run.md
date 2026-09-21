# Build and run

*Español: [Compilar y ejecutar](es-Compilar-y-Ejecutar)*

## Requirements

* **JDK 21** — the toolchain is pinned to it, and Gradle 9 will not run on less.
* **Git** on the system path — the build derives the artifact version from the current revision.
* An internet connection on first build: Minecraft is decompiled locally, which takes a few
  minutes and is cached afterwards.

## Common tasks

Every task is scoped to a version node, named `<mcVersion>-<loader>`:

```bash
./gradlew :1.21.1-neoforge:build       # compile and package
./gradlew :1.21.1-neoforge:compileJava # compile only, fastest feedback
./gradlew :1.21.1-neoforge:runClient   # launch the client
./gradlew :1.21.1-neoforge:runServer   # launch a dedicated server
./gradlew :1.21.1-neoforge:runData     # run data generation
```

Artifacts land in `versions/1.21.1-neoforge/build/libs/`.

`runData` is the cheapest honest smoke test: it boots the mod-loading pipeline and exits on its
own, so it catches metadata and registration faults that compilation cannot.

## First build takes a while

The first invocation downloads Gradle 9.7.1, then runs NeoForm: it merges, renames and decompiles
Minecraft with Vineflower. Expect roughly 3–5 minutes before anything of yours is compiled. The
result is cached in `~/.gradle/caches/neoformruntime`, and later builds skip it.

## Adding a Minecraft version

Two steps, no source fork:

1. Declare the node in `settings.gradle.kts`:

   ```kotlin
   match("1.21.4", "neoforge")
   ```

2. Create `versions/1.21.4-neoforge/gradle.properties`:

   ```properties
   deps.minecraft=1.21.4
   deps.neoforge=21.4.157
   deps.jei=<matching JEI build>

   minecraft_range=[1.21.4,1.21.5)
   neo_version_range=[21.4.157,)
   ```

Where the new version's API differs, branch in the source with Stonecutter comments rather than
duplicating files:

```java
//? if >=1.21.4 {
newApiCall();
//?} else {
/*oldApiCall();*/
//?}
```

Switch which node your IDE sees with `stonecutter active "<node>"` in `stonecutter.gradle.kts`.

## Troubleshooting

**`Stonecutter requires at least Gradle 9`** — the wrapper is out of date. Check
`gradle/wrapper/gradle-wrapper.properties` reads `gradle-9.7.1-bin.zip`.

**Access transformer failures** — `validateAccessTransformers` is deliberately enabled, so
NeoForm rejects entries that do not resolve against Minecraft and names each one with its line
number. Treat that output as the fix list; do not silence the check.

**Obscure Gradle failures** — `./gradlew clean` first. If configuration itself fails, delete
`.gradle/` in the project directory before assuming the cache is at fault.
