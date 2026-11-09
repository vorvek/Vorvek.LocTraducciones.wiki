# Death Bringer (PC Engine CD)

*Death Bringer - The Knight of Darkness* (デスブリンガー, Telenet Japan, 1990) es un juego de rol en primera persona
para PC Engine CD. Es un port de un clásico de 1988 para PC-9801 que solo salió en Japón. El protagonista, un joven
aventurero del pueblo de Solon, se enfrenta a los Caballeros de Diga y al libro sagrado de las tinieblas que da
nombre al juego.

- **Título en español:** *Death Bringer - El Caballero de la Oscuridad*
- **Versión:** 1.1
- **Estado:** traducción completa y mejoras
- **Requisito:** **System Card 3.0** (Super CD-ROM²). El parche requiere memoria extra.
- **Descarga:** [Death-Bringer-PCE-T-Es-v1.1.zip](https://github.com/vorvek/Vorvek.LocTraducciones/releases/download/death-bringer-pce-v1.1/Death-Bringer-PCE-T-Es-v1.1.zip)

![Subtítulos](images/deathbringer-pce-subtitulos.png)
![Diálogo](images/deathbringer-pce-dialogo.png)

## Qué incluye

- **Traducción de todos los textos:** diálogos, menús, tiendas, objetos, armas, hechizos, enemigos, lugares y mensajes.
- **Fuente nueva de ancho variable** para los diálogos y los menús, con acentos, ñ, ¿ y ¡.
- **Fuente pequeña** con minúsculas, acentos y ñ para los rótulos, los combates y la pantalla de estado.
- **Pantalla de introducción de nombre con alfabeto latino.**
- **Subtítulos en español para todas las escenas habladas.**

## Mejoras

El port de PC Engine de este juego se hizo con prisas, así que adicionalmente se le ha dado un lavado de cara para hacerlo
algo más agradable de jugar:

- **Exploración más ágil:** en la ciudad, los giros y los pasos tardan la mitad (la vista 3D usa una tabla
  precalculada en lugar de una búsqueda lenta).
- **Vuelta más rápida a la calle** después de una tienda, una habitación o la pantalla de estado.
- **La vista 3D se queda en pantalla**, con todas sus paredes, mientras hay una caja de texto (el original la ponía en
  negro), y al cerrar la caja ya no hay un momento en negro.
- **Cursor nuevo:** una mano que señala, fija, en todos los menús y listas. Se ha introducido para utilizar un poco mejor
 el espacio en la interfaz y permitir palabras más largas.
- **Colores:** los cambios de paleta se hacen durante el retrazado vertical, así que en hardware real ya no aparecen
  líneas cortas al abrir o cerrar cajas, ni el fondo amarillo al descansar o al cambiar de zona.

![Menú de conversación](images/deathbringer-pce-menu.png)
![Tienda](images/deathbringer-pce-tienda.png)
![Pantalla de estado](images/deathbringer-pce-estado.png)

## Cambios en la versión 1.1

- **Todos los hechizos tienen efecto.** En el port de PC Engine, once hechizos solo mostraban su animación: Silencio,
  Ocultar, Explosión, Égida, Luz solar, Nevada, Niebla, Serenar, Avivar, Robar vida y Exorcismo. Ahora funcionan
  según el código de la versión de X68000. La tabla de hechizos de más abajo da los detalles.
- **Nivel de las técnicas:** el juego leía mal su tabla de niveles, y cualquier técnica con algo de experiencia
  contaba como nivel 15. Ahora las técnicas suben de nivel con el uso (tabla de la versión de X68000), así que el
  principio del juego es más difícil.
- **Resistencias a la magia:** la resistencia de los enemigos a un hechizo dependía del daño del hechizo y no de su
  elemento. Ahora depende del elemento.
- **Curar heridas** solo devolvía el primer atributo; ahora devuelve los cuatro.
- **Sueño, Embrujo y Pánico** fallaban siempre al principio de un combate, antes del primer golpe. Ya no.

## Cómo aplicar el parche

El parche se aplica a la pista 02 (la pista de datos) de un volcado con pistas separadas, como los de Redump. Las
demás pistas (01 y 03 a 28, audio) no cambian. Necesitas una copia que coincida con Redump:

| Disco | Redump | Archivo de origen | CRC32 | SHA-1 |
|---|---|---|---|---|
| *Death Bringer - The Knight of Darkness* (PC Engine CD), TJCD0007 | [disco 2410](http://redump.org/disc/2410/) | `Death Bringer - The Knight of Darkness (Japan) (Track 02).bin` | `cc822800` | `a21ac71bf4dbe05038683ebcd8c4cde0572cbecd` |

1. Aplica el parche a la pista 02 con xdelta UI, Delta Patcher, [Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/)
   o `xdelta3 -d -s original.bin parche.xdelta nuevo.bin`.
2. Sustituye el archivo de la pista 02 por el nuevo, con el mismo nombre.
3. Deja las demás pistas como están y abre el .cue con la System Card 3.0.

El archivo `LEEME.txt` del .zip tiene las instrucciones completas y las sumas de control. Las partidas guardadas con
la versión japonesa funcionan; un nombre escrito con kana se ve con otras letras.

## Nombres largos y cortos

Muchos nombres tienen un espacio fijo en el disco: las listas de las tiendas y del grupo tienen 49 píxeles de ancho
en dos líneas, la letra pequeña tiene 9 casillas y el panel lateral, 7. Por eso el juego muestra una forma corta en
algunas pantallas. Estas tablas dan las dos formas.

<details>
<summary>Ver las tablas (contienen spoilers)</summary>

### Hechizos (29)

La «Forma larga» es la de las tiendas de magia; la «Forma corta» es la de la página de magia y de las listas de
combate. «Clase» y «MP» salen de los datos de cada hechizo en el disco. La columna «Manual» resume la
descripción del manual japonés del juego. La columna «Código» dice qué hace el código de combate de esta versión de
PC Engine, con el parche 1.1:

- **Nivel:** el nivel del lanzador en la escuela del hechizo. El daño de un hechizo es «base + factor × nivel».
  Cada enemigo tiene una resistencia a cada elemento (ver «Resistencias de los enemigos», más abajo).
- **Probabilidad:** los hechizos de daño y de estado pueden fallar.
- **MP:** si el lanzador no tiene MP suficientes, el hechizo sale igual y después el lanzador cae desmayado.
- **Juego original:** en el port de PC Engine sin parche, once hechizos solo mostraban su animación (ver
  «Cambios en la versión 1.1»). El parche les da el efecto de la versión de X68000.
- **Un segundo motor de combate:** el disco tiene otro código de combate con más mensajes de estado («magia
  sellada», «desaparece», «en la bruma», «se debilita», «vuelve en sí», «despierta»). Parece una versión anterior:
  llama a rutinas que ya no existen en el código del juego y nada lo carga, así que al parecer no se ejecuta nunca.

| Japonés (significado) | Forma larga | Forma corta | Clase | MP | Manual | Código |
|---|---|---|---|---|---|---|
| 雷撃 («golpe de rayo») | Rayo | Rayo | Aire | 12 | Lanza un rayo que derriba a los enemigos en fila. | Daño: 6 + 2 × nivel. |
| 魔法の矢 («flecha mágica») | Dardo mágico | D. mágico | Aire | 7 | Crea flechas de viento y las lanza al enemigo. | Daño: 5 + 1,6 × nivel. |
| 静寂 («silencio») | Silencio | Silencio | Aire | 8 | Hace callar al enemigo y sella su magia. | El objetivo no puede lanzar hechizos durante 4 + 0,5 × nivel turnos. |
| 姿を消す («hacer desaparecer la figura») | Ocultar | Ocultar | Aire | 6 | Funde el cuerpo con el aire y lo oculta. | Los ataques físicos aciertan menos al objetivo (esquiva × 1,5) durante 4 + 0,5 × nivel turnos. |
| 爆燃 («deflagración») | Explosión | Explosión | Fuego | 15 | Envuelve a muchos enemigos en una gran explosión. | Daño: 6 + 2 × nivel al objetivo y a los enemigos que están a una casilla de él. |
| 火球 («bola de fuego») | Bola ígnea | B. ígnea | Fuego | 7 | Crea una energía ardiente y la lanza al enemigo. | Daño: 5 + 1,6 × nivel. |
| 炎の盾 («escudo de llamas») | Égida | Égida | Fuego | 6 | Cubre de llamas al lanzador y mantiene lejos a los enemigos. | Daño: 5 + 1,8 × nivel a los enemigos que están junto al lanzador. |
| 太陽の光 («luz del sol») | Luz solar | Luz solar | Fuego | 8 | Con su luz deja sin vista a los seres que viven en la oscuridad. | Todos los enemigos que fallan la tirada hacen la mitad de daño físico durante 4 + 0,5 × nivel turnos. |
| 流星雨 («lluvia de meteoros») | Lluvia estelar | Ll.estel. | Tierra | 9 | Hace caer meteoros sobre el enemigo. | Daño: 5 + 1,8 × nivel. |
| 石化 («petrificación») | Petrificar | Petrific. | Tierra | 9 | Convierte en piedra el cuerpo del enemigo. | Puede petrificar al objetivo. Petrificado, no actúa. |
| 地縛 («atar a la tierra») | Atadura | Atadura | Tierra | 8 | Ata los pies del enemigo a la tierra. | Puede paralizar al objetivo. Paralizado, no actúa. |
| 石化解除 («deshacer la petrificación») | Curar piedra | Despetrif | Tierra | 10 | Devuelve a su estado normal un cuerpo petrificado. | Quita la petrificación. |
| 吹雪 («ventisca») | Nevada | Nevada | Agua | 15 | Levanta una ventisca que congela a los enemigos. | Daño: 6 + 2 × nivel al objetivo y a los enemigos que están a una casilla de él. |
| 氷の剣 («espada de hielo») | Hoja de hielo | H. hielo | Agua | 7 | Crea una espada de hielo y la lanza al enemigo. | Daño: 5 + 1,6 × nivel. |
| 睡眠誘発 («provocar el sueño») | Sueño | Sueño | Agua | 8 | Hace caer el relente de la noche y duerme a los enemigos. | Puede dormir al objetivo. Dormido, no actúa. |
| 招霧 («llamar a la niebla») | Niebla | Niebla | Agua | 7 | Llama a la niebla, que llena de miedo a los enemigos. | Todos los enemigos que fallan la tirada aciertan la mitad con sus ataques físicos hasta el final del combate. (En X68000 se defienden o huyen; el combate de PC Engine no tiene esas acciones.) |
| 魅了 («encantar») | Embrujo | Embrujo | Mente | 8 | Calma el espíritu del enemigo y le quita las ganas de luchar. | Puede embrujar al objetivo. Embrujado, no elige qué hace. |
| 恐慌誘発 («provocar el pánico») | Pánico | Pánico | Mente | 8 | Enloquece al enemigo y le quita el juicio. | Puede aterrorizar al objetivo. Aterrado, no elige qué hace. |
| 精神を癒す («curar la mente») | Serenar | Serenar | Mente | 5 | Devuelve a la normalidad una mente hechizada. | Quita el embrujo y el pánico. |
| 覚醒 («despertar») | Avivar | Avivar | Mente | 3 | Despierta una mente dormida. | Despierta al objetivo. |
| 疲れを癒す («curar el cansancio») | Curar fatiga | C. fatiga | Gaia | 5 | Elimina el cansancio acumulado en el cuerpo. | Recupera una cuarta parte de la vida máxima, sin pasar del máximo. |
| 傷を癒す («curar las heridas») | Curar heridas | C. herid. | Gaia | 7 | Devuelve la fuerza que las heridas quitaron. | Devuelve los cuatro atributos a su valor normal. No recupera vida. |
| 毒を癒す («curar el veneno») | Curar veneno | C. veneno | Gaia | 5 | Neutraliza el veneno del cuerpo. | Quita el veneno. |
| マヒを癒す («curar la parálisis») | Curar parálisis | C. parál. | Gaia | 5 | Devuelve a la normalidad un cuerpo paralizado. | Quita la parálisis. |
| 死者の蘇生 («resucitar a los muertos») | Resucitar | Resucitar | Gaia | 0 | Devuelve el alma de un muerto a su cuerpo. | Solo fuera de combate. Devuelve la vida a un compañero muerto y sus atributos a su valor normal. No le devuelve vida ni MP: hay que descansar. |
| 体力を奪う («robar la fuerza vital») | Robar vida | R. vida | Vida | 10 | Debilita al enemigo. | Enemigos: su ataque y su puntería bajan a 1 hasta el final del combate.<br/>Compañero: sus atributos bajan a 1, y su vida y su magia, a 4 como máximo (Curar heridas los devuelve). † |
| 精神を乱す («trastornar la mente») | Aturdir | Aturdir | Vida | 10 | Trastorna la mente del enemigo y le quita poder mágico. | Quita MP: 3 + 0,5 × nivel. Un compañero que se queda sin MP cae desmayado. |
| 不死性解除 («anular la inmortalidad») | Exorcismo | Exorcismo | Vida | 12 | Destruye a un enemigo de cuerpo inmortal. | Daño: 255 a los muertos vivientes. A los demás enemigos no les hace nada. |
| 死霊を放つ («soltar a los espíritus de los muertos») | Ánimas | Ánimas | Vida | 9 | Invoca espíritus de muertos y los lanza al enemigo. | Puede matar al objetivo al instante. |

† A pesar de lo poderoso que pueda parecer, el efecto está reducido con respecto a la versión de x68000, donde el conjuro no se puede resistir y deja la vida máxima de los enemigos a 4. Jefes incluidos.

En las listas de las tiendas, «Curar parálisis» se ve como «Curar parál.».

### Resistencias de los enemigos

Cada hechizo tiene un elemento, y cada enemigo, un porcentaje para cada elemento (tabla del disco):

- **Hechizos de daño** (y Aturdir): el hechizo hace ese porcentaje de su daño. Con 0, no le hace nada.
- **Hechizos de estado** (y Robar vida): el porcentaje es la probabilidad base de que el estado entre; la esquiva del
  enemigo la baja un poco. Con 0, el enemigo es inmune.
- Los hechizos de apoyo (curas, Ocultar, Serenar, Avivar, Resucitar) no usan esta tabla.

Columnas: **Rayo**; **Dardo** (Dardo mágico); **Lluvia** (Lluvia estelar); **Fuego** (Explosión, Bola ígnea,
Égida); **Nevada**; **Hielo** (Hoja de hielo); **Luz** (Luz solar); **Mente** (Sueño, Niebla, Embrujo, Pánico);
**Tierra** (Silencio, Petrificar, Atadura); **Vida** (Robar vida, Aturdir, Ánimas); **Exorc.** (Exorcismo).

| Enemigo | Rayo | Dardo | Lluvia | Fuego | Nevada | Hielo | Luz | Mente | Tierra | Vida | Exorc. |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Banshee | 80 | 30 | 20 | 40 | 30 | 50 | 100 | 100 | 0 | 40 | 100 |
| Murciélago | 90 | 60 | 100 | 90 | 90 | 70 | 0 | 100 | 100 | 100 | 0 |
| Cab. de Diga | 60 | 60 | 80 | 80 | 80 | 50 | 0 | 100 | 100 | 80 | 0 |
| Guerrero Diga | 100 | 100 | 100 | 100 | 100 | 100 | 0 | 100 | 100 | 90 | 0 |
| Cab. blanco | 100 | 100 | 100 | 100 | 100 | 100 | 0 | 100 | 100 | 90 | 0 |
| Elfo oscuro | 100 | 100 | 100 | 100 | 100 | 100 | 0 | 100 | 100 | 90 | 0 |
| Delf | 100 | 100 | 100 | 100 | 100 | 100 | 0 | 100 | 100 | 90 | 0 |
| Draconiano | 60 | 60 | 80 | 80 | 80 | 50 | 0 | 100 | 100 | 80 | 0 |
| Mago Draconia | 100 | 100 | 100 | 100 | 100 | 100 | 0 | 100 | 100 | 90 | 0 |
| Rey Draconia | 100 | 100 | 100 | 100 | 100 | 100 | 0 | 100 | 100 | 90 | 0 |
| Guardia real | 60 | 60 | 80 | 80 | 80 | 50 | 0 | 100 | 100 | 80 | 0 |
| Gárgola | 20 | 10 | 20 | 50 | 40 | 40 | 0 | 0 | 0 | 20 | 0 |
| Necrófago | 80 | 30 | 20 | 40 | 30 | 50 | 100 | 100 | 0 | 40 | 100 |
| Serpiente | 100 | 80 | 100 | 100 | 100 | 90 | 0 | 100 | 100 | 80 | 0 |
| Sanguijuela | 100 | 80 | 100 | 100 | 100 | 90 | 0 | 100 | 100 | 80 | 0 |
| Jefe guardia | 60 | 60 | 80 | 80 | 80 | 50 | 0 | 100 | 100 | 80 | 0 |
| Guardia | 100 | 100 | 100 | 100 | 100 | 100 | 0 | 100 | 100 | 90 | 0 |
| Ninja | 40 | 20 | 20 | 20 | 20 | 20 | 0 | 0 | 0 | 30 | 0 |
| Kunoichi | 40 | 20 | 20 | 20 | 20 | 20 | 0 | 0 | 0 | 30 | 0 |
| Orco guerrero | 100 | 100 | 100 | 100 | 100 | 100 | 100 | 100 | 100 | 100 | 0 |
| Rey orco | 80 | 70 | 90 | 100 | 100 | 60 | 100 | 100 | 100 | 90 | 0 |
| Orco | 100 | 100 | 100 | 100 | 100 | 100 | 100 | 100 | 100 | 100 | 0 |
| Gran rata | 90 | 60 | 100 | 90 | 90 | 70 | 0 | 100 | 100 | 100 | 0 |
| Sombra | 80 | 30 | 20 | 40 | 30 | 50 | 100 | 100 | 0 | 40 | 100 |
| Limo | 40 | 20 | 20 | 100 | 80 | 30 | 0 | 0 | 100 | 30 | 0 |
| Limo oxidante | 40 | 20 | 20 | 100 | 80 | 30 | 0 | 0 | 100 | 30 | 0 |
| Gran araña | 100 | 80 | 100 | 100 | 100 | 90 | 0 | 100 | 100 | 80 | 0 |
| Ratero | 100 | 100 | 100 | 100 | 100 | 100 | 0 | 100 | 100 | 90 | 0 |
| Trífido | 100 | 80 | 100 | 100 | 100 | 90 | 0 | 100 | 100 | 80 | 0 |
| Lobo | 90 | 60 | 100 | 90 | 90 | 70 | 0 | 100 | 100 | 100 | 0 |
| Bandolero | 100 | 100 | 100 | 100 | 100 | 100 | 100 | 100 | 100 | 100 | 0 |
| Ladrón | 100 | 100 | 100 | 100 | 100 | 100 | 100 | 100 | 100 | 100 | 0 |
| Dragón rojo | 60 | 80 | 70 | 10 | 60 | 70 | 0 | 0 | 0 | 50 | 0 |
| Dragón azul | 10 | 80 | 70 | 60 | 60 | 70 | 0 | 0 | 0 | 50 | 0 |
| Dragón dorado | 40 | 70 | 60 | 40 | 40 | 60 | 0 | 0 | 0 | 40 | 0 |
| Karios | 80 | 60 | 50 | 80 | 80 | 50 | 0 | 100 | 0 | 80 | 0 |
| Asura | 40 | 40 | 40 | 60 | 30 | 50 | 0 | 0 | 0 | 50 | 0 |
| Ganesia | 40 | 40 | 40 | 60 | 30 | 50 | 0 | 0 | 0 | 50 | 0 |
| Gólem de roca | 20 | 10 | 20 | 50 | 40 | 40 | 0 | 0 | 0 | 20 | 0 |
| Cab. Negro | 20 | 20 | 20 | 40 | 40 | 20 | 0 | 0 | 0 | 30 | 0 |
| Mahavira | 40 | 20 | 20 | 20 | 20 | 20 | 0 | 0 | 0 | 30 | 0 |
| Ogro | 100 | 100 | 100 | 100 | 100 | 100 | 0 | 100 | 100 | 90 | 0 |
| Drag. tortuga | 90 | 60 | 100 | 90 | 90 | 70 | 0 | 100 | 100 | 100 | 0 |
| Grifo | 80 | 60 | 50 | 80 | 80 | 50 | 0 | 100 | 0 | 80 | 0 |
| Digatos | 40 | 10 | 20 | 20 | 10 | 20 | 0 | 0 | 0 | 10 | 0 |
| Ídolo maligno | 20 | 10 | 20 | 50 | 40 | 40 | 0 | 0 | 0 | 20 | 0 |


### Objetos, armas y armaduras

La «Forma larga» es la de las listas de las tiendas; la «Forma corta» es la de la letra pequeña.

| Forma larga | Forma corta |
|---|---|
| Garrote | Garrote |
| Maza | Maza |
| Pico bélico | Piqueta |
| Hacha de mano | Hachuela |
| Bastón | Bastón |
| Mangual | Mangual |
| Mayal pesado | Mayal |
| Lanza | Lanza |
| Partesana | Partesana |
| Guja | Guja |
| Gran hacha | Hacha |
| Daga | Daga |
| Espada corta | Espadín |
| Estoque | Estoque |
| Kris | Kris |
| Espada | Espada |
| Espada sacra | Esp.sacra |
| Sable largo | Sable |
| Espadón | Espadón |
| Hoja ígnea | H. ígnea |
| Arco corto | Arco cor. |
| Arco largo | Arco lar. |
| Honda | Honda |
| Ballesta | Ballesta |
| Gran ballesta | Ballestón |
| Tea | Tea |
| Espada Galeik | E. Galeik (no sale en las tiendas) |
| Rodela | Rodela |
| Broquel | Broquel |
| Adarga | Adarga |
| Escudo noble | Esc.noble |
| Pavés | Pavés |
| Cota de piel | Cuero |
| Loriga | Escamas |
| Medio peto | Peto leve |
| Peto | Peto |
| Cota lamelar | Lamelar |
| Cota de malla | Malla |
| Media coraza | Coracina |
| Coraza | Coraza |
| Arnés entero | Arnés |
| Túnica | Túnica |
| Farol | Farol |
| Flechas | Flechas |
| Llave de celda | Llave |
| Anillo Galeik | An.Galeik |
| Anillo oscuro | An.oscuro |
| Anillo Ryuga | An.Ryuga |
| Anillo viento | An.viento |
| Anillo fuego | An.fuego |
| Anillo tierra | An.tierra |
| Anillo agua | An.agua |

### Habilidades

| Habilidad | Listas de las tiendas | Letra pequeña | Hoja de estado |
|---|---|---|---|
| Maza | Maza | Maza | Maza |
| Mangual | Mangual | Mangual | Mangual |
| Alabarda | Alabarda | Alabarda | Alabarda |
| Estoque | Estoque | Estoque | Estoque |
| Espada | Espada | Espada | Espada |
| Espadón | Espadón | Espadón | Espadón |
| Arco | Arco | Arco | Arco |
| Ballesta | Ballesta | Ballesta | Ballesta |
| Escudo pequeño | Esc. chico | Esc.peq. | Esc.p |
| Escudo grande | Esc. grande | Esc.gran | Esc.g |
| Armadura pesada | Arm. pesada | Arm.pes. | Arm.p |
| Armadura entera | Arm. entera | Arm.ent. | Arm.e |
| Ganzúa | Ganzúa | Ganzúa | Ganzúa |
| Lucha | Lucha | Lucha | Lucha |

### Escuelas de magia

| Japonés (significado) | Listas y hoja de estado | Letra pequeña |
|---|---|---|
| 風系魔法 («magia del viento») | Aire | M.aire |
| 火炎系魔法 («magia de las llamas») | Fuego | M.fuego |
| 土系魔法 («magia de la tierra») | Tierra | M.tierra |
| 水系魔法 («magia del agua») | Agua | M.agua |
| 精神系魔法 («magia del espíritu») | Mente | M.mente |
| 自然系魔法 («magia de la naturaleza») | Gaia | M.gaia |
| 生命系魔法 («magia de la vida») | Vida | M.vida |

### Compañeros

Los diálogos usan el nombre completo.

| Nombre completo | Forma corta | Dónde se ve la forma corta |
|---|---|---|
| Sumerogi | Sumero | Panel lateral y listas del grupo (templo, tiendas) |
| Arionora | Arion | Panel lateral y listas del grupo (templo, tiendas) |
| Laraarcas | Lara | Panel lateral, listas del grupo, combate y hoja de estado |
| Zenosbalf | Zenos | Panel lateral, listas del grupo, combate y hoja de estado |

</details>

## Notas de traducción

- **Nombres propios en su forma occidental** (Lambard, Remina, Mahavira, Schneefort).
- **«Gaia»:** la escuela de magia de la naturaleza (自然系, "natural") se llama «Gaia» en esta versión, porque
  «Natural» no cabe en las listas de las tiendas y de la pantalla de estado.
- **Pantalla de estado:** las siglas de los atributos son las del original (STR, INT, DEX, POW, CON, H P, M P).
- **Formas cortas:** cada nombre tiene un espacio fijo en el disco, y algunos nombres de las listas usan una forma corta.
- **El personaje principal no tiene nombre canónico.** En el manual simplemente aparece como "Protagonista".

## Créditos

Traducción, programación y gráficos: Vorvek.Loc Traducciones.
