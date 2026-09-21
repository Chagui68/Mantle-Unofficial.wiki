# Compilar y ejecutar

*English: [Build and run](Build-and-Run)*

## Requisitos

* **JDK 21** — la toolchain está fijada ahí, y Gradle 9 no arranca con menos.
* **Git** en el PATH del sistema — el build deriva la versión del artefacto de la revisión actual.
* Conexión a internet en la primera compilación: Minecraft se decompila en local, lo que tarda unos
  minutos y queda cacheado.

## Tareas habituales

Cada tarea va dirigida a un nodo de versión, con nombre `<versiónMC>-<loader>`:

```bash
./gradlew :1.21.1-neoforge:build       # compilar y empaquetar
./gradlew :1.21.1-neoforge:compileJava # solo compilar, el ciclo más rápido
./gradlew :1.21.1-neoforge:runClient   # lanzar el cliente
./gradlew :1.21.1-neoforge:runServer   # lanzar un servidor dedicado
./gradlew :1.21.1-neoforge:runData     # ejecutar la generación de datos
```

Los artefactos quedan en `versions/1.21.1-neoforge/build/libs/`.

`runData` es la prueba de humo más barata y honesta: arranca la cadena de carga del mod y termina
sola, así que detecta fallos de metadata y de registro que la compilación no puede ver.

## La primera compilación tarda

La primera vez se descarga Gradle 9.7.1 y después se ejecuta NeoForm: fusiona, renombra y decompila
Minecraft con Vineflower. Cuenta con unos 3–5 minutos antes de que se compile nada tuyo. El
resultado queda en `~/.gradle/caches/neoformruntime` y las compilaciones siguientes se lo saltan.

## Añadir una versión de Minecraft

Dos pasos, sin duplicar el código fuente:

1. Declara el nodo en `settings.gradle.kts`:

   ```kotlin
   match("1.21.4", "neoforge")
   ```

2. Crea `versions/1.21.4-neoforge/gradle.properties`:

   ```properties
   deps.minecraft=1.21.4
   deps.neoforge=21.4.157
   deps.jei=<build de JEI correspondiente>

   minecraft_range=[1.21.4,1.21.5)
   neo_version_range=[21.4.157,)
   ```

Donde la API de la versión nueva difiera, ramifica en el código con comentarios de Stonecutter en
vez de duplicar archivos:

```java
//? if >=1.21.4 {
newApiCall();
//?} else {
/*oldApiCall();*/
//?}
```

Para cambiar qué nodo ve tu IDE, ajusta `stonecutter active "<nodo>"` en `stonecutter.gradle.kts`.

## Problemas frecuentes

**`Stonecutter requires at least Gradle 9`** — el wrapper está desactualizado. Comprueba que
`gradle/wrapper/gradle-wrapper.properties` diga `gradle-9.7.1-bin.zip`.

**Fallos del access transformer** — `validateAccessTransformers` está activado a propósito, así que
NeoForm rechaza las entradas que no resuelven contra Minecraft y nombra cada una con su número de
línea. Esa salida es la lista de arreglos; no desactives la comprobación.

**Fallos raros de Gradle** — `./gradlew clean` primero. Si falla la propia configuración, borra
`.gradle/` del directorio del proyecto antes de culpar a la caché.
