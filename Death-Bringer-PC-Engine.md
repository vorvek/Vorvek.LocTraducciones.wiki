# Death Bringer (PC Engine CD)

*Death Bringer - The Knight of Darkness* (デスブリンガー, Telenet Japan, 1990) es un juego de rol en primera persona
para PC Engine CD. Es un port de un clásico de 1988 para PC-9801 que solo salió en Japón. El protagonista, un joven
aventurero del pueblo de Solon, se enfrenta a los Caballeros de Diga y al libro sagrado de las tinieblas que da
nombre al juego.

- **Título en español:** *Death Bringer - El Caballero de la Oscuridad*
- **Versión:** 1.0
- **Estado:** traducción completa y mejoras
- **Requisito:** **System Card 3.0** (Super CD-ROM²). El parche requiere memoria extra.
- **Descarga:** [Death-Bringer-PCE-T-Es-v1.0.zip](https://github.com/vorvek/Vorvek.LocTraducciones/releases/download/death-bringer-pce-v1.0/Death-Bringer-PCE-T-Es-v1.0.zip)

![Subtítulos](images/deathbringer-pce-subtitulos.png)
![Diálogo](images/deathbringer-pce-dialogo.png)

## Qué incluye

- **Traducción de todos los textos:** diálogos, menús, tiendas, objetos, armas, hechizos, enemigos, lugares y mensajes.
- **Fuente nueva de ancho variable** para los diálogos y los menús, con acentos, ñ, ¿ y ¡.
- **Fuente pequeña** con minúsculas, acentos y ñ para los rótulos, los combates y la pantalla de estado.
- **Pantalla de introducción de nombre con alfabeto latino.**
- **Subtítulos en español para todas las escenas habladas.**

## Mejoras

El port de PC Engine de este juego se hizo con prisas, así que adicionalmente se le ha dado un lavado de cara para hacerlo
algo más agradable de jugar:

- **Exploración más ágil:** en la ciudad, los giros y los pasos tardan la mitad (la vista 3D usa una tabla
  precalculada en lugar de una búsqueda lenta).
- **Vuelta más rápida a la calle** después de una tienda, una habitación o la pantalla de estado.
- **La vista 3D se queda en pantalla**, con todas sus paredes, mientras hay una caja de texto (el original la ponía en
  negro), y al cerrar la caja ya no hay un momento en negro.
- **Cursor nuevo:** una mano que señala, fija, en todos los menús y listas. Se ha introducido para utilizar un poco mejor
 el espacio en la interfaz y permitir palabras más largas.
- **Colores:** los cambios de paleta se hacen durante el retrazado vertical, así que en hardware real ya no aparecen
  líneas cortas al abrir o cerrar cajas, ni el fondo amarillo al descansar o al cambiar de zona.

![Menú de conversación](images/deathbringer-pce-menu.png)
![Tienda](images/deathbringer-pce-tienda.png)
![Pantalla de estado](images/deathbringer-pce-estado.png)

## Cómo aplicar el parche

El parche se aplica a la pista 02 (la pista de datos) de un volcado con pistas separadas, como los de Redump. Las
demás pistas (01 y 03 a 28, audio) no cambian. Necesitas una copia que coincida con Redump:

| Disco | Redump | Archivo de origen | CRC32 | SHA-1 |
|---|---|---|---|---|
| *Death Bringer - The Knight of Darkness* (PC Engine CD), TJCD0007 | [disco 2410](http://redump.org/disc/2410/) | `Death Bringer - The Knight of Darkness (Japan) (Track 02).bin` | `cc822800` | `a21ac71bf4dbe05038683ebcd8c4cde0572cbecd` |

1. Aplica el parche a la pista 02 con xdelta UI, Delta Patcher, [Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/)
   o `xdelta3 -d -s original.bin parche.xdelta nuevo.bin`.
2. Sustituye el archivo de la pista 02 por el nuevo, con el mismo nombre.
3. Deja las demás pistas como están y abre el .cue con la System Card 3.0.

El archivo `LEEME.txt` del .zip tiene las instrucciones completas y las sumas de control. Las partidas guardadas con
la versión japonesa funcionan; un nombre escrito con kana se ve con otras letras.

## Notas de traducción

- **Nombres propios en su forma occidental** (Lambard, Remina, Mahavira, Schneefort).
- **«Gaia»:** la escuela de magia de la naturaleza (自然系, "natural") se llama «Gaia» en esta versión, porque
  «Natural» no cabe en las listas de las tiendas y de la pantalla de estado.
- **Pantalla de estado:** las siglas de los atributos son las del original (STR, INT, DEX, POW, CON, H P, M P).
- **Formas cortas:** cada nombre tiene un espacio fijo en el disco, y algunos nombres de las listas usan una forma corta.
- **El personaje principal no tiene nombre canónico.** En el manual simplemente aparece como "Protagonista".

## Créditos

Traducción, programación y gráficos: Vorvek.Loc Traducciones.
