# Flash Collection

Menú de colección de juegos para Nintendo Switch (homebrew), con su motor nativo en C++ y SDL2.

**Esta compilación no incluye ningún juego.** Muestra el menú con una ficha de ejemplo: sirve para ver la interfaz,
y no puede abrir juegos aunque se copien archivos a la tarjeta.

## Instalar

1. Descargar `flash-collection-sin-juegos.nro` desde [Releases](../../releases).
2. Copiarlo a la carpeta `/switch/` de la tarjeta SD.
3. Abrirlo desde el Homebrew Menu en una consola preparada para homebrew.

Con el stick o la cruceta se recorre el menú; **A** muestra la información, **Y** abre los ajustes (idioma y sonidos) y
**B** sale. Los ajustes se guardan en `/switch/flash-collection/saves/`.

El programa se ofrece tal cual, sin garantías.

## Licencias de terceros

Los avisos y textos de las bibliotecas y fuentes incluidas están en [THIRD-PARTY.txt](THIRD-PARTY.txt).

El programa enlaza **mpg123** (LGPL 2.1). `relink.tar.gz`, adjunto a cada versión, contiene los objetos y la orden de
enlace para volver a generarlo con otra versión de la biblioteca; se permite modificarlo y analizarlo con ese fin.
