# Yuuyami Doori Tankentai (PlayStation)

*Yuuyami Doori Tankentai* (夕闇通り探検隊, Spike, 1999) es una aventura sobre leyendas urbanas japonesas. Nao, Sango
y Kurumi, tres alumnos de segundo de secundaria de la ciudad de Hirumi, recorren las calles al atardecer con Melos,
el perro de Nao, y reúnen los rumores que corren por el colegio y por el barrio. Una tarde, en el bosque que hay
detrás del colegio, ven al cuervo de rostro humano: según el rumor, quien lo ve muere antes de cien días.

- **Título en español:** *La patrulla del ocaso*
- **Versión:** 1.0
- **Estado:** traducción completa
- **Descarga:** [Yuuyami-Doori-Tankentai-PS1-T-Es-v1.0.zip](https://github.com/vorvek/Vorvek.LocTraducciones/raw/main/yuuyami-doori-tankentai-ps1/Yuuyami-Doori-Tankentai-PS1-T-Es-v1.0.zip)

![Introducción](images/yuuyami-intro.png)

## Qué incluye

- **Todo el texto del juego:** las escenas del colegio, los paseos por la ciudad, las escenas en casa y de noche, los
  rumores, las elecciones y los mensajes del sistema.
- **Fuente nueva de ancho variable** con acentos, ñ, ¿, ¡ y « ».
- **Subtítulos de la película de introducción:** los dibuja el propio juego encima del vídeo; el vídeo no se ha vuelto
  a codificar.
- **Gráficos redibujados en español:** menús, controles, pantalla de consulta, cuaderno de rumores, tarjetas de cada
  día, fecha (con el día de la semana en una letra: L M X J V S D), pantallas de guardar y cargar, mensajes de la
  tarjeta de memoria y aviso inicial.
- **Mapas de la ciudad:** rótulos de lugares y calles en el mapa general y en todos los niveles de zoom, mapas
  ovalados y nombres de calles de la pantalla de elección de ruta, y el mapa del cartel del inicio del paseo.
- **Tarjeta de memoria:** el título de la partida guardada es «La patrulla del ocaso».

![Título](images/yuuyami-titulo.png)
![Diálogo](images/yuuyami-dialogo.png)
![Elección](images/yuuyami-eleccion.png)
![Cuaderno de rumores](images/yuuyami-cuaderno.png)
![Mapa de la ciudad](images/yuuyami-mapa.png)
![Elección de ruta](images/yuuyami-ruta.png)
![Cartel del paseo](images/yuuyami-cartel.png)

## Cómo aplicar el parche

Necesitas una copia que coincida con Redump: *Yuuyami Doori Tankentai*, SLPS-02274,
[disco 61831](http://redump.org/disc/61831/). El disco tiene una sola pista de datos.

| Archivo de origen | CRC32 | SHA-1 |
|---|---|---|
| `Yuuyami Doori Tankentai (Japan).bin` | `9d2b1afe` | `a6025151bddbf2c48157f0f5b91a27e03301a6f9` |

1. Aplica el parche con xdelta UI, Delta Patcher, [Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/)
   o `xdelta3 -d -s original.bin parche.xdelta nuevo.bin`.
2. Pon al archivo nuevo el nombre que indica el .cue (o edita la línea FILE del .cue).

El archivo nuevo es algo más grande que el original, porque el archivo de datos del juego crece con el texto y los
gráficos en español. La imagen cabe en un CD-R de 74 minutos. El archivo `LEEME.txt` del .zip tiene las instrucciones
completas y las sumas de control.

## Notas de traducción

- **Identidad japonesa:** la traducción es fiel al original. Nombres, lugares, leyendas, comida y vida escolar no se
  adaptan.
- **Tratamientos:** se mantienen -san, -kun, -chan, -senpai y -sensei, y expresiones como «¡Itadakimasu!».
- **Leyendas:** las leyendas urbanas conocidas conservan su nombre japonés (la Kuchisake-onna, Hanako-san). Los
  títulos descriptivos de los rumores se traducen («La maldición del cuervo»).
- **Lugares:** los nombres propios se dejan en japonés (Hirumidai, Sakanoue, Koshu Kaido); la parte descriptiva se
  traduce («Calle de la obra», «Puente Hirumi»). En la pantalla de elección de ruta, algunos nombres de calle se
  abrevian para que quepan en su recuadro.
- **Logotipo:** el logotipo del título se mantiene en japonés, como parte del arte original. El título en español
  aparece en la película de introducción y en la tarjeta de memoria.
- **Voces:** las pocas frases habladas del juego (audio en japonés) no llevan subtítulos.

## Créditos

Traducción y programación: Vorvek.Loc Traducciones.
