# Vampir: Kyuuketsuki Densetsu (PlayStation)

*Vampir: Kyuuketsuki Densetsu* (ヴァンピール 吸血鬼伝説, Artdink, 1999) es un juego de estrategia y aventura en el que
eres un vampiro. De día te haces pasar por humano y averiguas lo que pasa en la ciudad; de noche bebes la sangre de
los habitantes, los conviertes en tus siervos y te enfrentas a otro vampiro que quiere dominar la misma ciudad. La
historia recorre tres etapas: Medvekia, Calstatt y Londres.

- **Título en español:** *Vampir: La Leyenda del Vampiro*
- **Versión:** 1.0
- **Estado:** traducción completa
- **Descarga:** [Vampir-Kyuuketsuki-Densetsu-PS1-T-Es-v1.0.zip](https://github.com/vorvek/Vorvek.LocTraducciones/raw/main/vampir-kyuuketsuki-densetsu-ps1/Vampir-Kyuuketsuki-Densetsu-PS1-T-Es-v1.0.zip)

![Pantalla de título](images/vampir-pantalla-titulo.png)

## Qué incluye

- **Todo el texto del juego:** diálogos de las tres etapas (Medvekia, Calstatt y Londres), elecciones, prólogos,
  introducción, final, avisos, mensajes del sistema y menús.
- **Fuente nueva de ancho variable** con acentos, ñ, ¿, ¡ y « ». Las líneas de diálogo usan todo el ancho del cuadro
  de texto.
- **Nombres de los personajes en grafía latina:** rótulos de los retratos, fichas, listas y registro de combate.
- **Pantalla de nombre** con letras latinas, acentos y ñ (hasta 8 letras).
- **Ocupaciones** de los 208 habitantes en las fichas de estado.
- **Gráficos redibujados en español:** anillos de órdenes, botones de estadísticas y de opciones, carteles de destino
  («Rumbo a Medvekia»…), rótulos de los habitantes, carteles de tiendas, títulos de los menús y el subtítulo
  «La leyenda del vampiro».
- **Tarjeta de memoria:** pantallas de guardar y cargar, y título de la partida guardada.
- **Corrige un defecto del juego original:** una línea que parpadea en los retratos de la izquierda durante las
  conversaciones en algunos emuladores, debido a una diferencia de tamaño entre la textura en el disco y el espacio
  que ocupa.

![Introducción](images/vampir-intro.png)
![Diálogo](images/vampir-dialogo.png)
![Prólogo](images/vampir-prologo.png)
![Pantalla de nombre](images/vampir-nombre.png)
![Transformación](images/vampir-transformacion.png)
![Abandonar partida](images/vampir-salir.png)

## Cómo aplicar el parche

Necesitas una copia que coincida con Redump: *Vampir: Kyuuketsuki Densetsu*, SLPS-01932,
[disco 35391](http://redump.org/disc/35391/). El disco tiene dos pistas. El parche solo cambia la pista 1; la pista 2
se queda como está.

| Archivo de origen | CRC32 | SHA-1 |
|---|---|---|
| `Vampir - Kyuuketsuki Densetsu (Japan) (Track 1).bin` | `0f83abe2` | `b0075bf44e8cd11b9949bc9d81d0f92ee780873b` |

1. Aplica el parche a la pista 1 con xdelta UI, Delta Patcher, [Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/)
   o `xdelta3 -d -s original.bin parche.xdelta nuevo.bin`.
2. Pon al archivo nuevo el nombre que indica el .cue (o edita la primera línea FILE del .cue).
3. Deja la pista 2 y el .cue como están.

El archivo `LEEME.txt` del .zip tiene las instrucciones completas y las sumas de control.

## Notas de traducción

- **Christof:** el personaje se llama originalmente Christopher (クリストファ, Kurisutofa), pero romanizado no cabe en los 8
  caracteres que la entrada de nombre proporciona.
- **Duran:** el otro protagonista se llama デュラン (Dyuran). Se decidió escribirlo sin tilde (españolizado), pero se debe pronunciar «Durán».
- **Tratamientos:** el japonés del juego distingue mucho el registro de cada personaje. En español, los nobles y el
  trato a la antigua usan *vos* y *vosotros*; el resto de personajes usa *usted* o *tú*, según la cortesía del
  original. Los siervos se dirigen a su señor de *vos*.
- **Dhampiro y nosferatu:** ダンピール (danpīru) se traduce como «dhampiro» (dhampira, dhampiros). ノスフェラトゥ
  (nosuferatu) se queda como «nosferatu».
- **Lugares:** los nombres siguen la grafía del propio juego: Medvekia y Calstatt. En el texto, London es Londres.
- **Mapa:** el mapa de Europa del viaje se mantiene en inglés, como en el juego original.
- **Carteles:** dos carteles de tiendas se mantienen en su idioma original (uno en alemán en Calstatt y uno en inglés
  en Londres), porque su dibujo continúa en otra textura que no se ha podido emparejar.
- **Tarjeta de memoria:** el título de la partida usa mayúsculas sin acentos, porque la fuente de la consola no tiene
  letras acentuadas. La lista de partidas del juego también las muestra así; dentro del juego el nombre se ve tal
  como lo escribiste.

## Créditos

Traducción y programación: Vorvek.Loc Traducciones.
