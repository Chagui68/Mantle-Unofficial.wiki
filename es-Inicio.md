![Mantle](assets/banner.svg)

# Mantle — Port no oficial a 1.21.X

*English: [Home](Home)*

Esta wiki documenta el port no oficial de **Mantle** desde Minecraft 1.20.1 / Forge a
**Minecraft 1.21.1 / NeoForge**. No está afiliado ni respaldado por Slime Knights.

## Estado

**Funcionando.** El port está verificado en tres niveles, no en uno:

| Comprobación | Resultado |
|---|---|
| `:1.21.1-neoforge:compileJava` | correcto, 0 errores |
| `:1.21.1-neoforge:build` | correcto, genera jar y sources jar |
| Access transformer, con validación activada | correcto |
| `:1.21.1-neoforge:runData` | correcto — el mod carga y ejecuta sus 5 data providers |

La última fila es la que importa. Un mod puede compilar impecablemente y aun así no cargar; el
datagen arranca la cadena real de carga, así que demuestra que la construcción y el registro
funcionan de verdad.

Entorno: Java 21 · Gradle 9.7.1 · ModDevGradle 2.0.147 · Stonecutter 0.9.8 · NeoForge 21.1.77.

## Por dónde seguir

* **[Compilar y ejecutar](es-Compilar-y-Ejecutar)** — ponerlo a compilar en local y añadir una
  versión nueva de Minecraft.
* **[Arquitectura del build](es-Arquitectura-del-Build)** — cómo funciona el esquema de Stonecutter
  y por qué se descartó Forge.
* **[Estado del port](es-Estado-del-Port)** — qué se corrigió, qué está verificado y qué falta.

## Alcance de este fork

Este fork existe para llevar Mantle a 1.21.x y que
[Tinkers' Construct](https://github.com/Chagui68/TinkersConstruct-Unofficial) pueda portarse encima.
Apunta **solo a NeoForge** — el motivo está en
[Arquitectura del build](es-Arquitectura-del-Build).
