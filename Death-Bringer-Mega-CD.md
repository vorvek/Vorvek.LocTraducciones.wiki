# Death Bringer (Mega-CD)

*Death Bringer* (デスブリンガー, Telenet Japan, 1992) es un juego de rol en primera persona. Es un port de un clásico
de 1988 para PC-9801 que tuvo un lanzamiento limitado a Japón. El protagonista, un joven aventurero del pueblo de Solon,
se enfrenta a los Caballeros de Diga y al libro sagrado de las tinieblas que da nombre al juego.

- **Título en español:** *Death Bringer - El Caballero de la Oscuridad*
- **Versión:** 1.1
- **Estado:** traducción completa y mejoras
- **Descarga:** [Death-Bringer-MegaCD-T-Es-v1.1.zip](https://github.com/vorvek/Vorvek.LocTraducciones/releases/download/death-bringer-mega-cd-v1.1/Death-Bringer-MegaCD-T-Es-v1.1.zip)

![Introducción](images/deathbringer-mcd-subtitulos.png)
![Pantalla del nombre](images/deathbringer-mcd-nombre.png)

## Qué incluye

- **Traducción de todos los textos:** diálogos, menús, tiendas, objetos, armas, hechizos, enemigos, lugares y mensajes.
- **Fuente nueva de ancho variable**, dibujada a mano, con acentos, ñ, ¿ y ¡.
- **Pantalla del nombre con letras latinas:** mayúsculas, minúsculas, letras con acento, ñ y apóstrofo (el botón B
  cambia de página entre mayúsculas y minúsculas).
- **Subtítulos en español para las escenas habladas:** la introducción, la historia del comienzo, las escenas de fin de
  partida y el final.
- **Créditos del principio y del final** redibujados en español.
- **Pantalla de estado, combates y tiendas** en español, también los rótulos que el original tiene en inglés.

## Mejoras

El port de Mega-CD es bastante mediocre, así que adicionalmente se le ha dado un lavado de cara para hacerlo un poco más agradable de jugar:

- **Exploración más ágil:** el mando se lee en cada fotograma y ya no se pierden pulsaciones cortas; los pasos y giros
  son un 27 % más rápidos, porque la vista 3D solo se redibuja cuando cambia.
- **Combates:** la pantalla de combate aparece antes (unos 0,6 segundos menos de espera).
- **Cargas más rápidas** al cambiar de zona y al empezar las escenas.
- **Un solo fundido al entrar en una zona:** el original hacía aparecer la vista 3D dos veces seguidas.
- **Flechas de movimiento:** las flechas de giro y de avance se quedan en pantalla medio segundo (en el original se
  borraban al momento, ¡pero solo a veces!), debajo de los rótulos de lugar.
- **Diálogos letra a letra:** el texto aparece letra a letra; cualquier botón (A, B, C o Start) muestra la página
  entera. Se han mejorado las rutinas de dibujado de cajas de texto también para que sean algo más fluidas.

![Diálogo](images/deathbringer-mcd-dialogo.png)
![Combate](images/deathbringer-mcd-combate.png)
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

- **El personaje principal no tiene nombre canónico.** En el manual simplemente aparece como "Protagonista".
- **Nombres propios en su forma occidental** (Lambard, Milena, Mahavira, Schneefort). Los nombres de lugar formados por
  palabras inglesas se traducen (Paso de las Nubes, las Cumbres Oscuras).
- **Abreviaturas de la pantalla de estado:** FUE (fuerza), POD (poder), PV (puntos de vida), INT (inteligencia), DES (destreza), PM (puntos de magia), NM (nivel de magia).
- **«Gaia»:** la escuela de magia de la naturaleza (自然系, "natural") se llama «Gaia», como en la versión de
  PC Engine CD. Las escuelas de magia usan nombres cortos: Aire, Fuego, Tierra, Agua, Mente, Gaia y Vida.
- **Formas cortas:** cada nombre tiene un espacio fijo en el disco, y algunos nombres de las listas usan una forma corta.
  En los combates, los estados usan cinco letras: CAÍDO, HECHZ (hechizado), PARAL (paralizado), PETRF (petrificado)
  y SUEÑO. En la ventana del grupo en combate, cuatro compañeros usan una forma corta: Sumero (Sumerogi),
  Lara (Laraarcas), Zenos (Zenosbalf) y Arion (Arionora).
- **Memoria del programa:** se reorganiza la memoria del programa de la introducción para dar espacio a la traducción
  y a los subtítulos, así como a las rutinas mejoradas.

## Créditos

Traducción, programación y gráficos: Vorvek.Loc Traducciones.
