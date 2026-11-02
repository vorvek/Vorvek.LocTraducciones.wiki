# Gungriffon II (Sega Saturn)

*Gungriffon II* (ガングリフォンII, Game Arts, 1998) es la segunda parte de *Gungriffon: The Eurasian Conflict*, y solo
salió en Japón. El jugador manda un HIGH-MACS de la Legión Extranjera Japonesa en la guerra que empieza en el norte de
África en 2015 y sigue por Rusia y China. Antes de cada misión del modo escenario, la unidad escucha las noticias en una
emisora enemiga, y estas escenas de radio cuentan buena parte de la historia.

- **Título en español:** *Gungriffon II*
- **Versión:** 1.0
- **Estado:** traducción completa
- **Descarga:** [Gungriffon-II-Saturn-T-Es-v1.0.zip](https://github.com/vorvek/Vorvek.LocTraducciones/releases/download/gungriffon-ii-saturn-v1.0/Gungriffon-II-Saturn-T-Es-v1.0.zip)

![Pantalla de título](images/gungriffon2-titulo.png)
![Menú principal](images/gungriffon2-menu.png)

## Qué incluye

- **Todo el texto del juego:** instrucciones de las misiones, datos de las unidades y las armas, mensajes y avisos.
- **Fuente nueva de ancho variable** con acentos, ñ, ¿ y ¡.
- **Subtítulos en español en las 8 escenas de radio,** en las instrucciones de cada misión del modo escenario.
- **Introducción:** los textos de la presentación y el personal.
- **Mensajes de la misión** en la cabina.
- **Menús y pantallas:** menú principal, opciones, asignación de botones, clasificación, selección de misión, de arma y de
  punto, resultado del combate y mapas, con los nombres de lugares.

![Selección de misión](images/gungriffon2-seleccion.png)
![Escena de radio](images/gungriffon2-radio.png)
![Asignación de botones](images/gungriffon2-botones.png)

## Cómo aplicar el parche

El .zip tiene un parche para la pista 1 (la pista de datos) de un volcado con pistas separadas, como los de Redump. Las
pistas de audio no cambian. Necesitas una copia que coincida con Redump:

| Disco | Redump | Archivo de origen | CRC32 | SHA-1 |
|---|---|---|---|---|
| *Gungriffon II* (Sega Saturn), T-4510G, T-4511G, versión 1.001 | [disco 24403](http://redump.org/disc/24403/) | `Gungriffon II (Japan) (Track 01).bin` | `deb1d5d9` | `4a9b2612d5a1642a7adce0228b3b1b9e88d73b82` |

1. Aplica el parche a la pista 1 con xdelta UI, Delta Patcher, [Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/)
   o `xdelta3 -d -s original.bin parche.xdelta nuevo.bin`.
2. Pon al archivo nuevo el nombre que indica el .cue incluido (o edita la primera línea FILE del .cue).
3. Deja las demás pistas como están, en la misma carpeta.

El archivo `LEEME.txt` del .zip tiene las instrucciones completas y las sumas de control.

## Notas de traducción

- **Las escenas de radio:** Lily de Berlín es la locutora de una emisora enemiga. Los soldados de la unidad la oyen y
  comentan las noticias entre ellos durante las pantallas de briefing. Estas escenas no tienen guion en el disco: los subtítulos
  se han sacado del audio, con efectos de radio y explosiones encima. Algunas frases no se entienden, y en esos casos el
  subtítulo lleva «…» o la lectura más probable.
- **Estilo militar:** el texto mantiene el estilo de una orden y usa los términos actuales de las Fuerzas Armadas de
  España, como «carro de combate», «contracarro» y «alférez», con «punto» y «guía» para los dos vehículos de una
  pareja. Un subordinado se dirige a un superior con «mi» y el empleo («mi capitán»).
- **Escenarios y operaciones:** los nombres se traducen, por ejemplo PREEMPTIVE ATTACK = ATAQUE PREVENTIVO. La última misión
  se llama "BOUNCER" originalmente, pero "PORTERO" quedaba un poco flojo, así que se ha traducido por "ASALTO FINAL".
- **Lo que queda sin traducir:** las voces, en japonés y en inglés; los comentarios hablados del resultado tienen su texto
  en pantalla. Como en el original japonés, siguen en inglés la secuencia de arranque del ordenador y los instrumentos de
  la cabina.
- **Repeticiones:** necesitan un cartucho de RAM.

## Créditos

Traducción, programación y gráficos: Vorvek.Loc Traducciones.
