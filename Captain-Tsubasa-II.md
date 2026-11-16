# Captain Tsubasa Vol. II: Super Striker (NES)

*Captain Tsubasa Vol. II: Super Striker* (Tecmo, 1990) es la segunda parte de *Captain Tsubasa* para
Famicom. Tsubasa juega la Copa Río en Brasil, y la historia sigue con el campeonato escolar, la Copa Japón y
el Mundial. Los partidos se juegan como un juego de rol: cada vez que un rival se acerca, se elige una orden y
una narración cuenta lo que pasa. El juego solo salió en Japón; este parche lo localiza al español desde el
japonés, con los nombres del doblaje español de la serie de 1983-1986.

- **Título en español:** *Campeones - Oliver y Benji - Supergoleador*
- **Versión:** 1.5
- **Estado:** localización completa
- **Descarga:** [Captain-Tsubasa-II-NES-T-Es-v1.5.zip](https://github.com/vorvek/Vorvek.LocTraducciones/raw/main/captain-tsubasa-ii-super-striker-nes/Captain-Tsubasa-II-NES-T-Es-v1.5.zip)

![Pantalla de título](images/tsubasa2-titulo.png)

## Qué se hizo

- **Historia completa:** la Copa Río, el campeonato escolar, la Copa Japón, el Mundial y el final del juego.
- **Narraciones de los partidos** traducidas desde el japonés, con los gritos de los jugadores y los nombres de
  los tiros especiales.
- **Reuniones del equipo**, con los datos de cada rival.
- **Nombres del doblaje español** de la serie de 1983: Oliver, Benji, Tom, Mark Lenders, Julian Ross, Bruce,
  Patty...; y los equipos Newteam, Tojú, Muppet, Flynet...
- **Título** con el logotipo de la serie *Campeones: Oliver y Benji* y el subtítulo *Supergoleador*, también en
  su versión pequeña de la presentación de los partidos.
- **Menús y fichas** con palabras completas: Control, Despeje, Disputa, Regate, Segada, Bloqueo...
- **Lista de lanzadores** de faltas, córneres y penaltis en dos columnas, con los nombres completos.
- **Fuente** nueva con minúsculas y acentos en el sitio de los kanas. Algunos nombres largos usan combinaciones
  de dos letras más estrechas en un único espacio para caber.
- **Contraseña** con letras, números y signos que no se confunden entre sí.
- **ROM ampliada** de 256 a 512 KB de programa para que quepa el texto en español.

![Presentación del partido](images/tsubasa2-presentacion.png)
![Reunión del equipo](images/tsubasa2-reunion.png)
![Equipo](images/tsubasa2-equipo.png)
![Ficha del jugador](images/tsubasa2-ficha.png)
![Partido](images/tsubasa2-partido.png)
![Contraseña](images/tsubasa2-contrasena.png)

## Cómo aplicar el parche

Necesitas el cartucho japonés que coincida con No-Intro: *Captain Tsubasa II - Super Striker (Japan)*. Hay un
parche para el archivo con cabecera y otro para el archivo sin cabecera.

| Archivo de origen | Tamaño | CRC32 | SHA-1 |
|---|---|---|---|
| `Captain Tsubasa II - Super Striker (Japan).nes` | 393.232 bytes | `149dac0c` | `49bb04a2165f80d1eb936b259e68cb9cf2b57143` |
| `Captain Tsubasa II - Super Striker (Japan).unh` (sin cabecera) | 393.216 bytes | `31b44c65` | `ad2ec724d6e2dc8e396995431dd2e10995222ed8` |

Si tu archivo tiene otra cabecera de 16 bytes, quítala y usa el parche sin cabecera.

1. Aplica el parche que corresponda con xdelta UI, Delta Patcher,
   [Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/) o
   `xdelta3 -d -s original.nes parche.xdelta nuevo.nes`.
2. El resultado mide 655.376 bytes (CRC32 `0d3d2d42`).

El archivo `LEEME.txt` del .zip tiene las instrucciones completas.

## Notas

- Los nombres siguen el doblaje español de la serie de 1983. Nankatsu es el Newteam, y su instituto, el Colegio
  Newpi. Los extranjeros que no tienen nombre en el doblaje se quedan como están. Las técnicas que no salen en
  el doblaje se han traducido desde el japonés.
- **Becky Pearson:** Youko Katagiri se creó para este juego y no aparece en ninguna otra parte. Es la hermana de
  Katagiri, que en el doblaje español se llama Kirk Pearson, así que aquí se llama Becky Pearson.
- El entrenador Takahashi mantiene su nombre.
- La casilla F (Fin) de la pantalla de contraseña termina de escribirla.

## Fallo del juego corregido

El parche corrige un fallo de experiencia del juego original. Cada partido tiene un valor de recompensa (W), y los
puntos de una acción, como marcar un gol o ganar un duelo, salen de W / 4. W ocupa dos bytes, y al dividirlo el
código original movía esos bytes en el orden equivocado y perdía el byte alto. Mientras W no pasa de 255 no se nota.
Desde Francia, W vale 266 o más, y el cálculo solo usaba lo que pasaba de 256: con 266 usaba 10, así que un gol daba
1 punto en lugar de 49.

Con el parche, esos puntos siguen subiendo hasta el final del juego. Los partidos anteriores a Francia no cambian, ni
tampoco la experiencia que se recibe por ganar o perder un partido.

## Mecánicas del juego (spoilers)

La página [Captain Tsubasa II: mecánicas del juego](Captain-Tsubasa-II-Mecanicas) explica, a partir del código del
juego, cómo funcionan los partidos, las técnicas, la experiencia, los torneos, los rivales y la contraseña.
