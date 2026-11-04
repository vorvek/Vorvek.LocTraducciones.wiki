# Death Bringer (Mega-CD)

*Death Bringer* (デスブリンガー, Telenet Japan, 1992) es un juego de rol en primera persona que solo salió en Japón
para Mega-CD. El protagonista, un joven aventurero del pueblo de Solon, se enfrenta a los Caballeros de Diga y al
libro sagrado de las tinieblas que da nombre al juego. La versión de PC Engine CD es un juego distinto y tendrá su
propio parche.

- **Título en español:** *Death Bringer - El Caballero de la Oscuridad*
- **Versión:** 1.0
- **Estado:** traducción completa
- **Descarga:** [Death-Bringer-MegaCD-T-Es-v1.0.zip](https://github.com/vorvek/Vorvek.LocTraducciones/releases/download/death-bringer-mega-cd-v1.0/Death-Bringer-MegaCD-T-Es-v1.0.zip)

![Introducción](images/deathbringer-mcd-subtitulos.png)
![Pantalla del nombre](images/deathbringer-mcd-nombre.png)

## Qué incluye

- **Traducción de todos los textos:** diálogos, menús, tiendas, objetos, armas, hechizos, enemigos, lugares y mensajes.
- **Fuente nueva de ancho variable**, dibujada a mano, con acentos, ñ, ¿ y ¡.
- **Pantalla del nombre con letras latinas:** mayúsculas, minúsculas, letras con acento, ñ y apóstrofo (el botón B
  cambia de página). El nombre tiene hasta 6 letras.
- **Subtítulos en español para las escenas habladas:** la introducción, la historia del comienzo, las escenas de fin de
  partida y el final.
- **Créditos del principio y del final** redibujados en español.
- **Pantalla de estado, combates y tiendas** en español, también los rótulos que el original tiene en inglés.
- **Flechas de movimiento:** las flechas de giro y de avance se quedan en pantalla medio segundo (en el original se
  borraban al momento), debajo de los rótulos de lugar.

![Diálogo](images/deathbringer-mcd-dialogo.png)
![Tienda](images/deathbringer-mcd-tienda.png)
![Menú de campamento](images/deathbringer-mcd-campamento.png)
![Créditos](images/deathbringer-mcd-creditos.png)

## Cómo aplicar el parche

El parche se aplica a la pista 01 (la pista de datos) de un volcado con pistas separadas, como los de Redump. Las
pistas de audio (02 a 14) no cambian. Necesitas una copia que coincida con Redump:

| Disco | Redump | Archivo de origen | CRC32 | SHA-1 |
|---|---|---|---|---|
| *Death Bringer* (Mega-CD), T-49034 | [disco 41901](http://redump.org/disc/41901/) | `Death Bringer (Japan) (Track 01).bin` | `ef2969c5` | `11e848751ab37e7819f0a383ac411ccae47a350d` |

1. Aplica el parche a la pista 01 con xdelta UI, Delta Patcher, [Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/)
   o `xdelta3 -d -s original.bin parche.xdelta nuevo.bin`.
2. Pon al archivo nuevo el nombre que indica el .cue incluido (o edita la primera línea FILE del .cue).
3. Deja las pistas de audio como están, en la misma carpeta.

El archivo `LEEME.txt` del .zip tiene las instrucciones completas y las sumas de control.

## Notas de traducción

- **El protagonista no tiene nombre por defecto:** el jugador lo escribe al empezar, como en el original.
- **Nombres propios en su forma occidental** (Lambard, Milena, Mahavira, Schneefort). Los nombres de lugar formados por
  palabras inglesas se traducen (Paso de las Nubes, las Cumbres Oscuras).
- **Tratamiento:** «usted» con desconocidos, tenderos, sacerdotes y nobles; «tú» con amigos, familia, niños y enemigos.
- **Abreviaturas de la pantalla de estado:** FUE (fuerza), POD (poder), PV (puntos de vida), INT (inteligencia), DES (destreza), PM (puntos de magia), NM (nivel de magia).
- **Formas cortas:** cada nombre tiene un espacio fijo en el disco, y algunos nombres de las listas usan una forma corta.

## Créditos

Traducción, programación y gráficos: Vorvek.Loc Traducciones.
