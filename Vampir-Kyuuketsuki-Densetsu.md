# Vampir: Kyuuketsuki Densetsu (PlayStation)

*Vampir: Kyuuketsuki Densetsu* (ヴァンピール 吸血鬼伝説, Artdink, 1999) es un juego de estrategia y aventura en el que
eres un vampiro. De día te haces pasar por humano y averiguas lo que pasa en la ciudad; de noche bebes la sangre de
los habitantes, los conviertes en tus siervos y te enfrentas a otro vampiro que quiere dominar la misma ciudad. La
historia recorre tres etapas: Medvekia, Calstatt y Londres.

- **Versión:** 1.0
- **Estado:** traducción completa
- **Descarga:** [Vampir-Kyuuketsuki-Densetsu-PS1-T-Es-v1.0.zip](https://github.com/vorvek/VorvelocTraducciones/raw/main/vampir-kyuuketsuki-densetsu-ps1/Vampir-Kyuuketsuki-Densetsu-PS1-T-Es-v1.0.zip)

![Pantalla de título](images/vampir-titulo.png)

## Qué se hizo

- **Traducción de todo el texto:** diálogos de las tres etapas, elecciones, prólogos, introducción, final, avisos,
  mensajes del sistema y menús.
- **Fuente nueva de ancho variable:** el juego original escribe cada carácter en una casilla fija y no tiene acentos.
  La traducción usa una fuente dibujada a mano con acentos, ñ, ¿, ¡ y « ». El motor de texto se ha modificado para
  que cada línea use todo el ancho del cuadro de diálogo y para que la paginación no corte las frases.
- **Nombres latinos:** los rótulos de los retratos, las fichas, las listas y el registro de combate muestran los
  nombres en letras latinas. La pantalla de nombre tiene letras latinas, acentos y ñ.
- **Fichas de los habitantes:** las ocupaciones de los 208 habitantes están en español, en masculino o femenino.
- **Gráficos redibujados:** anillos de órdenes (con una placa del tamaño de cada palabra), botones de estadísticas y
  de opciones, carteles de destino, rótulos de los habitantes, carteles de tiendas, títulos de los menús y el
  subtítulo «La leyenda del vampiro».
- **Tarjeta de memoria:** pantallas de guardar y cargar, y título de la partida guardada en español.
- **Un defecto menos:** corrige una línea que parpadea en los retratos de la izquierda con algunos emuladores. El
  defecto está en el juego original.

![Introducción](images/vampir-intro.png)
![Diálogo](images/vampir-dialogo.png)
![Prólogo](images/vampir-prologo.png)
![Pantalla de nombre](images/vampir-nombre.png)
![Transformación](images/vampir-transformacion.png)
![Abandonar partida](images/vampir-salir.png)

## Cómo aplicar el parche

Necesitas una copia que coincida con Redump: *Vampir: Kyuuketsuki Densetsu*, SLPS-01932,
[disco 35391](http://redump.org/disc/35391/). El disco tiene dos pistas; el parche solo cambia la pista 1.

| Archivo de origen | CRC32 | SHA-1 |
|---|---|---|
| `Vampir - Kyuuketsuki Densetsu (Japan) (Track 1).bin` | `0f83abe2` | `b0075bf44e8cd11b9949bc9d81d0f92ee780873b` |

1. Aplica el parche a la pista 1 con xdelta UI, Delta Patcher, [Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/)
   o `xdelta3 -d -s original.bin parche.xdelta nuevo.bin`.
2. Pon al archivo nuevo el nombre que espera el .cue. La pista 2 y el .cue no cambian.

El archivo `LEEME.txt` del .zip tiene las instrucciones completas y las sumas de control.

## Notas de traducción

- **Christof:** la pantalla de nombre admite 8 letras y «Christopher» tiene 11. El nombre por defecto es Christof, la
  forma alemana del nombre, que encaja con la Europa central del juego. El otro protagonista se llama Duran.
- **Tratamientos:** el japonés del juego marca mucho el registro de cada personaje. En español, los nobles y el trato
  a la antigua usan *vos* y *vosotros*; el resto de personajes usa *usted* o *tú*, según la cortesía del original. Los
  siervos se dirigen a su señor de *vos*.
- **Dhampiro y nosferatu:** ダンピール se traduce como «dhampiro» (dhampira, dhampiros). ノスフェラトゥ se queda
  como «nosferatu».
- **Lugares:** los nombres siguen la grafía del propio juego: Medvekia y Calstatt. En el texto, London es Londres.
- **Mapa:** el mapa de Europa del viaje se mantiene en inglés, como el mapa que llevaría el personaje.
- **«Buen día»:** se mantiene a propósito como saludo de época.
- **Lo que se conserva del original:** los créditos en inglés de la película de introducción y el logotipo del título.
- **Carteles:** dos carteles de tiendas se mantienen en su idioma original (uno en alemán en Calstatt y uno en inglés
  en Londres), porque su dibujo continúa en otra textura que no se ha podido emparejar.
- **Tarjeta de memoria:** el título de la partida usa mayúsculas sin acentos, porque la fuente de la consola no tiene
  letras acentuadas. La lista de partidas del juego también las muestra así; dentro del juego el nombre se ve tal
  como lo escribiste.

## Créditos

Traducción y programación: Vorveloc Traducciones.
