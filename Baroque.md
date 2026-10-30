# Baroque (Sega Saturn y PlayStation)

*Baroque* (バロック, Sting, 1998) es un juego de rol en 3D en el que se baja por las plantas de una torre. Tras la
Gran Ola de Calor, el mundo está deformado y sus habitantes viven atrapados en sus propios delirios. El protagonista
despierta sin recuerdos y con un sentimiento de culpa que no sabe explicar. El Arcángel le da el Fusil Angélico y le
ordena bajar al fondo de la Torre del Nervio para purificar al Dios de la Creación y la Preservación. Cada muerte
devuelve al protagonista a la superficie, y con cada despertar el mundo y la historia avanzan un poco más.

La traducción cubre tres discos:

- **Baroque** (Sega Saturn, 1998), el juego original.
- **Baroque: Yuganda Mousou** (PlayStation, 1999), la versión de PlayStation, con cambios y contenido nuevo.
- **Baroque Report - CD Data File** (Sega Saturn, 1997), un disco de extras con imágenes, vídeos, personajes y
  material de promoción.

- **Título en español:** *Baroque: Delirios distorsionados*
- **Versión:** 1.0
- **Estado:** traducción completa
- **Descarga:**
  - Sega Saturn: [Baroque-Saturn-T-Es-v1.0.zip](https://github.com/vorvek/Vorvek.LocTraducciones/releases/download/baroque-saturn-ps1-v1.0/Baroque-Saturn-T-Es-v1.0.zip)
  - PlayStation: [Baroque-Yuganda-Mousou-PS1-T-Es-v1.0.zip](https://github.com/vorvek/Vorvek.LocTraducciones/releases/download/baroque-saturn-ps1-v1.0/Baroque-Yuganda-Mousou-PS1-T-Es-v1.0.zip)
  - Disco de datos: [Baroque-Report-Saturn-T-Es-v1.0.zip](https://github.com/vorvek/Vorvek.LocTraducciones/releases/download/baroque-saturn-ps1-v1.0/Baroque-Report-Saturn-T-Es-v1.0.zip)

![Pantalla de título (PlayStation)](images/baroque-ps1-titulo.png)
![Pantalla de título (Sega Saturn)](images/baroque-saturn-titulo.png)

## Qué incluye

- **Todo el texto de los dos juegos:** diálogos de la ciudad y de la torre, objetos y sus descripciones, mensajes
  de la partida y menús. Los dos juegos comparten un único guion en español.
- **Fuente nueva de ancho variable** con acentos, ñ, ¿, ¡ y « ».
- **Menús:** menú del título, opciones, controles, ajuste de brillo, partidas guardadas, ranking y pantalla para
  escribir el nombre, con un teclado de letras latinas, acentos y signos.
- **Gráficos redibujados en español:** pantallas de título, menús, ranking, ventana de objetos, rótulos de cambio de
  estrato, indicador de nivel y el mensaje final.
- **Subtítulos en español en los vídeos:** la introducción y los finales en los dos juegos, y el vídeo promocional
  de PlayStation. El texto japonés grabado en la imagen se ha cubierto con una franja negra con el texto en español.
- **Disco de datos:** los textos del menú, las imágenes de las ocho secciones, los nombres de los personajes, los
  créditos del equipo, el material de promoción, las tarjetas del visor 3D y los subtítulos del vídeo RMV.

![Introducción (PlayStation)](images/baroque-ps1-intro.png)
![Controles (PlayStation)](images/baroque-ps1-controles.png)
![Controles (Sega Saturn)](images/baroque-saturn-controles.png)
![Objetos (Sega Saturn)](images/baroque-saturn-objetos.png)
![Cambio de estrato (Sega Saturn)](images/baroque-saturn-estrato.png)
![Menú del disco de datos](images/baroque-report-menu.png)

## Cómo aplicar el parche

Cada .zip tiene un parche para la pista 1 (la pista de datos) de un volcado con pistas separadas, como los de Redump.
La pista 2 (audio) no cambia. Necesitas una copia que coincida con Redump:

| Disco | Redump | Archivo de origen | CRC32 | SHA-1 |
|---|---|---|---|---|
| *Baroque* (Sega Saturn), T-33901G, versión 1.004 | [disco 5156](http://redump.org/disc/5156/) | `Baroque (Japan) (Track 1).bin` | `c2310647` | `a0851d3f94e338f2710e4f5978ec07a69ea9ab81` |
| *Baroque: Yuganda Mousou* (PlayStation), edición limitada (Genteiban), SLPM-86328 | [disco 36021](http://redump.org/disc/36021/) | `Baroque - Yuganda Mousou (Japan) (Track 1).bin` | `144dabcd` | `91c379b48eba6cf55cb057c3f89bae23725cc85a` |
| *Baroque Report - CD Data File* (Sega Saturn), 610-6848, edición no venal | [disco 41883](http://redump.org/disc/41883/) | `Baroque Report - CD Data File (Japan) (Track 1).bin` | `0fe6dd1c` | `d1e0498bf85cf4fab9f7a7be0836d249c18c2b84` |

La reedición Major Wave de la versión de PlayStation (SLPM-86759) tiene otra pista de datos, y el parche no sirve
para ella.

1. Aplica el parche a la pista 1 con xdelta UI, Delta Patcher, [Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/)
   o `xdelta3 -d -s original.bin parche.xdelta nuevo.bin`.
2. Pon al archivo nuevo el nombre que indica el .cue incluido (o edita la primera línea FILE del .cue).
3. Deja la pista 2 como está, en la misma carpeta.

El archivo `LEEME.txt` de cada .zip tiene las instrucciones completas y las sumas de control.

## Notas de traducción

- **Fuente:** la traducción parte del japonés. El trabajo de traducción de
  [The Nerve Tower](https://nervetower.neocities.org) ha servido como referencia para el significado y los términos.
- **Título:** 歪んだ妄想 (*Yuganda Mousou*), el subtítulo de la versión de PlayStation, se traduce como «Delirios
  distorsionados». Bajo el logotipo de Sega Saturn y del disco de datos se ha conservado la lectura en katakana
  バロック (Barokku), como elemento del diseño original.
- **«BF»:** en el anillo del indicador y en el rótulo de cambio de estrato se ha dejado la abreviatura inglesa «BF»
  (*Basement Floor*, «planta de sótano»). Se probaron alternativas en castellano como «PS» o «PdS», pero ninguna se
  leía bien ni quedaba bien en el gráfico, así que se optó por conservar la original.
- **Nivel:** «LEVEL» y «LV» pasan a «NIVEL» y «NV». Las abreviaturas que ya estaban en inglés en el original (EXP,
  HP, VT, ATK y DEF) se mantienen.
- **Nombres:** los términos descriptivos se traducen por su significado (por ejemplo, *Sense Sphere* = Esfera
  Sensorial) y los nombres propios se mantienen (Koriel, Malkuth).
- **Equipo de desarrollo:** los nombres del disco de datos siguen la grafía latina de los créditos finales de los
  propios juegos.
- **Lo que queda en japonés:** las canciones, algunos fragmentos de texto muy rápidos de las secuencias finales y el
  audio del disco de datos. Las postales POST1 a POST4 del disco de datos llevan un poema en inglés sobre la
  ilustración y se mantienen como en el original.

## Cuñas de radio del disco de datos

El audio de las tres cuñas de radio (CM01 a CM03) se ha dejado en japonés. Esta es su transcripción en español:

**Cuña 1**
> ¡Ayuda! ¡Ayuda! ¡Ayuda!
> ¿Cómo podrán sanarse nuestros pecados?
> ¿Por qué no me sujetaste todo el tiempo?
> ¡Que nos desgarren así es lo peor!
> Eso es en sí un delirio distorsionado.
> Es el barroco. ¿No lo entiendes?
> Ayuda.
> Baroque.

**Cuña 2**
> ¡Ayuda, ayuda, ayuda, ayuda!
> ¿Cómo podrán sanarse nuestros pecados?
> ¿La Torre del Nervio? ¿Es mejor no ir allí?
> Eso es en sí un delirio distorsionado. Es el barroco. ¿No lo entiendes?
> ¡Ayuda!
> Baroque para Sega Saturn. Presentado por Sting.

**Cuña 3**
> Cuando el calendario llegaba al año 2000,
> el mundo empezó a deformarse poco a poco
> y la superficie se encaminó a toda prisa hacia su ruina.
> Sting levanta en Saturn un mundo apocalíptico
> y lanza al mundo un RPG en 3D: esto es Baroque.

## Créditos

Traducción, programación y gráficos: Vorvek.Loc Traducciones.

Gracias al trabajo de traducción de [The Nerve Tower](https://nervetower.neocities.org), que ha servido como referencia.
