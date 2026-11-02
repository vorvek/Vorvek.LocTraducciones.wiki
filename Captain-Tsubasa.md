# Captain Tsubasa (NES)

*Captain Tsubasa* (Tecmo, 1988) es el primer juego de *Campeones: Oliver y Benji* para Famicom y la base de
*Tecmo Cup - Football Game*. Oliver lleva al Newteam por el torneo escolar y, después, a la selección juvenil
de Japón por el torneo de Francia. Los partidos se juegan como un juego de rol: cada vez que un rival se
acerca, se elige una orden y una narración cuenta lo que pasa. El juego solo salió en Japón; este parche lo
traduce al español desde el japonés, con los nombres del doblaje español de la serie.

- **Título en español:** *Campeones: Oliver y Benji*
- **Versión:** 1.3
- **Estado:** localización completa
- **Descarga:** [Captain-Tsubasa-NES-T-Es-v1.3.zip](https://github.com/vorvek/Vorvek.LocTraducciones/raw/main/captain-tsubasa-nes/Captain-Tsubasa-NES-T-Es-v1.3.zip)

![Pantalla de título](images/tsubasa-titulo.png)

## Qué se hizo

- **Narraciones de los partidos** traducidas desde el japonés, con los nombres de los tiros especiales del
  doblaje: T. del Tigre, T. con efecto, Catapulta, Tigre Gemelo, T. Deslizante, Cañonazo, Ataque Eiffel...
- **Historia completa:** las escenas del torneo escolar y del torneo juvenil de Francia, la aventura por
  París para buscar a Tom, el locutor, las charlas del entrenador y los gritos de los jugadores.
- **Nombres del doblaje español** de la serie de 1983: Oliver, Benji, Tom, Mark Lenders, Julian Ross, Bruce,
  Patty...; y los equipos Newteam, Tojú, Muppet, Flynet, Hotdog...
- **Introducción y título** en español, con el logotipo de la serie *Campeones: Oliver y Benji* en lugar
  del japonés, también en su versión pequeña de la presentación de los partidos.
- **Menús y estadísticas** con palabras completas: Vigor, Regate, Pase, Tiro, Segada, Marca, Corte...
  La posición del jugador (GK, DF, MF, FW, CF) se muestra en azul celeste junto al nombre, en una sola
  casilla.
- **Fuente** nueva con minúsculas y acentos en el sitio de los kanas. Los nombres largos (Victorino,
  Schneider, Hernández, Montgomery) usan letras más estrechas para caber en los recuadros del partido.
- **Contraseña** con letras, números y signos que no se confunden entre sí.
- **ROM ampliada** de 128 a 256 KB de programa para que quepa el texto en español.

![Introducción](images/tsubasa-intro.png)
![El locutor](images/tsubasa-anuncio.png)
![Presentación del partido](images/tsubasa-torneo.png)
![Charla del entrenador](images/tsubasa-entrenador.png)
![Narración del partido](images/tsubasa-comentario.png)
![Menú de órdenes](images/tsubasa-menu.png)
![Pase](images/tsubasa-pase.png)
![Defensa](images/tsubasa-defensa.png)
![Plantilla](images/tsubasa-equipo.png)

## Cómo aplicar el parche

Necesitas el cartucho japonés que coincida con No-Intro: *Captain Tsubasa (Japan)*. Hay un parche para el
archivo con cabecera y otro para el archivo sin cabecera.

| Archivo de origen | Tamaño | CRC32 | SHA-1 |
|---|---|---|---|
| `Captain Tsubasa (Japan).nes` | 262.160 bytes | `0f68ed1b` | `ba366fefe13a3746510acab2fe73d4db1fd8dce4` |
| `Captain Tsubasa (Japan).unh` (sin cabecera) | 262.144 bytes | `f3f1269d` | `16a5c45c00862cd2f9c190117f91a8e4c142e8b5` |

Si tu archivo tiene otra cabecera de 16 bytes, quítala y usa el parche sin cabecera.

1. Aplica el parche que corresponda con xdelta UI, Delta Patcher,
   [Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/) o
   `xdelta3 -d -s original.nes parche.xdelta nuevo.nes`.
2. El resultado mide 393.232 bytes (CRC32 `efce6caf`).

El archivo `LEEME.txt` del .zip tiene las instrucciones completas.

## Notas

- Los nombres siguen el doblaje español de la serie de 1983. Los personajes que no salen en ella (Diaz,
  Pierre, Schneider, Napoleón...) llevan el nombre que se les dio después en España.
- En la charla del descanso, el texto se escribe sobre las líneas del menú sin borrarlas. El juego original
  hace lo mismo.

## Mecánicas del juego (spoilers)

La página [Captain Tsubasa: mecánicas del juego](Captain-Tsubasa-Mecanicas) explica, a partir del código del
juego, cómo funcionan el Vigor, los duelos, los tiros especiales, la experiencia y los niveles, y da las
estadísticas de todos los rivales. Revela los dos torneos.
