# Sweet Home (NES)

*Sweet Home* (Capcom, 1989) es un juego de terror para Famicom basado en la película del mismo año. Un equipo de
televisión entra en la mansión maldita de los Mamiya para fotografiar los frescos del pintor Ichiro Mamiya, y la
casa no los deja salir. Cada uno de los cinco personajes lleva una herramienta propia, los muertos son
definitivos y el final cambia según cuántos sobreviven. El juego solo salió en Japón; este parche lo traduce al
español desde el japonés.

- **Título en español:** *Sweet Home*
- **Versión:** 1.0
- **Estado:** traducción completa
- **Descarga:** [Sweet-Home-NES-T-Es-v1.0.zip](https://github.com/vorvek/Vorvek.LocTraducciones/raw/main/sweet-home-nes/Sweet-Home-NES-T-Es-v1.0.zip)

![Pantalla de título](images/sweethome-titulo.png)

## Qué se hizo

- **Todo el texto del juego** traducido desde el japonés: diálogos, notas, cartas y diarios, escritos en las
  paredes, combates, objetos, enemigos, el final y los créditos.
- **Fuente nueva de ancho variable** con minúsculas y acentos para los diálogos.
- **Menús** con palabras completas: Cambiar, Objetos, Hablar, Grupo, Examinar, Guardar, Rendirse; en combate,
  Lucha, Reza, Objeto, Huye y Llama.
- **Pantalla de nombres** con letras latinas y nombres predeterminados: Kazuo, Akiko, Taguchi, Asuka y Emi.
- **Ventanas más anchas** donde hacía falta para que quepan las palabras en español.
- **ROM ampliada** de 256 a 512 KB para que quepa el texto en español, con la misma distribución de memoria que
  otros cartuchos MMC1 de 512 KB.

![Pantalla de nombres](images/sweethome-nombres.png)
![Presentación](images/sweethome-presentacion.png)
![Diálogo](images/sweethome-dialogo.png)
![Menús](images/sweethome-menus.png)
![Combate](images/sweethome-combate.png)
![Final](images/sweethome-final.png)

## Cómo aplicar el parche

Necesitas el cartucho japonés que coincida con No-Intro: *Sweet Home (Japan)*. Hay un parche para el archivo con
cabecera y otro para el archivo sin cabecera.

| Archivo de origen | Tamaño | CRC32 | SHA-1 |
|---|---|---|---|
| `Sweet Home (Japan).nes` | 262.160 bytes | `6ab7673a` | `e18bc87875bc94a8dcf05ae0decc565728c78b84` |
| `Sweet Home (Japan).unh` (sin cabecera) | 262.144 bytes | `252ffd12` | `a07bd0fdf7ba3a30fc4e40d50373cb77a9627eee` |

Si tu archivo tiene otra cabecera de 16 bytes, quítala y usa el parche sin cabecera.

1. Aplica el parche que corresponda con xdelta UI, Delta Patcher,
   [Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/) o
   `xdelta3 -d -s original.nes parche.xdelta nuevo.nes`.
2. El resultado mide 524.304 bytes (CRC32 `d434736d`).

El archivo `LEEME.txt` del .zip tiene las instrucciones completas.

## Notas

- Los textos escritos (notas, cartas, papeles en la pared y frases escritas con sangre) van entre comillas. La
  frase que dice el personaje al encontrarlos queda fuera.
- En los primeros planos y en los combates, las ventanas de objetos son estrechas y usan nombres cortos (BOTIQ.,
  TÓNICO...). En los demás menús los nombres salen completos.
- Taguchi usa una combinación de dos letras (HI) en un único espacio para caber en los seis espacios del nombre.
