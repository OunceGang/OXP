# Implementar OXP

[English](../../docs/implementing.md) · **Español** · [Français](../fr/implementing.md) · [Italiano](../it/implementing.md) · [Deutsch](../de/implementing.md) · [Português (Brasil)](../pt-BR/implementing.md) · [简体中文](../zh-CN/implementing.md) · [Русский](../ru/implementing.md)

> Traducción del [original en inglés](../../docs/implementing.md). Si hay diferencias, prevalece la versión inglesa.

Guía práctica. La referencia normativa es [SPEC.md](../../SPEC.md); entre paréntesis se indica la sección correspondiente.

## Escribir

1. **Reúne los programas.** El base va primero. En una Switch 2 Edition, primero A y después B, según el índice de programa de los metadatos (4.1.1).
2. **Prepara las secciones.** Ordena los archivos por ruta completa en UTF-8, comparando bytes sin signo (8.2).
3. **Calcula las posiciones.** Número de bloques = tamaño ÷ tamaño de bloque, redondeado hacia arriba (12.2).
4. **Reserva** la cabecera y las tablas con ceros. Así un archivo a medias nunca parece válido.
5. **Escribe los datos.** Comprime cada bloque como un frame zstd independiente, calcula el SHA-256 de los bytes guardados y anota su entrada. Calcula a la vez el hash de la sección sin comprimir.
6. **Escribe la copia del índice** al final, con los tamaños y hashes definitivos.
7. **Vuelve al principio** y escribe las tablas y la cabecera. Su hash se calcula en último lugar, con el propio campo a cero (6).

### Errores fáciles de cometer

- Ordenar por carpetas en vez de por ruta completa. `a-b` va antes que `a/b`, porque `-` es menor que `/`.
- Dar un desplazamiento distinto de cero a un archivo vacío.
- Declarar la firma como `0x00` sin haberla verificado. Si solo se ha copiado, el estado es `0x02` (8.1).
- Añadir Code, Control o firma a un DLC.
- Usar el código de idioma de la consola como valor crudo. Es la posición en la tabla de títulos del `control.nacp` (9.1).
- Olvidar que FAT32 no admite archivos de más de 4 GiB.

## Leer

Sigue este orden y detente en el primer fallo de los pasos 1 a 5 (10):

1. Magia y versión. Mientras la versión mayor sea 0, rechaza las versiones menores que no soportes.
2. Hash de la cabecera.
3. Límites y solapamientos. Comprueba cada desplazamiento **antes** de reservar memoria.
4. Hash de las tablas. Si falla el índice, prueba con la copia del final.
5. Referencias. Rechaza las rotas, los ciclos y las cadenas de más de 8.
6. Hash de cada bloque, antes de descomprimirlo.
7. Hash de cada sección.

### Seguridad

Trata el archivo como datos no fiables:

- Limita la salida de zstd al tamaño esperado del bloque y la ventana a 8 MiB.
- Rechaza las rutas que empiecen por `/` o contengan un componente `..`. En Windows, comprueba además las barras invertidas y las letras de unidad.
- Usa enteros de 64 bits y vigila los desbordamientos al sumar.

### Modo de salvamento

Es opcional y está desactivado por defecto. Sustituye los bloques dañados por ceros e informa de los archivos afectados. Nunca los presentes como íntegros (12.5).

## Verificar la firma

1. Lee en `main.npdm` el desplazamiento del bloque ACID, en `0x78`.
2. Si la magia `ACID` está en `0x200` dentro de ese bloque, la clave es RSA-2048. Si está en `0x300`, es RSA-3072.
3. El módulo de la clave está justo antes de la magia, en big-endian. El exponente es 65537.
4. Comprueba la firma del inicio de `FsCodeInfo` con RSA-PSS y SHA-256 sobre el hash guardado en `0x180`. **Ese valor ya es el hash**: no hay que volver a calcularlo.

Se ha comprobado con un juego real de Switch 2 (RSA-3072, sal de 32 bytes). RSA-2048 está pendiente de probar con datos reales.

## Comprobar tu implementación

- Pasa los archivos generados por [oxp-verify](https://github.com/OunceGang/oxp-verify).
- Cubre los casos T1 a T11 (16).
- Empaqueta el mismo contenido con dos niveles de compresión: la identidad debe ser la misma (22).
