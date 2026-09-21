# Estado del port

*English: [Port status](Port-Status)*

## Verificado

| Comprobación | Resultado |
|---|---|
| `:1.21.1-neoforge:compileJava` | correcto, 0 errores |
| `:1.21.1-neoforge:build` | correcto, genera jar y sources jar |
| Access transformer, con validación activada | correcto |
| `:1.21.1-neoforge:runData` | correcto — el mod carga y ejecuta 5 data providers |

## Defectos encontrados y corregidos

El código ya compilaba cuando empezó este trabajo. Aun así no habría funcionado. Cada uno de los
tres fallos siguientes era invisible para el compilador y solo apareció al añadir una comprobación
que el build no hacía antes.

### 1. El mod nunca habría cargado

El repositorio seguía enviando el `META-INF/mods.toml` de Forge 1.20.1. NeoForge 1.21 lee
`META-INF/neoforge.mods.toml`, y `processResources` estaba configurado para expandir *ese* nombre
de archivo, que no existía. Así que `${loader_range}` y `${forge_range}` nunca se sustituían, y la
metadata que sí se enviaba declaraba una dependencia de `forge`.

Se corrigió añadiendo un `neoforge.mods.toml` correcto (esquema de NeoForge, `type="required"`,
dependencia de `neoforge`) y eliminando el archivo obsoleto.

### 2. `loaderVersion` apuntaba a la versión equivocada

Estaba puesto al rango de NeoForge. Es la versión del **proveedor de lenguaje `javafml`**, que va
por su propia línea 4.x. La carga fallaba con:

```
Mod File ... needs language provider javafml:21.1.77 or above to load
We have found 4.0.31
```

Corregido a `[4,)`. Nada salvo una prueba de carga real lo habría detectado: para el compilador ese
valor es una cadena de texto cualquiera.

### 3. El access transformer ni se aplicaba ni servía

No estaba registrado en el bloque `neoForge`, así que no se aplicaba en absoluto. Y además estaba
completamente desfasado: sus **60** entradas usaban nombres SRG (`f_97726_`, `m_280092_`), que
Minecraft no resuelve desde que 1.20.2 pasó a los mappings oficiales de Mojang. Con la validación
activada, NeoForm las rechazó todas.

Se **eliminaron en vez de remapearlas**. Las fuentes ya portadas compilan con solo las nueve
entradas de `FlowingFluid` que ya estaban escritas en nombres Mojang, así que las 51 restantes eran
lastre heredado del árbol de 1.20.1. `validateAccessTransformers` queda activado, de modo que el
archivo se comprueba contra Minecraft en cada build y no puede volver a pudrirse en silencio.

## Trabajo pendiente

1. **Prueba en cliente.** `runData` valida la ruta de carga común. Falta lanzar el cliente para
   validar el renderizado, los cargadores de modelos personalizados y las pantallas de libros.
2. **Más versiones de Minecraft.** El andamiaje soporta el rango 1.21.1–1.21.11, pero solo está
   declarado `1.21.1-neoforge`. Los saltos caros serán **1.21.2** (modelos de ítem, renderizado de
   entidades) y **1.21.5** (la reescritura del sistema de modelos).
3. **Publicación.** Tinkers' Construct consume ahora mismo el jar directamente de la salida de
   compilación de este checkout, localizado por patrón de nombre porque la versión lleva incrustado
   un hash de git. Publicar en un repositorio Maven sustituiría ese arreglo por una coordenada
   propiamente dicha.

## Historial de commits

| Commit | Qué |
|---|---|
| `8e00b7cb` | Andamiaje multi-versión con Stonecutter; Gradle 9.7.1; `neoforge.mods.toml` |
| `ba4c6dca` | Hacer que el objetivo cargue de verdad, y verificarlo; reescritura del access transformer |
| `b2a527fa` | Dejar de versionar artefactos de ejecución; quitar el andamiaje de Forge sin uso |
