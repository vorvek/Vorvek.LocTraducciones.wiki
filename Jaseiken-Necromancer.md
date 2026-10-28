# Jaseiken Necromancer (PC Engine HuCard)

*Jaseiken Necromancer* (邪聖剣ネクロマンサー, Hudson Soft, 1988) es el primer juego de rol de PC Engine.
Un héroe y sus compañeros buscan la espada Nigromante para enfrentarse al rey demonio, en un mundo lleno de
criaturas de los mitos de Cthulhu.

- **Versión:** 1.0
- **Estado:** traducción completa (pendiente de una partida completa de prueba)
- **Descarga:** [Jaseiken-Necromancer-PCE-T-Es-v1.0.zip](https://github.com/vorvek/VorvelocTraducciones/raw/main/jaseiken-necromancer-pce/Jaseiken-Necromancer-PCE-T-Es-v1.0.zip)

![Pantalla de título con el crédito de la traducción](images/necromancer-titulo.png)

## Qué se hizo

- **Todo el texto traducido:** unos 1.250 mensajes de diálogo comprimidos, la introducción del título, los
  mensajes de sistema y de combate, objetos, armas, monstruos, hechizos y compañeros.
- **HuCard ampliada a 4 Mbit:** el texto en español ocupa más que el japonés; el diálogo y los mensajes de
  sistema van en bancos nuevos y se vuelven a comprimir con el mismo método Huffman del original.
- **Fuente nueva:** minúsculas, acentos, ñ, ¿, ¡ y « » en la fuente de 8x8; letras dobles (dos letras estrechas
  en una casilla) para que los nombres completos quepan en sus campos.
- **Ventanas de texto:** los mensajes largos continúan en la línea siguiente y la ventana hace una pausa con
  el indicador ▼ cuando se llena.
- **Menús rediseñados:** ventanas más anchas con palabras completas, y un cursor que cubre la palabra entera.
- **Pantalla de nombre** con letras latinas.
- El logotipo del título se mantiene como en el original. En el juego, la espada se llama Nigromante.

![Pantalla de nombre](images/necromancer-nombre.png)
![Menú de órdenes](images/necromancer-menu.png)
![Mensaje de sistema](images/necromancer-mensaje.png)
![Estado](images/necromancer-estado.png)

## Cómo aplicar el parche

Necesitas la HuCard *Jaseiken Necromancer (Japan)* sin cabecera (262.144 bytes):

| Archivo de origen | CRC32 | SHA-1 |
|---|---|---|
| `Jaseiken Necromancer (Japan).pce` | `53109ae6` | `49b4122ea576a7c1c8d1ae2c5bf627e550367246` |

Si tu archivo mide 262.656 bytes, tiene una cabecera de copiadora de 512 bytes: quítala antes de parchear.

1. Aplica el parche con xdelta UI, Delta Patcher, [Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/) o
   `xdelta3 -d -s original.pce parche.xdelta nuevo.pce`.
2. El resultado mide 524.288 bytes (CRC32 `44e351f6`).

El archivo `LEEME.txt` del .zip tiene las instrucciones completas.

## Problemas conocidos

- No se ha probado una partida completa de principio a fin.
- Los mensajes de combate no se han visto todavía en un combate real.
- Las palabras de despertar (contraseñas) no se han probado con la nueva pantalla de letras latinas.
