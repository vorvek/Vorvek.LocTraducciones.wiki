# Tecmo Cup - Football Game (NES)

*Tecmo Cup - Football Game* (Tecmo, 1992) es la versión occidental de *Captain Tsubasa* para NES, con otros
nombres de personajes y equipos. Robin Field, hijo de un futbolista famoso, lleva a su equipo por el torneo
nacional y después por la Copa Tecmo. Los partidos se juegan como un juego de rol: cada vez que un rival se
acerca, se elige una orden y una narración cuenta lo que pasa. España recibió una versión en español con
muchos errores; este parche la traduce de nuevo. Además, la versión europea desactivó parte del contenido
de la versión japonesa que se ha restaurado también.

- **Título en español:** *Copa Tecmo*
- **Versión:** 1.4
- **Estado:** retraducción completa y contenido rehabilitado
- **Descarga:** [Tecmo-Cup-Football-Game-NES-T-Es-v1.4.zip](https://github.com/vorvek/Vorvek.LocTraducciones/raw/main/tecmo-cup-football-game-nes/Tecmo-Cup-Football-Game-NES-T-Es-v1.4.zip)

![Pantalla de título](images/tecmocup-titulo.png)

## Qué se hizo

- **Narraciones de los partidos** traducidas de nuevo desde el japonés de *Captain Tsubasa*. Las líneas de
  cada mensaje están en el orden correcto: donde la versión española decía "Núm 10, Núm 7, Núm 3 rodeados",
  ahora se lee "¡Nº 10, Nº 7 y Nº 3 lo rodean!"; "la pelota se detiene" es ahora "¡La pelota pierde fuerza!".
  Las palabras de acción son sustantivos completos ("¡Tiro de Robin!", "¡Bloqueo de John!").
- **Mensajes recuperados:** unos 70 mensajes que la versión inglesa dejó en japonés y la española desactivó:
  noticias del marcador, tripletes, gritos de los porteros, rivales, bromas de los gemelos y las cuatro
  páginas con las reglas de la tanda de penaltis.
- **Historia, entrenador y anuncios** traducidos desde el inglés de Tecmo, que escribió estas escenas para
  esta versión. Vuelven los chistes que la versión española había quitado ("¡TECMO SUPER BOWL!",
  "¡Oppekepe!", "¡Mi verdadero nombre es Ryu Hayabusa!") y los textos que había cortado.
- **Menús y estadísticas** con palabras completas: Tiro, Pase, Regate, Combi; Marca, Corte, Segada, Espera;
  Vigor y Nivel; el menú del entrenador (INFO, NOTAS, JUGAR, TABLA, EQUIPO) según el original japonés.
  "¿Y ahora?" y "¿A quién?" se redibujaron en la fuente pequeña del juego.
- **Fuente** con acentos, mayúsculas acentuadas y el signo º; también en la fuente de la introducción.
- **ROM ampliada** de 128 a 256 KB de programa para que quepa el texto en español, con una cabecera NES 2.0
  que indica que el juego es PAL.
- **Experiencia corregida:** en la versión española, la experiencia de los goles, las paradas y los balones
  recuperados iba al portero o a nadie. Ahora va al jugador que hace la acción (ver [mecánicas del
  juego](Tecmo-Cup-Football-Game-Mecanicas#un-error-de-la-versión-española)).
- **Marcador** con abreviaturas de tres letras (RAZ, TOP, GEM...); los porteros sin nombre se llaman
  «Portero».
- **Gráficos:** el cambio de gráficos a mitad de pantalla se hace a tiempo. Desaparecen la línea de color
  sobre la esquina de los recuadros en la segunda parte y los fotogramas con la mitad inferior estropeada.

![Introducción](images/tecmocup-intro.png)
![Anuncio del torneo](images/tecmocup-anuncio.png)
![Charla del entrenador](images/tecmocup-entrenador.png)
![Narración del partido](images/tecmocup-comentario.png)
![Menú de órdenes](images/tecmocup-menu.png)
![Descanso](images/tecmocup-descanso.png)
![Plantilla](images/tecmocup-equipo.png)

## Cómo aplicar el parche

Necesitas el cartucho español que coincida con No-Intro: *Tecmo Cup - Football Game (Spain)*. Hay un parche
para el archivo con cabecera y otro para el archivo sin cabecera.

| Archivo de origen | Tamaño | CRC32 | SHA-1 |
|---|---|---|---|
| `Tecmo Cup - Football Game (Spain).nes` | 262.160 bytes | `47f7fe4e` | `7a5c753c2cf7ebfd5cf2cb21e5b382cfb005f33a` |
| `Tecmo Cup - Football Game (Spain).unh` (sin cabecera) | 262.144 bytes | `7f801368` | `6a0b6e0ca8aff6fc78d2d28cc747cacbb5f812ae` |

Si tu archivo tiene otra cabecera de 16 bytes, quítala y usa el parche sin cabecera.

1. Aplica el parche que corresponda con xdelta UI, Delta Patcher,
   [Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/) o
   `xdelta3 -d -s original.nes parche.xdelta nuevo.nes`.
2. El resultado mide 393.232 bytes (CRC32 `ea8e1c23`).

El archivo `LEEME.txt` del .zip tiene las instrucciones completas.

## Notas

- Se mantienen los nombres de Tecmo Cup: personajes, equipos y los tiros especiales de la versión española
  (el Rugido de Damon, el Cañonazo...), solo con la ortografía corregida.
- Se ha eliminado el nombre del jugador al mostrar las opciones defensivas, para dejar más espacio.
- La segunda página de las notas de Anne muestra caracteres sueltos antes del primer partido. El juego
  original hace lo mismo: esa página muestra el resultado del partido anterior.

## Mecánicas del juego (spoilers)

La página [Tecmo Cup - Football Game: mecánicas del juego](Tecmo-Cup-Football-Game-Mecanicas) explica, a
partir del código del juego, cómo funcionan el Vigor, los duelos, los tiros especiales, la experiencia y los
niveles, y da las estadísticas de todos los rivales. Revela todo el torneo. El juego original, *Captain
Tsubasa*, funciona igual: ver [Captain Tsubasa: mecánicas del juego](Captain-Tsubasa-Mecanicas).
