# Jaseiken Necromancer (PC Engine HuCard)

*Jaseiken Necromancer* (邪聖剣ネクロマンサー, Hudson Soft, 1988) es el primer juego de rol de PC Engine.
Un héroe y sus compañeros buscan la espada Nigromante para enfrentarse al rey demonio, en un mundo lleno de
criaturas de los mitos de Cthulhu.

- **Título en español:** *Nigromante: La Espada Maldita*
- **Versión:** 1.0
- **Estado:** traducción completa
- **Descarga:** [Jaseiken-Necromancer-PCE-T-Es-v1.0.zip](https://github.com/vorvek/Vorvek.LocTraducciones/raw/main/jaseiken-necromancer-pce/Jaseiken-Necromancer-PCE-T-Es-v1.0.zip)

![Crédito de la traducción antes de la introducción](images/necromancer-credito.png)

## Qué se hizo

- **Todo el texto traducido:** unos 1.250 mensajes de diálogo comprimidos, la introducción del título, los
  mensajes de sistema y de combate, objetos, armas, monstruos, hechizos y compañeros.
- **HuCard ampliada a 4 Mbit:** el texto en español ocupa más que el japonés; el diálogo y los mensajes de
  sistema van en bancos nuevos y se vuelven a comprimir con el mismo método Huffman del original.
- **Fuente nueva:** minúsculas, acentos, ñ, ¿, ¡, « » y puntos suspensivos en la fuente de 8x8; letras dobles
  (dos letras estrechas en una casilla) para que más palabras completas quepan en sus campos originales.
- **Ventanas de texto:** los mensajes largos continúan en la línea siguiente y la ventana hace una pausa con
  el indicador ▼ cuando se llena.
- **Menús rediseñados:** ventanas más anchas con palabras completas, y un cursor que cubre la palabra entera.
  El menú de combate usa fuentes estrechas.
- **Mensajes de combate** reordenados para que suenen algo más naturales en español ("Rime: Mion lanzado.").
- **Tratamiento:** los humanos hablan de vos (vuestro, os), para mantener el tono de la versión original.
- **Pantallas de nombre y de contraseña** con letras latinas.

![Pantalla de título](images/necromancer-titulo.png)
![Pantalla de nombre](images/necromancer-nombre.png)
![Menú de órdenes](images/necromancer-menu.png)
![Combate](images/necromancer-combate.png)
![Mensaje de sistema](images/necromancer-mensaje.png)
![Estado](images/necromancer-estado.png)

## Cómo aplicar el parche

Necesitas una copia que coincida con No-Intro: *Jaseiken Necromancer (Japan)*, sin cabecera (262.144 bytes).

| Archivo de origen | CRC32 | SHA-1 |
|---|---|---|
| `Jaseiken Necromancer (Japan).pce` | `53109ae6` | `49b4122ea576a7c1c8d1ae2c5bf627e550367246` |

Si tu archivo mide 262.656 bytes, tiene una cabecera de copiadora de 512 bytes: quítala antes de parchear.

1. Aplica el parche con xdelta UI, Delta Patcher, [Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/) o
   `xdelta3 -d -s original.pce parche.xdelta nuevo.pce`.
2. El resultado mide 524.288 bytes (CRC32 `12441d49`).

El archivo `LEEME.txt` del .zip tiene las instrucciones completas.

## Notas

- El nombre del protagonista ocupa cuatro casillas como máximo, igual que en el original. Es un límite del
  sistema de contraseñas: la "palabra de despertar" guarda el nombre, y con una quinta casilla la contraseña más
  larga ya no cabría en las 64 casillas de la pantalla. Para compensarlo, la pantalla de nombre ofrece letras
  dobles (dos letras estrechas en una casilla), así que el nombre puede tener hasta ocho letras: «Arturo» cabe
  como Ar-t-u-ro. En la pantalla de contraseña, la mitad derecha va en verde para que las letras dobles no se
  confundan con las normales.
- En la tabla de personajes del grupo la entrada 0 es クトゥル (Cthulhu). No hay ningún personaje llamado así en 
  el juego, así que probablemente haga referencia al personaje protagonista.
