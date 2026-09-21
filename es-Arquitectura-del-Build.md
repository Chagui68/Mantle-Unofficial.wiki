# Arquitectura del build

*English: [Build architecture](Build-Architecture)*

![Arquitectura del build](assets/build-pipeline.svg)

## Un solo código fuente, varios objetivos

El build lo controla [Stonecutter](https://stonecutter.kikugie.dev/), un plugin de Gradle para
proyectos multi-versión. Hay un único árbol de fuentes; cada objetivo de compilación es un **nodo**
bajo `versions/`, con nombre `<versiónMC>-<loader>`.

| Archivo | Función |
|---|---|
| `settings.gradle.kts` | declara los nodos de versión y asocia cada uno a un buildscript por loader |
| `stonecutter.gradle.kts` | el controlador: fija el nodo activo, declara las versiones de plugins una sola vez y expone constantes de loader a las fuentes |
| `build.neoforge.gradle.kts` | el build de NeoForge en sí |
| `versions/<nodo>/gradle.properties` | las versiones de Minecraft, NeoForge y dependencias de ese nodo |

El código puede ramificar por versión o por loader con la sintaxis de comentarios de Stonecutter,
de modo que una divergencia entre 1.21.1 y 1.21.4 son unas pocas líneas anotadas y no un archivo
duplicado.

## Por qué solo NeoForge

El soporte de Forge se intentó y se abandonó por un motivo concreto y reproducible.

* **ForgeGradle 6.0.54** — la única vía para MinecraftForge en 1.21.x — rechaza Gradle 9 de plano:
  *"Found Gradle version Gradle 9.7.1. Versions Gradle 9.0 and newer are not supported yet."*
* **Stonecutter 0.9.8** se niega a aplicarse en algo por debajo de Gradle 9.

Un build de Gradle tiene exactamente una versión de Gradle, así que ambos no pueden convivir.
Soportar Forge exigiría un **segundo build independiente** con su propio wrapper fijado a Gradle 8,
duplicando toda la cadena de compilación para un loader cuyo ecosistema de modpacks en 1.21 se ha
movido mayoritariamente a NeoForge.

Más allá de las herramientas, las APIs divergieron: Forge sigue en `net.minecraftforge.*` con las
capacidades clásicas, mientras NeoForge usa `net.neoforged.*` con `BlockCapability` y data
attachments. Un único jar que sirviera a los dos nunca fue viable; haría falta una capa de
abstracción de loader en todo el código.

El andamiaje de Forge que se escribió antes de descubrir esto sigue en el historial de git por si
algún día se retoma el enfoque de dos builds.

## Versiones de la toolchain y por qué están fijadas

| Componente | Versión | Motivo |
|---|---|---|
| Gradle | 9.7.1 | el mínimo que exige Stonecutter |
| ModDevGradle | 2.0.147 | primera línea con soporte sólido de Gradle 9 |
| Stonecutter | 0.9.8 | control multi-versión |
| Java | 21 | obligatorio desde Minecraft 1.20.5 |

`io.freefair.lombok` se eliminó: apunta a Gradle 8, y Lombok funciona sin él declarándolo
directamente como `compileOnly` + `annotationProcessor`.

## Metadata del mod

NeoForge 1.21 lee `META-INF/neoforge.mods.toml`. Hay dos detalles fáciles de equivocar que compilan
perfectamente igual:

* `loaderVersion` es la versión del **proveedor de lenguaje `javafml`** — `[4,)` — no la de
  NeoForge. Poner ahí el rango de NeoForge produce al arrancar *"needs language provider
  javafml:21.1.77 or above to load"*.
* Las dependencias usan `type="required"`, no el `mandatory=true` de 1.20.1, y dependen de
  `neoforge` en vez de `forge`.
