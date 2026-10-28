# Laplace no Ma (PC Engine Super CD-ROM²)

*Laplace no Ma* (ラプラスの魔, Human, 1993) es un juego de rol de terror ambientado en Nueva Inglaterra en 1924.
Un grupo de investigadores entra en la mansión Weathertop, en el pueblo de Newcam, para descubrir qué ocurrió
con su dueño.

- **Versión:** 0.9 (beta)
- **Estado:** traducción completa, pendiente de una partida completa de principio a fin
- **Descarga:** [Laplace-no-Ma-PCE-T-Es-v0.9.zip](https://github.com/vorvek/VorvelocTraducciones/raw/main/laplace-no-ma-pce/Laplace-no-Ma-PCE-T-Es-v0.9.zip)

![Subtítulos en la llegada a Newcam](images/laplace-voice-caption-gap.png)

## Qué se hizo

- **Todo el texto del juego traducido:** diálogos de los diez escenarios, el pueblo, tiendas, hotel, adivina,
  combates, objetos, nombres de monstruos y habilidades (unos 2.700 mensajes).
- **Fuentes nuevas:**
  - fuente de 6x12 píxeles para los mensajes, con dos letras por casilla (el juego original usa una casilla por carácter japonés);
  - letras minúsculas, acentos, ñ, ¿ y ¡ en la fuente de menús de 8x8;
  - **caracteres dobles:** 62 pares de letras estrechas en una sola casilla, para que los nombres largos de objetos quepan en 8 casillas;
  - fuente nueva para las etiquetas de estado (Vigor, Análisis, Voluntad...) y para las clases y habilidades.
- **Creación de personajes:** pantalla de nombre con letras latinas, sexo, fecha de nacimiento, estadísticas, clase y retrato.
- **Menús gráficos redibujados:** 27 menús (tiendas, hotel, campamento, objetos, combate, acciones en la mansión, grupo).
- **Introducción:** subtítulos de la narración inicial y etiquetas del mapa de Massachusetts.
- **Rótulo "Newcam, 1924"** al empezar la partida.
- **Subtítulos nuevos en las escenas narradas** que el original no subtitulaba: la llegada a Newcam (narración y diálogo
  con el anciano) y el final. Los subtítulos siguen la posición real del audio del CD.
- **Casino:** fuente y textos del blackjack.
- **Créditos finales** traducidos.

![Creación de personajes](images/laplace-creacion.png)
![Combate](images/laplace-combate.png)
![Estado](images/laplace-estado.png)
![Menú del grupo](images/laplace-menu-grupo.png)

## Cómo aplicar el parche

Necesitas una copia que coincida con Redump: *Laplace no Ma (Japan)*, [disco 37167](http://redump.org/disc/37167/).
El parche solo cambia la pista 2 (datos).

El .zip trae dos parches .xdelta:

| Tu copia | Parche | Archivo de origen (SHA-1) |
|---|---|---|
| Redump, un .bin por pista | `(Track 02) [...].xdelta` | `Laplace no Ma (Japan) (Track 02).bin` — `f91e497825d0ac8583bbf232e5050c7af699bb8c` |
| Un solo .bin (por ejemplo, extraído de un .chd con `chdman extractcd`) | `[chdman bin] [...].xdelta` | el .bin único — `ffc85e8409f353e6cb71e0c6826b4fe65029282d` |

1. Aplica el parche con xdelta UI, Delta Patcher, [Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/) o
   `xdelta3 -d -s original.bin parche.xdelta nuevo.bin`.
2. Pon al archivo nuevo el nombre que espera el .cue.
3. Opcional, para MiSTer u otros emuladores: `chdman createcd -i juego.cue -o juego.chd`.

El juego necesita la System Card 3.0. El archivo `LEEME.txt` del .zip tiene las instrucciones completas y las sumas de control.

## Notas

- Las partidas guardadas de la versión japonesa funcionan, pero los nombres escritos en kana se ven como letras.
- En la pantalla de estadísticas, el botón OK solo se activa si las estadísticas permiten al menos una clase:
  Detective (Vigor 8), Periodista (Análisis 7 y Percepción 7), Científico (Análisis 8 y Voluntad 6),
  Diletante (Análisis, Voluntad y Percepción 5) o Médium (Voluntad 6 y Percepción 8). Es una regla del juego original.

## Problemas conocidos

- Falta una partida completa de principio a fin.
- La sincronización de los subtítulos de las escenas narradas no se ha comprobado en hardware real ni en MiSTer.
- Algunos nombres del personal en los créditos son lecturas probables de los kanji.

![Final](images/laplace-voice-end.png)

## Créditos

Traducción y programación: Vorveloc Traducciones.
