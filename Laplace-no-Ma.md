# Laplace no Ma (PC Engine Super CD-ROM²)

*Laplace no Ma* (ラプラスの魔, Human, 1993) es un juego de rol de terror ambientado en Nueva Inglaterra en 1924.
Un grupo de investigadores entra en la mansión Weathertop, en el pueblo de Newcam, para descubrir qué ocurrió
con su dueño.

- **Versión:** 0.9 (beta)
- **Estado:** traducción completa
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

El juego necesita la System Card 3.0. El archivo `LEEME.txt` del .zip tiene las instrucciones completas y las sumas de control.

## ¡Esto apesta! ¡No me deja crear un personaje!

- En la pantalla de estadísticas, el botón OK solo se activa si las estadísticas permiten al menos una clase:
  Detective (Vigor 8), Periodista (Análisis 7 y Percepción 7), Científico (Análisis 8 y Voluntad 6),
  Diletante (Análisis, Voluntad y Percepción 5) o Médium (Voluntad 6 y Percepción 8).

## Spoiler: la fecha de nacimiento y las características iniciales

<details>
<summary>Mostrar (detalles internos del juego)</summary>

La fecha de nacimiento decide el **signo del zodiaco** del personaje, y cada signo da unas características base fijas.
Después el juego suma ajustes según las **letras del nombre** y el **sexo**. Nada de esto es aleatorio: con el mismo
nombre, sexo y fecha salen siempre los mismos valores. Solo los **puntos extra** son aleatorios.
El juego no muestra el signo en ningún sitio; los nombres de los signos son nuestra interpretación de las fechas.

### Características base por signo

| Signo | Fechas | Vigor | Análisis | Voluntad | Percepción | Carisma | Suerte |
|---|---|---|---|---|---|---|---|
| Capricornio | 22 dic – 20 ene | 2 | 5 | 5 | 3 | 4 | 2 |
| Acuario | 21 ene – 19 feb | 3 | 5 | 3 | 5 | 3 | 2 |
| Piscis | 20 feb – 20 mar | 3 | 4 | 2 | 5 | 4 | 3 |
| Aries | 21 mar – 20 abr | 4 | 3 | 5 | 2 | 4 | 3 |
| Tauro | 21 abr – 21 may | 4 | 4 | 3 | 4 | 3 | 3 |
| Géminis | 22 may – 21 jun | 3 | 5 | 2 | 3 | 5 | 4 |
| Cáncer | 22 jun – 22 jul | 3 | 5 | 2 | 4 | 4 | 3 |
| Leo | 23 jul – 23 ago | 6 | 3 | 5 | 2 | 2 | 2 |
| Virgo | 24 ago – 23 sep | 2 | 4 | 3 | 5 | 4 | 3 |
| Libra | 24 sep – 23 oct | 4 | 3 | 3 | 3 | 4 | 4 |
| Escorpio | 24 oct – 22 nov | 4 | 4 | 3 | 4 | 4 | 2 |
| Sagitario | 23 nov – 21 dic | 5 | 3 | 4 | 2 | 4 | 3 |

### Ajuste por el nombre

El nombre tiene 7 posiciones, y las vacías también cuentan. Cada posición suma lo siguiente (ninguna característica baja de 0):

| Letras | Efecto |
|---|---|
| a i q y · F N V · 7 · ü Ü | Voluntad +1, Suerte +1 |
| b j r z · G O W · 0 8 · Á · **posición vacía** | Carisma +1 |
| c k s · H P X · 1 9 · á | Análisis +1 |
| d l t · A I Q Y · 2 · é É | Vigor +1, Voluntad −1 |
| e m u · B J R Z · 3 · í Í | Voluntad +1, Carisma −1, Suerte −1 |
| f n v · C K S · 4 · ó Ó | Percepción +1, Carisma +1 |
| g o w · D L T · 5 · ú Ú | Vigor −1, Análisis +1 |
| h p x · E M U · 6 · ñ Ñ | Vigor +1 |

Un nombre corto gana carisma: cada posición vacía da Carisma +1.

### Ajuste por el sexo

- Varón: Vigor +1.
- Mujer: Percepción +1.
- Al final, ninguna característica queda en 0 (sube a 1).

### Puntos extra

Aleatorios: entre 5 y 9 (tres de cada cuatro veces) o entre 5 y 14 (una de cada cuatro). No dependen de la fecha.

Comprobado en el emulador con dos personajes de prueba; no hemos encontrado otros usos de la fecha en el juego.

</details>

![Final](images/laplace-voice-end.png)

## Créditos

Traducción y programación: Vorveloc Traducciones.
