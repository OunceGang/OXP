# Cómo es un OXP por dentro

[English](../../docs/structure.md) · **Español** · [Français](../fr/structure.md) · [Italiano](../it/structure.md) · [Deutsch](../de/structure.md) · [Português (Brasil)](../pt-BR/structure.md) · [简体中文](../zh-CN/structure.md) · [Русский](../ru/structure.md)

> Traducción del [original en inglés](../../docs/structure.md). Si hay diferencias, prevalece la versión inglesa.

Este documento es una introducción. Si algo no coincide con la [especificación](../../SPEC.md), manda la especificación.

Todos los números son little-endian y todas las regiones empiezan en un múltiplo de 16 bytes.

## Las regiones

| Orden | Región | Contenido |
| :--- | :--- | :--- |
| 1 | Cabecera | 228 bytes: magia `OXP\0`, versión, posición y hash de las tablas |
| 2 | Tabla de programas | 48 bytes por programa |
| 3 | Tabla de idiomas | Un valor y un nombre por idioma |
| 4 | Índice de secciones | 112 bytes por sección |
| 5 | Tablas de bloques | 48 bytes por bloque |
| 6 | Datos | Los bloques |
| 7 | Copia del índice | Idéntica a la región 4 |

## Programas

| Tipo | Significado |
| :--- | :--- |
| `0x01` | Juego base |
| `0x02` | Actualización empaquetada por separado |
| `0x03` | DLC |
| `0x04` | Programa A de una Switch 2 Edition (índice 0) |
| `0x05` | Programa B de una Switch 2 Edition (índice 1) |

Un paquete lleva un juego base, un par A/B, o solo actualizaciones y DLC. En los dos primeros casos puede llevar además actualizaciones y DLC.

Si la actualización ya viene fusionada con el juego, el paquete contiene un único programa base con la versión de la actualización.

## Secciones

| Tipo | Nombre | Contenido |
| :--- | :--- | :--- |
| `0x0001` | Code | Archivos del ExeFS |
| `0x0002` | Data | Archivos del RomFS |
| `0x0003` | Control | `control.nacp` |
| `0x0004` | Logo | Logo y animación de arranque |
| `0x0005` | Manual | Manual digital |
| `0x0006` | Legal | Información legal |
| `0x0009` | Signature | `FsCodeInfo` seguido de `main.npdm` |
| `0x000A` | Signature state | Estado de la firma y motivo |
| `0x000B` | Language | Título, editor e icono de un idioma |
| `0x0010` | Reference | Apunta a otra sección |

Qué lleva cada programa:

| | Base, A y B | Actualización | DLC |
| :--- | :--- | :--- | :--- |
| Code y Control | Obligatorias | Opcionales | No |
| Data | Opcional | Opcional | Su contenido |
| Signature state | Obligatoria | Si lleva Code | No |
| Signature | Si hay firma | Si hay firma | No |

## Archivos dentro de una sección

Code, Data, Logo, Manual y Legal guardan un pequeño sistema de archivos:

```text
número de archivos
una entrada de 24 bytes por archivo     nombre, posición y tamaño
todos los nombres seguidos
todos los datos seguidos
```

Los archivos van ordenados por ruta, byte a byte y sin huecos. Los directorios vacíos no se conservan.

## Bloques

El contenido de cada sección se corta en bloques del mismo tamaño; el último puede ser más corto. Cada bloque se comprime por separado y su entrada en la tabla guarda la posición, el tamaño y el SHA-256.

Si dos bloques son idénticos, el escritor puede guardar uno solo y hacer que ambas entradas apunten a él. Por eso el lector debe usar siempre la tabla de bloques y no suponer que una sección es un tramo continuo.

**Ejemplo.** Con bloques de 256 KiB, para leer el byte 1.000.000 de una sección:

1. El bloque es `1000000 / 262144`, es decir, el 3 (empezando por 0).
2. Se lee la entrada 3 de su tabla y se cargan esos bytes.
3. Se comprueba el SHA-256 y se descomprime.
4. El byte buscado es el `1000000 - 3 × 262144 = 213568` del bloque.

## Cadena de confianza

```text
hash de la cabecera
├── hash de la tabla de programas
├── hash de la tabla de idiomas
└── hash del índice de secciones
    └── hash de cada sección, descomprimida

tabla de bloques
└── hash de cada bloque, tal como está guardado
```

Las tablas de bloques no tienen un hash propio. Un error en ellas se detecta porque el bloque no coincide con su hash o la sección no coincide con el suyo. Los campos reservados son la excepción: un cambio en ellos no afecta al contenido y no provoca rechazo.

Estos hashes detectan daños, no falsificaciones: quien modifique un paquete puede recalcularlos.
