# Death Bringer (Mega-CD)

*Death Bringer* (デスブリンガー, Telenet Japan, 1992) es un juego de rol en primera persona. Es un port de un clásico
de 1988 para PC-9801 que tuvo un lanzamiento limitado a Japón. El protagonista, un joven aventurero del pueblo de Solon,
se enfrenta a los Caballeros de Diga y al libro sagrado de las tinieblas que da nombre al juego.

- **Título en español:** *Death Bringer - El Caballero de la Oscuridad*
- **Versión:** 1.3
- **Estado:** traducción completa y mejoras
- **Descarga:** [Death-Bringer-MegaCD-T-Es-v1.3.zip](https://github.com/vorvek/Vorvek.LocTraducciones/releases/download/death-bringer-mega-cd-v1.3/Death-Bringer-MegaCD-T-Es-v1.3.zip)

![Introducción](images/deathbringer-mcd-subtitulos.png)
![Pantalla del nombre](images/deathbringer-mcd-nombre.png)

## Qué incluye

- **Traducción de todos los textos:** diálogos, menús, tiendas, objetos, armas, hechizos, enemigos, lugares y mensajes.
- **Fuente nueva de ancho variable**, dibujada a mano, con acentos, ñ, ¿ y ¡.
- **Pantalla del nombre con letras latinas:** mayúsculas, minúsculas, letras con acento, ñ y apóstrofo (el botón B
  cambia de página entre mayúsculas y minúsculas).
- **Subtítulos en español para las escenas habladas:** la introducción, la historia del comienzo, las escenas de fin de
  partida y el final.
- **Créditos del principio y del final** redibujados en español.
- **Pantalla de estado, combates y tiendas** en español, también los rótulos que el original tiene en inglés.

## Mejoras

El port de Mega-CD es bastante mediocre, así que adicionalmente se le ha dado un lavado de cara para hacerlo un poco más agradable de jugar:

- **Exploración más ágil:** el mando se lee en cada fotograma y ya no se pierden pulsaciones cortas; los pasos y giros
  son un 27 % más rápidos, porque la vista 3D solo se redibuja cuando cambia.
- **Combates:** la pantalla de combate aparece antes (unos 0,6 segundos menos de espera).
- **Cargas más rápidas** al cambiar de zona y al empezar las escenas.
- **Un solo fundido al entrar en una zona:** el original hacía aparecer la vista 3D dos veces seguidas.
- **Flechas de movimiento:** las flechas de giro y de avance se quedan en pantalla medio segundo (en el original se
  borraban al momento, ¡pero solo a veces!), debajo de los rótulos de lugar.
- **Diálogos letra a letra:** el texto aparece letra a letra; cualquier botón (A, B, C o Start) muestra la página
  entera. Se han mejorado las rutinas de dibujado de cajas de texto también para que sean algo más fluidas.
- **Hechizos de estado que funcionan:** en el original, Sueño, Petrificar, Atadura, Embrujo, Pánico, Niebla, Luz
  solar, Ocultar, Robar vida, Robar PM y Purifica no hacían nada. Ahora tienen efecto (detalles en la tabla de
  hechizos, más abajo).

![Diálogo](images/deathbringer-mcd-dialogo.png)
![Combate](images/deathbringer-mcd-combate.png)
![Tienda](images/deathbringer-mcd-tienda.png)
![Menú de campamento](images/deathbringer-mcd-campamento.png)
![Créditos](images/deathbringer-mcd-creditos.png)

## Cómo aplicar el parche

El parche se aplica a la pista 01 (la pista de datos) de un volcado con pistas separadas, como los de Redump. Las
pistas de audio (02 a 14) no cambian. Necesitas una copia que coincida con Redump:

| Disco | Redump | Archivo de origen | CRC32 | SHA-1 |
|---|---|---|---|---|
| *Death Bringer* (Mega-CD), T-49034 | [disco 41901](http://redump.org/disc/41901/) | `Death Bringer (Japan) (Track 01).bin` | `ef2969c5` | `11e848751ab37e7819f0a383ac411ccae47a350d` |

1. Aplica el parche a la pista 01 con xdelta UI, Delta Patcher, [Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/)
   o `xdelta3 -d -s original.bin parche.xdelta nuevo.bin`.
2. Pon al archivo nuevo el nombre que indica el .cue incluido (o edita la primera línea FILE del .cue).
3. Deja las pistas de audio como están, en la misma carpeta.

El archivo `LEEME.txt` del .zip tiene las instrucciones completas y las sumas de control.

## Nombres del juego

Cada nombre tiene un espacio fijo en el disco, y algunas listas tienen columnas estrechas. Por eso algunos nombres usan
una forma corta. Estas tablas dan el nombre japonés, lo que significa y el nombre que se ve en cada pantalla.

<details>
<summary>Ver las tablas (contienen spoilers)</summary>

### Hechizos (29)

El juego tiene dos listas de hechizos con nombres propios: la del campamento y las tiendas (con kanji) y la de combate
(con kana). «Clase», «PM» y «Uso» salen de los datos de cada hechizo en el disco: *Libre* = en cualquier momento,
*Pelea* = solo en combate, *Acampa* = solo en el campamento. El efecto sale del código del juego.

En el juego original, los hechizos que ponen un estado a los enemigos (sueño, piedra, encantamiento...) no hacían
nada: el juego guardaba el estado, pero el combate no lo usaba nunca. El parche los hace funcionar, con las reglas
de la versión de X68000 donde es posible: cada enemigo tiene su propia tirada para resistirse, los jefes no se ven
afectados y el estado dura unos turnos (al azar, más el nivel de magia del lanzador).

| Japonés (significado) | Campamento y tiendas | Combate | Clase | PM | Uso | Efecto |
|---|---|---|---|---|---|---|
| 雷撃 («golpe de rayo») | Rayo | Rayo | Aire | 12 | Pelea | Daño. |
| 魔法の矢 («flecha mágica») | D.mágico | D.mágico | Aire | 7 | Pelea | Daño. |
| 静寂 («silencio») | Silencio | Silencio | Aire | 15 | Pelea | No hace nada: en Mega-CD los monstruos no usan magia. |
| 姿を消す («hacer desaparecer») | Ocultar | Ocultar | Aire | 6 | Pelea | El compañero esquiva mejor los ataques (x 1,5). |
| 爆燃 («deflagración») | Fogonazo | Fogonazo | Fuego | 15 | Pelea | Daño. |
| 火球 («bola de fuego») | B. ígnea | B. ígnea | Fuego | 7 | Pelea | Daño. |
| 炎の盾 («escudo de llamas») | Égida | Égida | Fuego | 6 | Pelea | Daño. |
| 太陽の光 («luz del sol») | Luz sol | Luz sol | Fuego | 8 | Pelea | Los enemigos hacen la mitad de daño. |
| 流星雨 («lluvia de meteoros») | Meteoros | Meteoros | Tierra | 9 | Pelea | Daño. |
| 石化 («petrificación») | Petrif. | Petrif. | Tierra | 9 | Pelea | Los enemigos no actúan. |
| 地縛 («atar a la tierra») | Atadura | Atadura | Tierra | 8 | Pelea | Los enemigos no actúan. |
| 石化解除 («deshacer la petrificación») | Despetr. | Despetr. | Tierra | 10 | Libre | Quita la petrificación a un compañero. |
| 吹雪 («ventisca») | Nevada | Nevada | Agua | 15 | Pelea | Daño. |
| 氷の剣 («espada de hielo») | Glacial | Glacial | Agua | 7 | Pelea | Daño. |
| 睡眠誘発 («provocar el sueño») | Sueño | Sueño | Agua | 8 | Pelea | Los enemigos duermen y no actúan; un golpe los despierta. |
| 招霧 («llamar a la niebla») | Niebla | Niebla | Agua | 7 | Pelea | Los enemigos aciertan la mitad. |
| 魅了 («encantar») | Embrujo | Embrujo | Mente | 8 | Pelea | Los enemigos atacan a otro monstruo. |
| 恐慌誘発 («provocar el pánico») | Pánico | Pánico | Mente | 8 | Pelea | Los enemigos no actúan. |
| 精神を癒す («curar la mente») | Serenar | Serenar | Mente | 5 | Pelea | Devuelve el juicio a un compañero. |
| 覚醒 («despertar») | Avivar | Avivar | Mente | 3 | Pelea | Despierta a un compañero. |
| 傷を癒す («curar las heridas»); combate: ＨＰかいふく, «recuperar PV» | C.herid. | C.herid. | Gaia | 5 | Libre | Recupera vida (nivel de magia + 6). |
| 完全治癒 («curación completa»); combate: ＨＰぜんかい, «PV al máximo» | Sanación | Sanación | Gaia | 25 | Libre | Todo el grupo recupera toda la vida. |
| 毒を癒す («curar el veneno») | C.veneno | C.veneno | Gaia | 5 | Libre | Quita el veneno. |
| マヒを癒す («curar la parálisis») | C.parál. | C.parál. | Gaia | 5 | Pelea | Quita la parálisis (y otros estados). |
| 死者の蘇生 («resucitar a los muertos») | Revivir | Revivir | Gaia | 30 | Acampa | Resucita a un compañero con toda la vida. |
| 体力を奪う («robar la fuerza vital»); combate: ＨＰをうばう, «robar PV» | R. vida | R. vida | Vida | 10 | Pelea | Los enemigos se quedan sin fuerza: ataque y puntería mínimos. |
| 精神を乱す («trastornar la mente»); combate: ＭＰをうばう, «robar PM» | Robar PM | Robar PM | Vida | 10 | Pelea | Quita la mitad de los PM a los enemigos y se los da al lanzador. Solo sirve contra enemigos con PM (por ejemplo, ninjas, draconianos, dragones y Mahavira); los demás no tienen. |
| 不死性解除 («anular la inmortalidad»); combate: のろいをとく, «quitar la maldición» | Purifica | Purifica | Vida | 12 | Pelea | Mata a los muertos vivientes. |
| 死霊を放つ («soltar a los espíritus de los muertos») | Ánimas | Ánimas | Vida | 9 | Pelea | Daño. |

### Objetos, armas y armaduras

Casi todos los nombres japoneses están en katakana y vienen del inglés; la tabla da la palabra inglesa.

| Japonés (origen) | Nombre |
|---|---|
| クラブ (*club*) | Garrote |
| メイス (*mace*) | Maza |
| ハンドアックス (*hand axe*) | Hacha de mano |
| スタッフ (*staff*) | Bastón |
| スターフレイル (*star flail*) | Mangual |
| ヘビーフレイル (*heavy flail*) | Mayal pesado |
| ウォーピッケル (*war pick*) | Pico bélico |
| スピア (*spear*) | Lanza |
| パルチザン (*partisan*) | Partesana |
| グレイブ (*glaive*) | Guja |
| バトルアックス (*battle axe*) | Gran hacha |
| ダガー (*dagger*) | Daga |
| ショートソード (*short sword*) | Espada corta |
| レイピアー (*rapier*) | Estoque |
| クリック (*kris*) | Kris |
| ソード (*sword*) | Espada |
| ホーリーソード (*holy sword*) | Espada sacra |
| ロングサーベル (*long sabre*) | Sable largo |
| バスターソード (*bastard sword*) | Espadón |
| ヒートブレード (*heat blade*) | Hoja ígnea |
| ショートボウ (*short bow*) | Arco corto |
| ロングボウ (*long bow*) | Arco largo |
| スリング (*sling*) | Honda |
| クロスボウ (*crossbow*) | Ballesta |
| Ｈ・クロスボウ (*heavy crossbow*) | Gran ballesta |
| アロー (*arrow*) | Flechas |
| たいまつ («antorcha») | Tea |
| ターゲット (*target*) | Rodela |
| バックラー (*buckler*) | Broquel |
| ウッドシールド (*wood shield*) | Adarga |
| ナイトシールド (*knight shield*) | Escudo noble |
| タワーシールド (*tower shield*) | Pavés |
| レザーアーマー (*leather armour*) | Cota de piel |
| スケールメール (*scale mail*) | Loriga |
| Ｄ・ブレスト (*demi breast*) | Medio peto |
| ブレストアーム (*breast armour*) | Peto |
| ラメラー (*lamellar*) | Cota lamelar |
| チェーンメール (*chain mail*) | Cota de malla |
| Ｄ・プレイト (*demi plate*) | Media coraza |
| プレイトメール (*plate mail*) | Coraza |
| ナイトプレイト (*knight plate*) | Arnés entero |
| ローブ (*robe*) | Túnica |
| ランタン (*lantern*) | Farol |
| 牢の鍵 («llave de la celda») | Llave celda |
| ガレイク・Ｒ (*Galeik ring*) | An. Galeik |
| ダーク・Ｒ (*dark ring*) | An. oscuro |
| リュガ・Ｒ (*Ryuga ring*) | Anillo Ryuga |
| ウィンド・Ｒ (*wind ring*) | An. viento |
| ファイヤ・Ｒ (*fire ring*) | Anillo fuego |
| アース・Ｒ (*earth ring*) | An. tierra |
| ウォーター・Ｒ (*water ring*) | Anillo agua |

### Habilidades

| Japonés (significado) | Nombre |
|---|---|
| 戦鎚 («martillo de guerra») | Almádena |
| 両手用戦鎚 («martillo de guerra a dos manos») | Almádena |
| 連接戦鎚 («martillo articulado») | Mangual |
| 細身剣 («espada fina») | Estoque |
| 剣 («espada») | Espada |
| 両手用剣 («espada a dos manos») | Espadón |
| 弓 («arco») | Arco |
| 石弓 («ballesta») | Ballesta |
| 小型盾 («escudo pequeño») | Esc. pq. |
| 大型盾 («escudo grande») | Esc. gr. |
| 部分装甲 («armadura parcial») | Media arm. |
| 完全装甲 («armadura completa») | Arm.entera |
| 鍵開け («abrir cerraduras») | Ganzúa |
| 格闘 («lucha») | Lucha |

### Escuelas de magia

| Japonés (significado) | Nombre |
|---|---|
| 風系魔法 («magia del viento») | Aire |
| 火系魔法 («magia del fuego») | Fuego |
| 土系魔法 («magia de la tierra») | Tierra |
| 水系魔法 («magia del agua») | Agua |
| 精神系魔法 («magia del espíritu») | Mente |
| 自然系魔法 («magia de la naturaleza») | Gaia |
| 生死系魔法 («magia de la vida y la muerte») | Vida |

### Compañeros

Los diálogos, los mensajes de combate y la hoja de estado usan el nombre completo.

| Nombre completo | Forma corta | Dónde se ve la forma corta |
|---|---|---|
| Sumerogi | Sumero | Ventana del grupo en combate |
| Laraarcas | Lara | Ventana del grupo en combate |
| Zenosbalf | Zenos | Ventana del grupo en combate |
| Arionora | Arion | Ventana del grupo en combate |

</details>


## Notas de traducción

- **El personaje principal no tiene nombre canónico.** En el manual simplemente aparece como "Protagonista".
- **Nombres propios en su forma occidental** (Lambard, Milena, Mahavira, Schneefort). Los nombres de lugar formados por
  palabras inglesas se traducen (Paso de las Nubes, las Cumbres Oscuras).
- **Abreviaturas de la pantalla de estado:** FUE (fuerza), POD (poder), PV (puntos de vida), INT (inteligencia), DES (destreza), PM (puntos de magia), NM (nivel de magia).
- **«Gaia»:** la escuela de magia de la naturaleza (自然系, "natural") se llama «Gaia», como en la versión de
  PC Engine CD. Las escuelas de magia usan nombres cortos: Aire, Fuego, Tierra, Agua, Mente, Gaia y Vida.
- **Formas cortas:** cada nombre tiene un espacio fijo en el disco, y algunos nombres de las listas usan una forma corta.
  En los combates, los estados usan cinco letras: CAÍDO, HECHZ (hechizado), PARAL (paralizado), PETRF (petrificado)
  y SUEÑO. En la ventana del grupo en combate, cuatro compañeros usan una forma corta: Sumero (Sumerogi),
  Lara (Laraarcas), Zenos (Zenosbalf) y Arion (Arionora).
- **Memoria del programa:** se reorganiza la memoria del programa de la introducción para dar espacio a la traducción
  y a los subtítulos, así como a las rutinas mejoradas.

## Créditos

Traducción, programación y gráficos: Vorvek.Loc Traducciones.
