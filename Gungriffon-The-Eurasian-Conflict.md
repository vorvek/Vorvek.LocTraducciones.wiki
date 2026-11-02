# Gungriffon: The Eurasian Conflict (Sega Saturn)

*Gungriffon: The Eurasian Conflict* (ガングリフォン, Game Arts, 1996) es un juego de combate en primera persona a los
mandos de un vehículo andante, el HIGH-MACS. El clima, los alimentos y la energía llevan a la guerra a los grandes
bloques del mundo, y el jugador combate en una compañía móvil contracarro de la Legión Extranjera Japonesa.

- **Título en español:** *Gungriffon - El Conflicto Euroasiático*
- **Versión:** 1.0
- **Estado:** traducción completa
- **Descarga:** [Gungriffon-Eurasian-Conflict-Saturn-T-Es-v1.0.zip](https://github.com/vorvek/Vorvek.LocTraducciones/releases/download/gungriffon-the-eurasian-conflict-saturn-v1.0/Gungriffon-Eurasian-Conflict-Saturn-T-Es-v1.0.zip)

![Pantalla de título](images/gungriffon1-titulo.png)
![Selección de misión](images/gungriffon1-seleccion.png)

## Qué incluye

- **Instrucciones de las misiones:** las órdenes, la historia que avanza sobre el mapa y los paneles de datos de la misión.
- **Mapas de las misiones:** nombres de lugares y de unidades, redibujados con el estilo suave del original.
- **Mensajes de la misión** en la cabina.
- **Menús y pantallas:** título, selección de misión, instrucción, configuración, asignación de botones, clasificación,
  pausa y resultado del combate, con los comentarios del mando.
- **Texto final y créditos.**
- **Vídeo de introducción:** los textos grabados en la imagen se han sustituido.

![Historia sobre el mapa](images/gungriffon1-historia.png)
![Instrucciones de la misión](images/gungriffon1-instrucciones.png)
![Resultado del combate](images/gungriffon1-resultado.png)
![Vídeo de introducción](images/gungriffon1-video.png)
![Configuración](images/gungriffon1-opciones.png)

## Cómo aplicar el parche

El .zip tiene un parche para la pista 1 (la pista de datos) de un volcado con pistas separadas, como los de Redump. Las
demás pistas no cambian. Necesitas una copia que coincida con Redump:

| Disco | Redump | Archivo de origen | CRC32 | SHA-1 |
|---|---|---|---|---|
| *Gungriffon: The Eurasian Conflict* (Sega Saturn), T-4502G, versión 1.01 | [disco 3362](http://redump.org/disc/3362/) | `Gungriffon - The Eurasian Conflict (Japan) (Track 01).bin` | `3821351c` | `e7e9fc5963d5a8f73374b85c849f99941d23942a` |

1. Aplica el parche a la pista 1 con xdelta UI, Delta Patcher, [Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/)
   o `xdelta3 -d -s original.bin parche.xdelta nuevo.bin`.
2. Pon al archivo nuevo el nombre que indica el .cue incluido (o edita la primera línea FILE del .cue).
3. Deja las demás pistas como están, en la misma carpeta.

El archivo `LEEME.txt` del .zip tiene las instrucciones completas y las sumas de control.

## Notas de traducción

- **Disco de origen:** el parche parte del disco japonés porque solo este tiene la narración hablada de la historia y los
  comentarios hablados del mando. El disco de Estados Unidos es otra adaptación, con otros textos y sin esas voces. Las
  voces siguen en japonés, y el texto en pantalla las acompaña.
- **Estilo militar:** el texto mantiene el estilo de una orden y usa los términos actuales de las Fuerzas Armadas de
  España, como «carro de combate», «contracarro» y «alférez», con «punto» y «guía» para los dos vehículos de una
  pareja. Un subordinado se dirige a un superior con «mi» y el empleo («mi capitán»).
- **Escenarios y operaciones:** los nombres se traducen, por ejemplo PREEMPTIVE ATTACK = ATAQUE PREVENTIVO.
- **Lo que queda en inglés:** como en el original japonés, la secuencia de arranque del ordenador (HIGH-MACS COMPUTER
  SYSTEM) y los instrumentos de la cabina (DAMAGE, WEAPON, TIME LIMIT).
- **Tarjeta MPEG:** los vídeos de la pista 2 solo se ven con esta tarjeta, y siguen en japonés.

## Créditos

Traducción, programación y gráficos: Vorvek.Loc Traducciones.
