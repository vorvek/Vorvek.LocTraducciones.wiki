# Mansion of Hidden Souls / Yumemi Yakata no Monogatari (Mega-CD)

*Yumemi Yakata no Monogatari* (夢見館の物語, «La historia de la mansión de los sueños», System Sacom, Sega, 1993) es una
aventura en primera persona para Mega-CD. Un niño sigue a su hermana hasta una mansión donde los habitantes se han
convertido en mariposas, y tiene que sacarla de allí antes de que ella también cambie para siempre. En 1994 salió en
Estados Unidos con voces en inglés como *Mansion of Hidden Souls*. El juego no tiene texto en pantalla: todo se cuenta
con voces. Esta traducción pone subtítulos en español a todas las voces, con un parche para cada versión: el de la
versión estadounidense sigue el doblaje inglés y el de la versión japonesa sigue las voces japonesas.

- **Título en español:** *Mansión de las Almas Ocultas*
- **Versión:** 1.0
- **Estado:** traducción completa
- **Descarga (versión estadounidense):** [Mansion-of-Hidden-Souls-MegaCD-T-Es-v1.0.zip](https://github.com/vorvek/Vorvek.LocTraducciones/releases/download/mansion-of-hidden-souls-mega-cd-v1.0/Mansion-of-Hidden-Souls-MegaCD-T-Es-v1.0.zip)
- **Descarga (versión japonesa):** [Yumemi-Yakata-no-Monogatari-MegaCD-T-Es-v1.0.zip](https://github.com/vorvek/Vorvek.LocTraducciones/releases/download/mansion-of-hidden-souls-mega-cd-v1.0/Yumemi-Yakata-no-Monogatari-MegaCD-T-Es-v1.0.zip)

![Introducción (versión estadounidense)](images/mansion-usa-intro.png)
![Introducción (versión japonesa)](images/mansion-ja-intro.png)

## Qué incluye

- **Subtítulos en español para todas las voces:** la introducción, los habitantes de la mansión, la hermana, el Cazador,
  los mensajes de los objetos y el final.
- **Fuente nueva de ancho variable** para los subtítulos, con acentos, ñ, ¿ y ¡.
- **Pantallas con texto:** el menú del título (NUEVA PARTIDA / CONTINUAR), PULSA START y FIN, en el estilo de las letras
  originales.
- **Memoria de partidas:** el menú y los mensajes de la memoria interna y del cartucho de memoria.

![PULSA START](images/mansion-usa-pulsastart.png)
![Menú del título (versión japonesa)](images/mansion-ja-menu.png)
![Memoria de partidas](images/mansion-memoria.png)
![Introducción (versión japonesa)](images/mansion-ja-pero.png)

## Cómo aplicar el parche

Cada versión tiene su propio .zip. Cada .zip tiene un parche para la pista 1 (la pista de datos) de un volcado con
pistas separadas, como los de Redump. La pista de audio no cambia. Necesitas una copia que coincida con Redump:

| Disco | Redump | Archivo de origen | CRC32 | SHA-1 |
|---|---|---|---|---|
| *Mansion of Hidden Souls* (Sega CD), T-23015 | [disco 17254](http://redump.org/disc/17254/) | `Mansion of Hidden Souls (USA) (Track 1).bin` | `6576ae2c` | `746769901e168e4df2ac1e90e43cd4566b601f74` |
| *Yumemi Yakata no Monogatari* (Mega-CD), G-6027 | [disco 1838](http://redump.org/disc/1838/) | `Yumemi Yakata no Monogatari (Japan) (Track 1).bin` | `e491e189` | `483aa4469a9e579ed99803c5eb9cf70d1f15f836` |

1. Aplica el parche de tu versión a la pista 1 con xdelta UI, Delta Patcher, [Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/)
   o `xdelta3 -d -s original.bin parche.xdelta nuevo.bin`.
2. Pon al archivo nuevo el nombre que indica el .cue incluido (o edita la primera línea FILE del .cue).
3. Deja la pista de audio como está, en la misma carpeta.

Los archivos `LEEME.txt` de los .zip tienen las instrucciones completas y las sumas de control.

## Notas de traducción

- **Dos guiones:** los subtítulos se han sacado del audio de cada versión. El doblaje inglés es más corto y cambia algunas
  frases, así que cada parche tiene su propio texto. Cuando una frase no se entendía bien en una versión, se ha
  comparado con la otra.
- **Nombres:** el parche de la versión estadounidense conserva el nombre del doblaje inglés: el protagonista se llama
  Jonathan. En la versión japonesa nadie dice el nombre del protagonista, y su hermana lo llama «hermano».
- **Tratamiento:** los habitantes de la mansión tratan de «tú» al protagonista, cada uno con su forma de hablar.
- **Dos voces en un subtítulo:** cuando dos personajes hablan en un mismo subtítulo, cada línea empieza con una raya.
- **La pista del acertijo (versión estadounidense):** en inglés, la pista de una puerta habla del número que rima con
  *key* (*three*, tres). La rima no funciona en español, así que el subtítulo habla del número que rima con «revés».
  La solución es el mismo número.

![Menú del título (versión estadounidense)](images/mansion-usa-menu.png)
![Introducción (versión estadounidense)](images/mansion-usa-mariposa.png)

## Créditos

Traducción, programación y gráficos: Vorvek.Loc Traducciones.
