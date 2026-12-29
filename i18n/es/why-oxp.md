# Por qué OXP

[English](../../docs/why-oxp.md) · **Español** · [Français](../fr/why-oxp.md) · [Italiano](../it/why-oxp.md) · [Deutsch](../de/why-oxp.md) · [Português (Brasil)](../pt-BR/why-oxp.md) · [简体中文](../zh-CN/why-oxp.md) · [Русский](../ru/why-oxp.md)

> Traducción del [original en inglés](../../docs/why-oxp.md). Si hay diferencias, prevalece la versión inglesa.

## El problema

NUP describe un juego como `exefs` más `romfs`. Es sencillo y ha funcionado bien para cargar juegos, pero deja fuera parte de lo que la consola usa:

1. **Se pierde el logo de arranque.** NUP no tiene un lugar definido para `NintendoLogo.png` y `StartupMovie.gif`. Quien reconstruye el juego a partir del archivo se queda sin esa animación.
2. **No guarda la firma del código.** Para poner después el juego en el menú HOME, una herramienta tiene que tomar prestada la firma de otro juego instalado, el «donante», y no todos los donantes sirven para todos los juegos.
3. **Las Switch 2 Edition no encajan.** Tienen dos programas, pero un NUP contiene un solo juego base. KaiDump guarda únicamente la versión de Switch 1, y otros volcados ponen el segundo programa en una carpeta por convención.
4. **La especificación deja huecos.** Las actualizaciones son ambiguas y la numeración de los metadatos no coincide entre el documento y la herramienta de referencia.

Se podía ampliar NUP, pero los archivos que ya existen no contienen los datos que faltan: habría que volver a volcar los juegos de todas formas. Por eso OXP es un formato nuevo.

## La idea

**Describir el juego como lo describe la consola**, en capas:

```text
paquete → programas → secciones → bloques
```

Cada parte real del juego tiene su propio tipo de sección. Si mañana hace falta otra, se añade un tipo nuevo sin cambiar los demás.

## OXP comparado con NUP

La columna de NUP describe los archivos que escribe KaiDump y lee SeedSwap.

### Qué se conserva

| | NUP | OXP |
| :--- | :--- | :--- |
| Código, datos y `control.nacp` | Sí | Sí |
| Títulos e iconos en todos los idiomas | Sí | Sí |
| DLC en el mismo archivo | Sí | Sí |
| Logo de arranque | Sin un sitio definido | Sección Logo |
| Manual e información legal | Sin un sitio definido | Secciones Manual y Legal |
| Firma del código | No se guarda | Sección Signature, junto a su `main.npdm` |
| Por qué falta algo | No se registra | La firma declara su estado y el motivo |
| Los dos programas de una Switch 2 Edition | Por convención de carpetas, si están | Programas A y B, asignados por índice |

### Integridad

| | NUP | OXP |
| :--- | :--- | :--- |
| Datos | Un SHA-256 por archivo | Un SHA-256 por bloque y otro por sección |
| Tablas | SHA-256 de la tabla de archivos | SHA-256 de cada tabla principal y de la propia cabecera |
| Un byte dañado en un archivo de 5 GiB | Todo el archivo queda en duda | Solo un bloque; KaiDump usa bloques de 256 KiB |
| Índice dañado | Sin segunda copia | Una copia al final del archivo |
| Recuperación parcial | Sin definir | Modo de salvamento, que informa de los archivos afectados |

### Tamaño y acceso

| | NUP | OXP |
| :--- | :--- | :--- |
| Compresión | Opcional, por archivo: zstd o LZ4. KaiDump lo escribe sin comprimir | zstd por bloques. KaiDump comprime siempre los archivos del juego |
| Muchos archivos pequeños | Cada uno se comprime por su cuenta | Los archivos vecinos comparten bloque y se comprimen juntos |
| Leer una parte de un archivo zstd | Descomprimir desde el principio del archivo | Descomprimir solo los bloques necesarios |
| Datos repetidos | Los datos se localizan por archivo | Los bloques idénticos se pueden guardar una sola vez, incluso entre programas y DLC |

### Coherencia entre herramientas

| | NUP | OXP |
| :--- | :--- | :--- |
| Orden de los archivos | A criterio de cada herramienta | Fijo: ordenados por ruta |
| Identificar el mismo juego | KaiDump obtiene un ID del Title ID, la versión y el tipo, no del contenido | Una identidad calculada a partir del contenido |
| Saber si un archivo es válido | Depende de cada lector | Un orden de verificación fijo, casos de prueba y un [verificador](https://github.com/OunceGang/oxp-verify) |

### En qué sigue ganando NUP

- **Compatibilidad.** Ya existen herramientas que cargan archivos `.nup`. Todavía no conocemos ninguna que cargue archivos `.oxp`.
- **Sencillez.** Un árbol de archivos es más fácil de implementar que secciones y bloques.
- **LZ4.** Suele descomprimir más rápido que zstd, a cambio de archivos más grandes.
- **Carpetas vacías.** NUP puede representarlas; OXP no las conserva.

Si solo quieres jugar hoy, NUP es la opción práctica. OXP está pensado para conservar el juego completo y ser una base mejor para futuras herramientas.

## Decisiones de diseño

### Un solo archivo, pero con acceso directo

Todo va en un `.oxp`, pero no hay que descomprimirlo entero para leer una parte. Cada sección se divide en bloques independientes de entre 16 KiB y 8 MiB, y cada uno se localiza con su tabla.

### Compresión con zstd

Descomprime rápido y está disponible en muchos lenguajes. El ahorro depende del juego, porque muchos ya traen los datos comprimidos: en el primer volcado real fue de alrededor del 8,5 %.

Hay un único método de compresión a propósito. Cada método adicional es algo más que todos los lectores tendrían que admitir.

### SHA-256 en todos los niveles

La cabecera protege las tablas principales, cada tabla de bloques trae el hash de sus bloques y cada sección tiene el suyo. Así se sabe **qué** está dañado, no solo que algo falla. Se eligió SHA-256 porque las herramientas existentes ya lo usan.

### Hash antes de descomprimir

El hash de cada bloque se calcula sobre los bytes guardados. El lector descarta un bloque dañado antes de pasárselo al descompresor.

### Se puede escribir en una pasada

La consola tiene poca memoria y los juegos ocupan muchos gigas. El número de bloques se conoce de antemano, así que el escritor reserva el sitio de las tablas, escribe los datos y las rellena al final.

### Las tablas, antes que los datos

Un lector puede ver cómo está organizado el paquete leyendo solo el principio del archivo. Al final hay una copia del índice de secciones, por si el primero se daña.

### Programas A y B por índice

En una Switch 2 Edition, A es el programa de índice 0 y B el de índice 1, según los metadatos del juego. No se adivina por el nombre ni por el contenido. Se espera que correspondan a Switch 1 y Switch 2, pero falta confirmarlo con un volcado real.

### Los idiomas son abiertos

Se guarda el nombre que usa el propio juego. Un idioma nuevo se puede transportar aunque ninguna herramienta lo conozca.

### La firma declara su estado

El paquete indica si la firma está verificada, presente sin verificar o no disponible, y en este último caso por qué. Así una ausencia nunca pasa inadvertida.

### Misma identidad entre herramientas

Dos personas que vuelquen el mismo juego y versión deben obtener la misma identidad, aunque usen otro nivel de compresión o no hayan podido leer el logo. Para conseguirlo:

- los archivos se guardan siempre ordenados por ruta;
- la identidad usa solo el tipo, el Title ID, la versión, el código, los datos y el control de cada programa.

## Límites

- Un `.oxp` correcto está íntegro, pero eso **no garantiza que el juego arranque**. Hace falta una herramienta que lo cargue.
- OXP reconstruye los archivos del juego, no una copia idéntica byte a byte de la partición original.
- Un `.nup` no se puede convertir directamente. Se puede extraer y volver a empaquetar, pero los datos que no guardó no aparecerán.
