# The Legacy: Realm of Terror (DOS)

*The Legacy: Realm of Terror* (MicroProse, 1993) es un juego de rol de terror en primera persona. El
protagonista hereda la mansión Winthrop y descubre que la casa guarda una puerta a otros planos y un culto que
quiere abrirla.

- **Título en español:** *El legado: Reino del terror*
- **Versión:** 1.1
- **Estado:** traducción completa y parche de compatibilidad
- **Descarga:** [The-Legacy-DOS-T-Es-v1.1.zip](https://github.com/vorvek/Vorvek.LocTraducciones/raw/main/the-legacy-dos/The-Legacy-DOS-T-Es-v1.1.zip)

![Menú principal](images/legacy-menu.png)

## Qué se hizo

- **Todo el texto traducido:** descripciones de objetos, mensajes, los 58 documentos, los diálogos con los
  personajes, las biografías de los personajes y el libro de hechizos.
- **Menús y cuadros de diálogo** del programa en español.
- **Gráficos con texto redibujados:** botones, rótulos de la hoja de personaje, los periódicos de la creación
  de personajes, las pintadas de la casa, la placa del culto, la pantalla final y "MicroProse presenta".
- **Fuentes ampliadas** con ñ, ¿, ¡ y vocales acentuadas.
- **Artículos y concordancias en español:** el motor del juego elige el, la, los o las y la terminación de los
  adjetivos según el objeto.
- **Instalación en español:** el programa INSTALL y los archivos de ayuda.
- **Memoria:** el juego pedía 610.000 bytes de memoria convencional libre; ahora le bastan unos 573.000, así
  que funciona con más controladores cargados. El búfer de overlays es más pequeño y los overlays siguen en
  memoria expandida.
- **Cuelgue en la introducción corregido:** el programa de instalación guardaba mal la dirección de la Sound
  Blaster y el juego se colgaba con el primer relámpago. INSTALL ya la guarda bien y toma la dirección, la IRQ
  y el DMA de la variable BLASTER; el parche también repara un LEGACY.CFG que ya tenga el error.
- **Fallo del juego original corregido:** algunos mensajes podían dañar la memoria y colgar el juego.
- **Letras acentuadas:** el juego original medía mal su anchura y cortaba algunas líneas de la ventana de
  mensajes; ahora se miden bien.
- **Parcheador para DOS:** el parche se aplica desde el propio DOS, guarda los archivos originales y se puede
  deshacer.

![Periódico de la creación de personajes](images/legacy-periodico.png)
![Biografía de un personaje](images/legacy-articulo.png)
![Hoja de personaje](images/legacy-personaje.png)
![Documento](images/legacy-documento.png)
![Menú de un objeto](images/legacy-puerta.png)
![Libro de hechizos](images/legacy-hechizo.png)
![Combate](images/legacy-combate.png)

## Cómo aplicar el parche

Necesitas el juego instalado desde el CD de la edición Hit Squad (Ocean, 1997).

| Archivo | CRC32 | SHA-1 |
|---|---|---|
| `Legacy, The - Realm of Terror (1997)(Hit Squad).iso` | `66e9081b` | `efffce2cbb089bb614e9417445da6ed5000cd910` |
| `LEGSHIP.EXE` (en la carpeta del juego) | `e52c8136` | `2bdbe14f4f7a31c07027f8c511d74cab02b3a506` |

1. Copia todo el contenido del .zip (XDPATCH.EXE, APLICAR.BAT, RESTAURA.BAT y la carpeta XD) en la carpeta
   del juego.
2. Desde DOS, entra en esa carpeta y escribe `APLICAR`. Comprueba cada archivo antes de cambiarlo y guarda
   los originales en la carpeta ORIGINAL. Hacen falta unos 28 MB libres.
3. Juega con `LEGACY`, como siempre.
4. Si no oyes los efectos de sonido digitales, ejecuta `INSTALL` y revisa la dirección, la IRQ y el DMA de la
   tarjeta de sonido.

Para volver a la versión original, escribe `RESTAURA` en la misma carpeta. El archivo `LEEME.TXT` del .zip
tiene las instrucciones completas.

## Notas

- El juego necesita memoria expandida (EMS) con marco de página: EMM386, JEMMEX o similar.
- El español ocupa el lugar del francés. Para jugar en inglés: `LEGACY -english`, o ejecuta `INSTALL.EXE` y
  selecciona inglés (¡o alemán!).
- La protección por manual de esta edición acepta cualquier respuesta: pulsa INTRO.
