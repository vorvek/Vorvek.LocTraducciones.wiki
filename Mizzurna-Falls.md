# Mizzurna Falls (PlayStation)

*Mizzurna Falls* (ミザーナフォールズ, Human, 1998) es una aventura de investigación en un mundo abierto. Es Navidad en
Mizzurna Falls, un pequeño pueblo de las Montañas Rocosas, en Colorado. Emma Rowland, compañera de instituto de Matthew
Williams, ha desaparecido, y Matthew empieza a buscarla. El reloj del juego corre en tiempo real: cada persona está en
un sitio a una hora determinada, y las pistas dicen quién, dónde y cuándo.

- **Versión:** 1.0
- **Estado:** traducción completa
- **Descarga:** [Mizzurna Falls (Japan) [T-Es Vorvek.Loc v1.0].zip](https://github.com/vorvek/Vorvek.LocTraducciones/raw/main/mizzurna-falls-ps1/Mizzurna%20Falls%20(Japan)%20%5BT-Es%20Vorvek.Loc%20v1.0%5D.zip)

![Título](images/mizzurna-titulo.png)

## Qué incluye

- **Traducción nueva desde el japonés** de todo el texto: diálogos, escenas, llamadas de teléfono, la radio,
  descripciones de objetos, el cuaderno de Matthew (fichas de los personajes y lista de teléfonos), rótulos del mapa,
  cartas del restaurante y del bar, preguntas, elecciones y mensajes del sistema. La traducción conserva cada pista
  con exactitud: horas, días, lugares, nombres y objetos.
- **Fuente nueva de ancho variable**, dibujada para este juego, en negrita para que se lea bien en un televisor, con
  acentos, ñ, ü, ¿, ¡ y « ». Las líneas de diálogo usan todo el ancho del cuadro de texto.
- **Compresión del texto:** el texto en español ocupa mucho más que el japonés y el juego carga cada zona entera en
  memoria, así que el texto va comprimido y el juego lo descomprime al mostrarlo.
- **Texto más rápido:** el texto aparece con el doble de letras a la vez, porque el español es bastante más largo.
- **Gráficos redibujados en español:** menú principal, pantallas de la tarjeta de memoria, pausa, OBJETO y EQUIPO,
  fecha y días de la semana del reloj, fin del juego y los rótulos con los nombres de los retratos.
- **Vídeos:** los textos japoneses del vídeo del prólogo y del vídeo de demostración de la pantalla de título ahora
  están en español.
- **Subtítulos de la canción:** la canción «Eternal» lleva subtítulos en español cuando suena dentro del juego (la
  radio, el Bar Wolves y otras escenas).

![Diálogo](images/mizzurna-dialogo.png)
![Cuaderno de Matthew](images/mizzurna-cuaderno.png)
![Carta del restaurante](images/mizzurna-carta.png)
![Subtítulos de la canción](images/mizzurna-cancion.png)
![Vídeo del prólogo](images/mizzurna-video.png)

## Cómo aplicar el parche

Necesitas una copia que coincida con Redump: *Mizzurna Falls (Japan)*, SLPS-01783,
[disco 23588](http://redump.org/disc/23588/). El disco tiene una sola pista de datos.

| Archivo | CRC32 | SHA-1 | Tamaño |
|---|---|---|---|
| Original: `Mizzurna Falls (Japan).bin` | `a87f3497` | `c49b2a1203831165e63e1129cfe413d4d23d7656` | 399.701.232 bytes |
| Resultado: `Mizzurna Falls (Japan) [T-Es].bin` | `5aea3f17` | `b2870a7416efadc6ff20a1114135e4a694d2c8ce` | 422.287.488 bytes |

1. Aplica el parche `Mizzurna Falls (Japan) [T-Es Vorvek.Loc v1.0].xdelta` con xdelta UI, Delta Patcher,
   [Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/) o `xdelta3 -d -s original.bin parche.xdelta nuevo.bin`.
2. Pon al archivo nuevo el nombre que indica el .cue (o edita la línea FILE del .cue). Si no tienes .cue, el
   `LEEME.txt` del .zip explica cómo crearlo (tres líneas).

El archivo nuevo es más grande que el original, porque el programa y el archivo de datos del juego crecen con el texto,
la fuente y los gráficos en español. La imagen cabe en un CD-R de 74 minutos. El archivo `LEEME.txt` del .zip tiene
las instrucciones completas y las sumas de control.

## Notas de traducción

- **Un error del original, corregido:** cuando Matthew le enseña a Steve Rowland el sobre de Cohen, el japonés dice
  que el sobre es de Hudson (ハドソン); todas las demás líneas y el propio objeto dicen Cohen. En español dice Cohen.
  Las dos traducciones al inglés también lo corrigen, sin avisar.
- **Nombres:** siguen su forma inglesa habitual cuando la grafía latina del propio juego es rara (Lorraine, Samuel,
  Liz, Hudson Lang, Morgan Stein). Un nombre que aparece en un cartel del pueblo conserva la grafía del cartel
  (Hospital Grouver; Lorraine Heinds). Los rótulos de los retratos se han redibujado con esos nombres.
- **Inglés del pueblo:** el juego transcurre en un pueblo de montaña de Estados Unidos. Los carteles, documentos y
  demás textos en inglés que forman parte del pueblo se mantienen en inglés, como en el original. La hora sigue en
  formato AM/PM.
- **Registro:** español de España, sin tratamientos japoneses, con el registro de cada personaje.
- **La canción:** «Eternal» se canta en inglés y se mantiene así; los subtítulos traducen la letra inglesa. Algunos
  vídeos citan versos de la canción en japonés, y esas citas traducen el texto japonés, así que pueden variar un poco
  respecto a los subtítulos.
- **Créditos finales:** el vídeo de los créditos finales se deja como está, sin subtítulos.

## Créditos

Traducción, programación y gráficos: Vorvek.Loc Traducciones.
