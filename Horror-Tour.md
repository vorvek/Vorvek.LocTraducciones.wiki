# Horror Tour (Sega Saturn) y Zeddas: Servant of Sheol (PC)

*Horror Tour* (ホラー・ツアー, Caravan Interactive, 1995) es una aventura en primera persona por el castillo de Rodvidel, que
solo salió en Japón para Sega Saturn. La versión para PC con Windows 3.1 se llama *Zeddas: Servant of Sheol* y tiene el
mismo contenido, con voces en inglés. El juego se cuenta casi todo con voces y vídeo, sin texto en pantalla: esta
traducción pone subtítulos en español a todas las voces, en las dos versiones, con un mismo guion.

- **Título en español:** *Horror Tour*
- **Versión:** 1.0
- **Estado:** traducción completa
- **Descarga (Sega Saturn, versión 1.004):** [Horror-Tour-Saturn-T-Es-v1.0.zip](https://github.com/vorvek/Vorvek.LocTraducciones/releases/download/horror-tour-saturn-pc-v1.0/Horror-Tour-Saturn-T-Es-v1.0.zip)
- **Descarga (Sega Saturn, versión 2.002):** [Horror-Tour-Saturn-RevB-T-Es-v1.0.zip](https://github.com/vorvek/Vorvek.LocTraducciones/releases/download/horror-tour-saturn-pc-v1.0/Horror-Tour-Saturn-RevB-T-Es-v1.0.zip)
- **Descarga (PC):** [Zeddas-PC-T-Es-v1.0.zip](https://github.com/vorvek/Vorvek.LocTraducciones/releases/download/horror-tour-saturn-pc-v1.0/Zeddas-PC-T-Es-v1.0.zip)

![Pantalla de título](images/horrortour-titulo.png)
![Menú principal](images/horrortour-menu.png)

## Qué incluye

### Sega Saturn
- **Subtítulos en español para todas las voces:** las 152 escenas de vídeo, con la introducción y el final.
- **Fuente nueva de ancho variable** para los subtítulos, con acentos, ñ, ¿ y ¡.
- **Menús y pantallas:** título, nueva partida y cargar partida, la tabla para escribir el nombre, las opciones, guardar
  y cargar, y los avisos de la memoria.
- **Gráficos con texto:** texturas recreadas con el texto traducido.

### PC (Windows 3.1)
- **Subtítulos en español para todas las voces** de los personajes, en la parte inferior de la vista.
- **La introducción, el panel de control** (Guardar, Cargar, Salir), los cuadros para cargar y salir, y la pantalla de
  fin de partida.
- **Gráficos con texto:** nueva partida y cargar partida, la tabla para escribir el nombre, el libro de la biblioteca, la
  nota de la cocina y los textos de los finales.

![Introducción (Sega Saturn)](images/horrortour-prologo.png)
![La bruja de la capilla (PC)](images/zeddas-bruja.png)

## Cómo aplicar el parche

### Sega Saturn
Hay dos ediciones del disco, y cada una tiene su propio .zip. Cada .zip tiene un parche para la pista 1 (la pista de
datos) de un volcado con pistas separadas, como los de Redump. La pista de audio no cambia. Necesitas una copia que
coincida con Redump:

| Disco | Redump | Archivo de origen | CRC32 | SHA-1 |
|---|---|---|---|---|
| *Horror Tour* (Sega Saturn), T-24301G, versión 1.004 | [disco 19673](http://redump.org/disc/19673/) | `Horror Tour (Japan) (Track 1).bin` | `661ef4d1` | `5a1eb9923eed8de7cfde709f109107e3df5fc674` |
| *Horror Tour* (Sega Saturn), T-24301G, versión 2.002 | [disco 83939](http://redump.org/disc/83939/) | `Horror Tour (Japan) (Rev B) (12M) (Track 1).bin` | `15aae833` | `45ad6c0bdf79f0b6139372b41383f6866885c39a` |

1. Aplica el parche de tu versión a la pista 1 con xdelta UI, Delta Patcher, [Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/)
   o `xdelta3 -d -s original.bin parche.xdelta nuevo.bin`.
2. Pon al archivo nuevo el nombre que indica el .cue incluido (o edita la primera línea FILE del .cue).
3. Deja la pista de audio como está, en la misma carpeta.
4. El juego necesita un cartucho de RAM de 1 MB.

### PC
El parche se aplica a la imagen del CD de la colección eXoWin3x, `eXo\eXoWin3x\Zeddas-S\cd\Zeddas.img`
(CRC32 `7f6ebd56`, SHA-1 `d04972e0d9611a5f365a511d0f0ad4bbbcf15c79`). Guarda una copia del original y pon al archivo
nuevo el nombre `Zeddas.img`.

Los archivos `LEEME.txt` de los .zip tienen las instrucciones completas y las sumas de control.

## Notas de traducción

- **Los subtítulos se han sacado del audio.** En Sega Saturn las voces son japonesas, y el texto se ha revisado con las voces
  inglesas de la versión para PC cuando el significado de una frase podía tener una traducción ambigua.

## Créditos

Traducción, programación y gráficos: Vorvek.Loc Traducciones.
