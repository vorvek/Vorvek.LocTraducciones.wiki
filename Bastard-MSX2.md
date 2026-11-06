# Bastard (MSX2)

*[English below.](#english)*

*Bastard* (Xain Soft, 1987) es un juego de rol de acción para MSX2. Un joven sube a la torre de Iriasu,
llena de monstruos, para encontrar la espada Bastard, la que usó el dios del sol para destruir el mal. El
juego salió con un texto en inglés muy deficiente y con varios errores de programación. Este parche reescribe
todo el texto en inglés y restaura el contenido que estaba en el código pero no funcionaba. El juego sigue
en inglés.

- **Versión:** 1.0
- **Estado:** retraducción al inglés y restauración
- **Descarga:** [Bastard-MSX2-v1.0.zip](https://github.com/vorvek/Vorvek.LocTraducciones/raw/main/bastard-msx2/Bastard-MSX2-v1.0.zip)

![Pantalla de título](images/bastard-titulo.png)

## Qué se hizo

- **Texto en inglés nuevo:** menús, tiendas, iglesia, posada, hospital, estado, nombres de objetos y equipo,
  y el final. El inglés original decía cosas como "WELL COME DO YOU STAY IN?" o "AS YOU STRONG GIVE THE
  BIBLE"; ahora se lee "WELCOME, TRAVELER!" y "YOU'VE GROWN STRONG. TAKE THIS BIBLE." Los nombres siguen el
  manual japonés: SALLET, FIRE HELM, SHIELD, ARMOR, CAT'S EYE, SUNSTONE.
- **Fuente:** se mantiene la letra gótica original y se redibujaron las letras que no se leían bien (T, I, H,
  K, A, F y L). Se añadieron el apóstrofo, la coma y el punto, que la fuente no tenía.
- **Jefe restaurado:** el guardián del CAT'S EYE nunca aparecía porque el mapa tenía otra habitación en su
  lugar. Ahora aparece y defiende el objeto: el CAT'S EYE solo aparece cuando se vence al guardián.
- **Efectos de objetos** que describe el manual y que no estaban programados:
  - **HOLY CLOTH** (antes GOD CLOTH): protege de las botellas de veneno que sueltan los enemigos.
  - **BIBLE** (la iglesia la entrega al nivel 5): hace falta para vestir la HOLY CLOTH, para empuñar la espada
    BASTARD y para que aparezca el jefe final.
  - **HOLY WATER** (antes SACRED, se cambia por la SUNSTONE en la iglesia): permite usar SAGA, la magia de
    agua. Con ella, SAGA mata al instante a los enemigos normales (código del juego que nunca se activaba).
  - **FIRE HELM:** protege en las salas de fuego, igual que la FIRE CLOTH.
  - **ZALAME:** cura el veneno. El manual dice que deshace los hechizos del equipo, pero el juego no tiene
    equipo maldito.
- **Errores corregidos:**
  - Comprar el PRIEST BOOK después del nivel 2 daba solo 3 hechizos (para siempre a partir del nivel 5).
    Ahora da los que corresponden al nivel.
  - Tras teletransportarse con GARA o ZENA, el juego no reconocía la habitación de llegada.

![Tienda de armas](images/bastard-tienda.png)
![Iglesia](images/bastard-iglesia.png)
![Guardián del CAT'S EYE](images/bastard-guardian.png)
![Final](images/bastard-final.png)

## Cómo aplicar el parche

El parche se aplica a la imagen de disco que FX volcó del disco original y corrigió (el error que impedía
llegar a la segunda ciudad). Se publicó en su blog:
[Nuevo parcheo: Bastard](https://msxfx.blogspot.com/2019/11/nuevo-parcheo-bastard.html).

| Archivo | Tamaño | CRC32 | MD5 | SHA-1 |
|---|---|---|---|---|
| `XAIN720-FX3.DSK` (original) | 737.280 bytes | `ee63ade2` | `1de75d07ab819e7dba84ca951f7d5ff3` | `a9baee24e8e52cf84f08bda8e25bc452c76aa5fe` |
| Resultado | 737.280 bytes | `b6a44253` | `378cb25b44d9da08e6d32a4675ede889` | `5e30ab57a1deaec29e1d211def6c2056b25060f8` |

1. Aplica `XAIN720-FX3 [Vorvek.Loc v1.0].xdelta` con xdelta UI, Delta Patcher,
   [Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/) o
   `xdelta3 -d -s XAIN720-FX3.DSK "XAIN720-FX3 [Vorvek.Loc v1.0].xdelta" Bastard.dsk`.
2. El juego necesita un MSX2 con unidad de disco y 128 KB de VRAM. La partida se guarda dentro de la imagen
   de disco.

El archivo `LEEME.txt` del .zip tiene las instrucciones completas.

## Notas

- El juego no tiene desgaste de equipo: la tienda de reparaciones no repara nada. Su texto es ahora una broma
  sobre eso.
- El zafiro (SAPPHIRE) del manual son los objetos que dejan los enemigos y parecen monedas de oro en lugar de gemas.
- Las salas oscuras se ven con el CAT'S EYE; el sótano se ilumina con el GLOW MOSS (antes EMIT MOSS).
- La segunda ciudad tiene la única tienda de cascos, escudos y armaduras. Se puede cambiar de menú con izquierda/derecha.
- Volcado y corrección de la segunda ciudad: [FX](https://msxfx.blogspot.com/).

---

## English

*Bastard* (Xain Soft, 1987) is an MSX2 action RPG. A young man climbs the monster-infested Tower of Iriasu to
find the sword Bastard, which the sun god once used to destroy evil. The game shipped with very poor English
text and several programming bugs. This patch rewrites all the English text and restores content that was in
the code but did not work.

- **Version:** 1.0
- **Status:** English retranslation and restoration
- **Download:** [Bastard-MSX2-v1.0.zip](https://github.com/vorvek/Vorvek.LocTraducciones/raw/main/bastard-msx2/Bastard-MSX2-v1.0.zip)

### What was done

- **New English text:** menus, shops, church, inn, hospital, status, item and equipment names, and the ending.
  The original English said things like "WELL COME DO YOU STAY IN?" or "AS YOU STRONG GIVE THE BIBLE"; it now
  reads "WELCOME, TRAVELER!" and "YOU'VE GROWN STRONG. TAKE THIS BIBLE." Names follow the Japanese manual:
  SALLET, FIRE HELM, SHIELD, ARMOR, CAT'S EYE, SUNSTONE.
- **Font:** the original blackletter font stays; the letters that were hard to read were redrawn (T, I, H, K,
  A, F and L). An apostrophe, a comma and a period were added; the font had none.
- **Restored boss:** the guardian of the CAT'S EYE never appeared, because the map had another room in its
  place. It now appears and guards the item: the CAT'S EYE appears only when the guardian is defeated.
- **Item effects** that the manual describes but that were never programmed:
  - **HOLY CLOTH** (was GOD CLOTH): protects against the poison bottles that enemies drop.
  - **BIBLE** (the church gives it at level 5): needed to wear the HOLY CLOTH, to wield the sword BASTARD and
    for the final boss to appear.
  - **HOLY WATER** (was SACRED, traded for the SUNSTONE at the church): lets you use SAGA, the water spell.
    With it, SAGA kills normal enemies at once (game code that was never activated).
  - **FIRE HELM:** protects in fire rooms, like the FIRE CLOTH.
  - **ZALAME:** cures poison. The manual says it lifts spells from equipment, but the game has no cursed
    equipment.
- **Bug fixes:**
  - Buying the PRIEST BOOK after level 2 gave only 3 spells (forever from level 5). It now gives the spells
    for your level.
  - After a GARA or ZENA teleport, the game did not recognize the room you arrived in.

### How to apply the patch

The patch applies to the disk image that FX dumped from the original disk and fixed (the bug that made the
second town unreachable). It was published on his blog:
[Nuevo parcheo: Bastard](https://msxfx.blogspot.com/2019/11/nuevo-parcheo-bastard.html). The checksums are in
the table above.

1. Apply `XAIN720-FX3 [Vorvek.Loc v1.0].xdelta` with xdelta UI, Delta Patcher,
   [Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/) or
   `xdelta3 -d -s XAIN720-FX3.DSK "XAIN720-FX3 [Vorvek.Loc v1.0].xdelta" Bastard.dsk`.
2. The game needs an MSX2 with a disk drive and 128 KB of VRAM. The game saves inside the disk image.

The `LEEME.txt` file in the .zip has full instructions in Spanish and English.

### Notes

- The game has no equipment wear: the repair shop repairs nothing. Its text is now a joke about that.
- The manual's SAPPHIRE is the item that enemies drop and is shaped like a gold coin instead of a gemstone.
- Dark rooms can be seen with the CAT'S EYE; the basement is lit by the GLOW MOSS (was EMIT MOSS).
- The second town has the only shop for helms, shields and armor. You can switch the presented item list with left/right.
- Dump and second-town fix: [FX](https://msxfx.blogspot.com/).
