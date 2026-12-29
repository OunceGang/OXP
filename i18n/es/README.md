# OXP: Ounce eXtended Package

[English](../../README.md) · **Español** · [Français](../fr/README.md) · [Italiano](../it/README.md) · [Deutsch](../de/README.md) · [Português (Brasil)](../pt-BR/README.md) · [简体中文](../zh-CN/README.md) · [Русский](../ru/README.md)

> Traducción del [original en inglés](../../README.md). Si hay diferencias, prevalece la versión inglesa.

OXP es un formato de archivo para guardar el volcado completo de un juego de Switch o Switch 2 en **un solo archivo `.oxp`**: juego, DLC, idiomas, logo, manual y firma. Los datos van comprimidos y cada parte se puede verificar.

Sustituye a NUP. En borradores anteriores se llamaba NEP.

> **Estado: borrador 0.6.** El formato todavía puede cambiar sin mantener la compatibilidad.

## Por qué existe

NUP describe un juego como dos carpetas, `exefs` y `romfs`, pero la consola maneja más cosas. OXP describe el juego como lo hace la consola:

| | NUP | OXP |
| :--- | :--- | :--- |
| Logo de arranque | Sin un sitio definido | Sección propia |
| Manual e información legal | Sin un sitio definido | Secciones propias |
| Firma del código | No se guarda | Se guarda junto a `main.npdm`, con su estado declarado |
| Switch 2 Edition | Un solo juego base por archivo | Los dos programas, A y B |
| Detección de daños | Por archivo | Por bloque, así se sabe exactamente qué está afectado |
| Compresión | Por archivo y opcional; KaiDump no la usa | zstd, en bloques que se pueden leer por separado |
| Datos repetidos | Se localizan por archivo | Los bloques idénticos se pueden guardar una sola vez |
| Índice dañado | Sin segunda copia | Una copia al final del archivo |
| Mismo juego, distintas herramientas | El orden de los archivos depende de cada herramienta | Orden fijo e identidad basada en el contenido |

NUP sigue por delante en algo importante: ya existen herramientas que lo cargan. La comparación completa, incluido en qué es mejor NUP, está en [Por qué OXP](why-oxp.md).

## Qué contiene un `.oxp`

```text
Cabecera
Tabla de programas        juego, actualización, DLC, o par A/B
Tabla de idiomas
Índice de secciones       Code, Data, Control, Logo, Manual, Legal, firma, idiomas
Tablas de bloques         posición, tamaño y SHA-256 de cada bloque
Datos                     bloques zstd independientes
Copia del índice          para recuperarse si se daña el primero
```

## Verificar un archivo

El verificador tiene su propio repositorio, [oxp-verify](https://github.com/OunceGang/oxp-verify), enlazado aquí en `tools/`. Hace falta Node 22.15 o posterior; no tiene más dependencias.

```bash
git clone --recurse-submodules https://github.com/OunceGang/OXP.git
cd OXP
node tools/oxp-verify/oxp-verify.mjs game.oxp
```

Si ya habías clonado este repositorio y `tools/oxp-verify` está vacío, ejecuta `git submodule update --init`.

Termina en `VALID` (correcto) o `INVALID` (incorrecto) y, si hay daños, indica los archivos afectados.

## Documentación

| Documento | Para qué |
| :--- | :--- |
| [Por qué OXP](why-oxp.md) | Motivos, comparación con NUP, decisiones de diseño y límites |
| [Cómo es por dentro](structure.md) | Recorrido por el formato, sin leer toda la especificación |
| [Implementar OXP](implementing.md) | Guía para escribir o leer archivos `.oxp` |
| [Especificación](../../SPEC.md) (en inglés) | La referencia normativa, byte a byte |
| [Cambios](../../CHANGELOG.md) (en inglés) | Historial de versiones |
| [Cómo contribuir](../../CONTRIBUTING.md) (en inglés) | Propuestas de cambio, pruebas y volcados |
| [oxp-verify](https://github.com/OunceGang/oxp-verify) (en inglés) | El verificador: uso, resultados y lo que no comprueba |

## Estado de las herramientas

| Herramienta | Escribe OXP | Lee OXP |
| :--- | :--- | :--- |
| KaiDump (versión en desarrollo) | Sí | No |
| [oxp-verify](https://github.com/OunceGang/oxp-verify) | No | Sí, solo para verificar |

Un volcado real de un juego de Switch 2 (75.238 archivos de datos) ocupa 7,83 GiB frente a unos 8,56 GiB sin comprimir y supera todas las comprobaciones. Se generó antes del cambio de nombre y se convirtió a OXP, que solo cambia la cabecera.

## Lo que OXP no hace

- No es un formato de instalación: la consola no abre un `.oxp` directamente.
- No guarda tickets, certificados de cartucho ni claves de la consola.

Este repositorio contiene solo documentación y un enlace al verificador. No incluye juegos, claves ni firmware, y no se aceptan aquí.

## Licencia

OXP es una especificación pública y libre. Todo el contenido de este repositorio, incluidas la especificación y las guías, está bajo la [licencia MIT](../../LICENSE): cualquiera puede usarlo, implementarlo, modificarlo y compartirlo, con cualquier fin.

Usa el nombre OXP y la extensión `.oxp` solo para archivos y herramientas que cumplan la [especificación](../../SPEC.md). Si cambias el formato de forma incompatible, ponle otro nombre y otra magia, para que nadie confunda uno con otro. Es una petición, no una condición adicional de la licencia.
