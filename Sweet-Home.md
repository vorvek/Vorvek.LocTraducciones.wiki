# Sweet Home (NES)

*Sweet Home* (Capcom, 1989) es un juego de terror para Famicom basado en la película del mismo año. Un equipo de
televisión entra en la mansión maldita de los Mamiya para fotografiar los frescos del pintor Ichiro Mamiya, y la
casa no los deja salir. Cada uno de los cinco personajes lleva una herramienta propia, los muertos son
definitivos y el final cambia según cuántos sobreviven. El juego solo salió en Japón; este parche lo traduce al
español desde el japonés.

- **Versión:** 1.1
- **Estado:** traducción completa
- **Descarga:** [Sweet-Home-NES-T-Es-v1.1.zip](https://github.com/vorvek/Vorvek.LocTraducciones/raw/main/sweet-home-nes/Sweet-Home-NES-T-Es-v1.1.zip)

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
![Primer plano](images/sweethome-primer-plano.png)
![Final](images/sweethome-final.png)

## Cambios en la versión 1.1

- **Murciélagos y gusanos en plural:** son muchos, así que se lo merecen. Los fuegos fatuos se quedan en singular.
- **Tres objetos cambian de nombre:**
  - «Esp. Madera» pasa a ser «Porra»: el sprite no es una espada, a pesar de que el juego original lo llama "Bokken"
  (las espadas de madera de Kendo).
  - «Hacha grande» (el objeto, no un arma) pasa a ser «Hacha de leñador» (H.LEÑADOR en los menús): es la que corta
    la leña que cierra el paso en el lago.
  - «Ropa del difunto» pasa a ser «Vestido de Mamiya» (VESTIDO en los menús).
- **Sí / No en los primeros planos:** en las preguntas del ataúd, el agua, la lanza y el cordel de la máquina, las
  respuestas salen en la línea del cursor. Antes salían una línea más arriba.
- **Espacio que faltaba** tras el nombre del personaje en «… sufre parálisis» y en «… recibe N de daño».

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
2. El resultado mide 524.304 bytes (CRC32 `08706fa2`).

El archivo `LEEME.txt` del .zip tiene las instrucciones completas.

## Notas

- En los primeros planos y en los combates, las ventanas de objetos son estrechas y usan nombres cortos (BOTIQ.,
  TÓNICO...). En los demás menús los nombres salen completos.
- Taguchi usa una combinación de dos letras (HI) en un único espacio para caber en los seis espacios del nombre.
