# Germs: Nerawareta Machi (PlayStation)

*Germs: Nerawareta Machi* (GERMS 狙われた街, KAJ, 1999) es una aventura en 3D en la que recorres libremente una ciudad.
Eres reportero de un periódico regional y has vuelto a la «Ciudad» en la que pasaste tu niñez. Una mañana, después de
una noche de trabajo en la oficina, empiezan los incidentes: la gente de la ciudad cambia, y tú tienes que averiguar
por qué.

- **Versión:** 1.0
- **Estado:** traducción completa
- **Descarga:** [Germs-Nerawareta-Machi-PS1-T-Es-v1.0.zip](https://github.com/vorvek/VorvelocTraducciones/raw/main/germs-nerawareta-machi-ps1/Germs-Nerawareta-Machi-PS1-T-Es-v1.0.zip)

![Pantalla de título](images/germs-titulo.png)

## Qué se hizo

- **Traducción nueva desde el guion japonés:** diálogos y menús de las 24 escenas, fichas de los 622 personajes,
  objetos, armas, textos del ordenador, introducción, final y fin de partida.
- **Fuente de ancho variable:** el juego original escribe cada carácter en una casilla fija de 16 píxeles. La
  traducción usa una fuente nueva de ancho variable, con acentos, ñ, ¿ y ¡, en los cuatro sistemas de texto del juego:
  diálogos, menús, fichas de personajes y listas de objetos.
- **Más espacio para el texto:** el archivo de escenas (SCE.S) se reconstruye más grande, para que el texto en español
  quepa sin recortes.
- **Fichas de personajes:** nombre, ocupación, edad, sexo, altura y grupo sanguíneo con un formato nuevo.
- **Correos:** los 32 correos del ordenador son imágenes; están redibujados en español, igual que la lista de correo.
- **Interfaz redibujada:** día y hora, brújula, estado, análisis de ataque, configuración, carga y guardado, fichas de
  la ciudad, mapas, listas de destinos, transporte, teléfono, armas y «Fin del juego».
- **Cartas de los locales:** comida rápida, delicatessen y restaurantes.

![Introducción](images/germs-intro.png)
![La oficina](images/germs-oficina.png)
![El ayudante](images/germs-ayudante.png)
![El ordenador](images/germs-ordenador.png)
![Correo](images/germs-correo.png)

## Cómo aplicar el parche

Necesitas una copia que coincida con Redump: *Germs: Nerawareta Machi*, SLPS-02107, [disco 45725](http://redump.org/disc/45725/).
El disco tiene una sola pista, así que el mismo parche sirve para la copia de Redump y para el .bin que se obtiene de un
.chd con `chdman extractcd`.

| Archivo de origen | CRC32 | SHA-1 |
|---|---|---|
| `Germs - Nerawareta Machi (Japan).bin` | `b32d4a63` | `8ef1ed69c8f532d8e2ee91e1e4650b6a014ac2d4` |

1. Aplica el parche con xdelta UI, Delta Patcher, [Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/) o
   `xdelta3 -d -s original.bin parche.xdelta nuevo.bin`.
2. Pon al archivo nuevo el nombre que espera el .cue.
3. Si juegas en MiSTer o prefieres un .chd: `chdman createcd -i juego.cue -o juego.chd`.

El archivo nuevo es algo más grande que el original. El archivo `LEEME.txt` del .zip tiene las instrucciones completas y
las sumas de control.

## Notas

- Los carteles del mundo del juego que ya estaban en inglés en el original (paradas de autobús, rótulos de edificios)
  se mantienen en inglés.
- El nombre de la partida en el gestor de la tarjeta de memoria de la consola se mantiene en japonés.

## Créditos

Traducción y programación: Vorveloc Traducciones.
