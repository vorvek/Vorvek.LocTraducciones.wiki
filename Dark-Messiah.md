# Dark Messiah (PlayStation)

*Dark Messiah* (ダークメサイア, Atlus, 1998) es una aventura de terror en primera persona, publicada en Europa con
el título *Hellnight*. Tokio, fin del milenio. Una criatura ataca un vagón de metro, y el protagonista huye por los
túneles con Naomi, una estudiante que también ha sobrevivido. Bajo la ciudad está la Malla de Tokio, una ciudad
subterránea de varios niveles. La criatura los persigue, y el protagonista no puede luchar: solo puede correr. Lo
acompaña una sola persona cada vez, y si la criatura los alcanza, esa persona muere.

- **Título en español:** *HELLNIGHT - Mesías Oscuro*
- **Versión:** 1.0
- **Estado:** traducción completa
- **Descarga (hacen falta los dos archivos):** [Dark-Messiah-PS1-T-Es-v1.0-1de2.zip](https://github.com/vorvek/Vorvek.LocTraducciones/raw/main/dark-messiah-ps1/Dark-Messiah-PS1-T-Es-v1.0-1de2.zip) y
  [Dark-Messiah-PS1-T-Es-v1.0-2de2.zip](https://github.com/vorvek/Vorvek.LocTraducciones/raw/main/dark-messiah-ps1/Dark-Messiah-PS1-T-Es-v1.0-2de2.zip)

![Título](images/hellnight-titulo.png)

## Qué incluye

- **Traducción nueva desde el japonés** de todo el texto: diálogos, pensamientos del protagonista, descripciones,
  elecciones, terminales de información, nombres de objetos y de zonas, pantallas de la tarjeta de memoria y opciones.
- **Fuente nueva de ancho variable**, dibujada para este juego, en seminegrita para que se lea bien en un televisor,
  con acentos, ñ, ü, ¿, ¡ y « ». Las líneas de diálogo usan todo el ancho del cuadro de texto.
- **Gráficos redibujados en español:** los 18 rótulos con el nombre de cada zona.
- **Logotipo:** la pantalla de título y la pantalla de guardado llevan el logotipo HELLNIGHT del lanzamiento europeo,
  con el subtítulo «Mesías Oscuro».
- **Vídeos:** 14 vídeos tienen subtítulos en español para las voces y rótulos en español en el lugar de los rótulos
  japoneses: la introducción, las escenas de la historia, los finales y el vídeo de demostración de la pantalla de
  título.
- **60 Hz:** la base es el disco japonés, así que el juego funciona a 60 Hz (el lanzamiento europeo funciona a 50 Hz).

![Diálogo](images/hellnight-dialogo.png)
![Rótulo de zona](images/hellnight-rotulo.png)
![Pantalla de guardado](images/hellnight-guardar.png)
![Vídeo de demostración](images/hellnight-video.png)

## Cómo aplicar el parche

Necesitas una copia que coincida con Redump: *Dark Messiah (Japan)*, SLPS-01422,
[disco 5744](http://redump.org/disc/5744/). El disco tiene una sola pista de datos.

| Archivo | CRC32 | SHA-1 | Tamaño |
|---|---|---|---|
| Original: `Dark Messiah (Japan).bin` | `89e29855` | `d8d91f75bee8d8778e76523dd2cf9012f3f5322f` | 725.354.448 bytes |
| Intermedio (después del archivo 1de2) | `ef3e72d0` | `d819acbcaa9e5822311470c63a7f2984feb0d49c` | 725.354.448 bytes |
| Resultado: `Dark Messiah (Japan) [T-Es].bin` | `ef5dcfd4` | `1e5d22b793936a3a5100117458024a5c1801c512` | 725.354.448 bytes |

El parche está dividido en dos archivos, **1de2** y **2de2**, que van en dos .zip distintos. Los dos son partes del
mismo parche y **hacen falta los dos**. El archivo 1de2 lleva todo el texto, los gráficos y los ocho primeros vídeos;
el archivo 2de2 lleva los otros seis vídeos (las escenas finales de la historia y los finales).

1. Aplica `Dark Messiah (Japan) [T-Es Vorvek.Loc v1.0] (1de2).xdelta` al archivo original, con xdelta UI, Delta Patcher,
   [Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/) o `xdelta3 -d -s original.bin parche.xdelta nuevo.bin`.
2. Aplica `Dark Messiah (Japan) [T-Es Vorvek.Loc v1.0] (2de2).xdelta` al resultado del paso 1. Después puedes borrar el archivo
   intermedio.
3. Pon al archivo nuevo el nombre que indica el .cue (o edita la línea FILE del .cue). Si no tienes .cue, el
   `LEEME.txt` del .zip explica cómo crearlo (tres líneas).

El archivo nuevo tiene el mismo tamaño que el original. El archivo `LEEME.txt`, que va en los dos .zip, tiene las
instrucciones completas y las sumas de control.

## Notas de traducción

- **Título:** el juego japonés se llama *Dark Messiah* y el lanzamiento europeo, *Hellnight*. Para la traducción se
  decidió combinar ambos en «HELLNIGHT - Mesías Oscuro».
- La traducción PAL usó "The Hive" (La Columena) para lo que en el juego se conoce como「都市」(Toshi). En esta traducción 
  se ha usado el significado literal, «la Ciudad»; es como los Antiguos se refieren al lugar en la versión japonesa y aunque visualmente
  esté inspirado por nidos de insectos, es extraño cuando por lo general son sus habitantes los que usan el término. 
- Igualmente, en la versión PAL tradujeron a 融合体 (Yūgō-tai) como "el híbrido". En esta traducción se ha utilizado «el Fusionado»,
  más cercano al significado original. Un ser "híbrido" nace híbrido. En el juego hay constantes menciones a realizar algo más similar a
  una "integración" entre dos organismos. O lo que es lo mismo... una *fusión*. Así se referían a ello en japonés, y así se ha traducido
  aquí.

## Créditos

- Traducción, programación y gráficos: Vorvek.Loc Traducciones.
