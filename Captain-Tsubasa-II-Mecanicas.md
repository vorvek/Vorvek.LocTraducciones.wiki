# Captain Tsubasa II: mecánicas del juego

> **Aviso: spoilers.** Esta página explica cómo funciona el juego por dentro y revela los cuatro torneos: los
> rivales, los jugadores que se unen a tu equipo, las técnicas secretas como el Ciclón, las escenas ocultas y
> el final.

Volver a la página del parche: [Captain Tsubasa II](Captain-Tsubasa-II).

Los datos salen del código del juego (la ROM japonesa de *Captain Tsubasa Vol. II: Super Striker*) y se
comprobaron en un emulador siempre que fue posible. Entre corchetes van algunas direcciones del código para
quien quiera comprobarlas: «b26 `$8F72`» es la dirección `$8F72` del banco 26. Los bancos 26 a 29 son los del
partido; los bancos 0 a 2, los de la historia y los menús; los bancos 30 y 31 están siempre visibles. Los
nombres son los de esta localización. Las cifras marcadas como *derivadas* son cuentas hechas a partir de las
tablas del juego, no constantes de la ROM.

El motor no es el del primer juego, aunque se parezca: [Captain Tsubasa: mecánicas del
juego](Captain-Tsubasa-Mecanicas) no vale para este.

## Contenido

- [Estadísticas y fuerza](#estadísticas-y-fuerza)
- [Vigor](#vigor)
- [Duelos por el suelo](#duelos-por-el-suelo)
- [Balón en el aire y en el área](#balón-en-el-aire-y-en-el-área)
- [Faltas y balón suelto](#faltas-y-balón-suelto)
- [Tiro contra el portero](#tiro-contra-el-portero)
- [Técnicas](#técnicas)
- [Experiencia y niveles](#experiencia-y-niveles)
- [Estadísticas de tus jugadores](#estadísticas-de-tus-jugadores)
- [Tus equipos](#tus-equipos)
- [Táctica, Defensa y cambios](#táctica-defensa-y-cambios)
- [Los torneos](#los-torneos)
- [Equipos rivales](#equipos-rivales)
- [Cómo juega la máquina](#cómo-juega-la-máquina)
- [Penaltis](#penaltis)
- [Reloj](#reloj)
- [Contraseña](#contraseña)
- [Final y contenido oculto](#final-y-contenido-oculto)
- [Curiosidades](#curiosidades)

## Estadísticas y fuerza

La ficha de cada jugador (opción Nivel del menú de equipo) tiene tres bloques, uno por cada altura del balón:

- **Datos** (balón por el suelo): Regate, Pase, Tiro, Segada, Bloqueo y Corte.
- **Raso** (balón bajo, por el aire): Control, Tiro, Dejar, Despeje y Disputa.
- **Alto**: las mismas cinco.
- **Porteros:** Pase, Parada, Puños, Vs reg., Vs tiro y Salida (una para el balón raso y otra para el alto).

El juego no guarda estos valores: los calcula a partir del nivel, sin nada al azar [b28 `$803A`]. Cada jugador
tiene una fila de valores base. Cada valor base es un **índice** en una sola tabla de 192 **potencias**:

**Índice = base + 2 × (nivel − 1), con un máximo de 191. La estadística es la potencia de ese índice.**

| Índice | +0 | +2 | +4 | +6 | +8 | +10 | +12 | +14 | +16 | +18 | +20 | +22 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 8 | 8 | 9 | 9 | 10 | 11 | 11 | 12 | 13 | 13 | 14 | 15 |
| 24 | 16 | 17 | 17 | 18 | 20 | 21 | 22 | 23 | 24 | 26 | 27 | 29 |
| 48 | 30 | 32 | 34 | 36 | 38 | 40 | 42 | 44 | 47 | 49 | 52 | 55 |
| 72 | 58 | 61 | 65 | 68 | 72 | 76 | 80 | 84 | 89 | 94 | 99 | 105 |
| 96 | 111 | 117 | 123 | 130 | 137 | 145 | 153 | 161 | 170 | 179 | 186 | 192 |
| 120 | 198 | 204 | 209 | 213 | 217 | 220 | 222 | 225 | 227 | 229 | 231 | 232 |
| 144 | 234 | 235 | 237 | 238 | 239 | 240 | 241 | 243 | 244 | 245 | 246 | 247 |
| 168 | 248 | 248 | 249 | 250 | 251 | 251 | 252 | 253 | 253 | 253 | 254 | 254 |

Para un índice impar, la potencia está entre las dos de los lados. La tabla empieza en 8, sube despacio, se
acelera en la zona media y se aplana por encima de 120. La tabla completa está en b28 `$9E4E`.

Cada acción y cada técnica suman su propio **bonus al índice**, no a la estadística (ver
[Técnicas](#técnicas)). Por eso un mismo bonus vale más en la zona empinada de la tabla. El Tiro normal
tiene +1 y el Pase y el Regate +2: la potencia real es un poco mayor que la de la ficha.

**Tres estadísticas no salen en la ficha** [b28 `$8206`, `$824C`]: el Pase de un balón raso o alto, el Despeje
del atacante y el Corte de un balón raso o alto. Los dos «Salida» de la ficha del portero no los lee nadie: la
acción Salir usa «Vs reg.» [b28 `$8299`]. El «Pase» del portero tampoco se usa en el partido.

## Vigor

### Máximo

Depende de una columna base de cada jugador y del nivel: base + (nivel − 1) entra en otra tabla, de 400 a 976
[b28 `$9F0E`]. Oliver empieza en 748 y Lima en 400. La tabla [Estadísticas de tus
jugadores](#estadísticas-de-tus-jugadores) da los valores. Antes de cada partido, todos tienen el Vigor al
máximo [b30 `$DB62`].

### Coste de cada acción

| Acción | Vigor |
|---|---|
| Tiro | 80 |
| Volea, Cabezazo | 90 |
| Pase | 20 |
| Regate con rivales encima | 40 |
| Regate sin nadie cerca | 0 |
| Uno-dos | 60 |
| Control | 10 |
| Dejar | 40 |
| Despeje | 80 |
| Bloqueo | 70 |
| Segada | 60 |
| Corte | 50 |
| Disputa | 60 |
| Portero: Parada | 20 |
| Portero: Puños | 40 |
| Portero: Salto tri. (solo Warner) | 200 |
| Portero: Salir | 70 |
| Portero: Esperar, Para reg., Para tiro | 50 |
| Correr con el balón | 3 por paso |

Las técnicas tienen su coste en la tabla de [Técnicas](#técnicas). Bloqueo facial cobra 80 más si detiene el
tiro [b26 `$81ED`]. Los penaltis no cuestan nada.

**Los rivales no gastan Vigor** [b26 `$8FF3`]: el juego solo cobra a tu equipo.

### Recuperación

- **Durante el partido:** +2 por cada unidad de reloj (10 segundos del marcador) para tus 11 jugadores del
  campo, menos el que lleva el balón, que pierde 3 por paso [b31 `$E2BC`, `$E31F`]. Moverse sin balón no
  cuesta nada.
- **Descanso:** + 1/8 del máximo [b30 `$D022`].
- **Antes de la prórroga:** + 1/4 del máximo. Entre las dos partes de la prórroga, nada.

Con esa recuperación, un jugador sin balón gana 360 puntos en una parte de 30:00 (*derivado*): el Vigor se
gasta sobre todo en las técnicas.

### Vigor bajo

- **Tiro y Uno-dos:** si no tienes Vigor suficiente, el menú los rechaza [b30 `$D717`].
- **Técnicas:** tampoco se pueden elegir sin Vigor suficiente.
- **Pase, Regate, Control y las defensas normales** se pueden elegir igual. El Vigor queda en 0 y la potencia
  de esa acción **se divide entre 16**, sin posibilidad de crítico [b26 `$8FC9`]. Si el Vigor llega justo, no
  hay castigo.
- **Portero:** el menú de tiro no mira el Vigor. Si no llega, el valor también baja a 1/16.

Tener el Vigor alto no da ventaja: el valor no baja poco a poco, solo importa llegar al coste.

### Julian

Julian es el único jugador con reglas propias [b26 `$9003`, b30 `$D0F6`]:

- Paga 1,5 veces el coste de todo, salvo sus tiros especiales: Tiro 120, Pase 30.
- Recupera +1 por unidad, y nada si su Vigor está en 0. Pierde 5 por paso con el balón.
- En el descanso recupera 1/16 del máximo, y antes de la prórroga 1/8.
- Si termina un partido con menos de 100 de Vigor, empieza el siguiente con 0. La contraseña lo guarda.

## Duelos por el suelo

Cuando rivales alcanzan al jugador con el balón, se forma un grupo: hasta 5 rivales o 4 de los tuyos que estén
a menos de 7 píxeles en las dos direcciones [b30 `$E4D7`]. El ataque se calcula una vez y cada defensor actúa
por turno. Un defensor que elige Quieto no entra.

### Fuerza del ataque

[b26 `$8F72`.] **A = P × m / 256**, donde P es la potencia de la acción y m un número al azar:

- **m normal:** de 128 a 256.
- **Crítico** (8 de cada 256, un 3 %): m de 256 a 383. El ataque vale de 1 a 1,5 veces P.
- Sin Vigor suficiente: P / 16 y sin crítico.

### Fuerza de la defensa

[b26 `$8D06`.] **D = P × m / 256**, con un máximo de 255. El reparto de m depende de si la acción encaja con el
ataque [tabla b26 `$8DA9`]:

| Ataque | Bloqueo | Segada | Corte |
|---|---|---|---|
| Tiro | **64-256**, crítico | 0-153 | 0-153 |
| Pase | 0-153 | 0-153 | **64-256**, crítico |
| Regate | 0-153 | **64-256**, crítico | 0-153 |
| Uno-dos | 0-153 | 0-153 | **64-256**, crítico |

Solo la acción que encaja puede tener crítico (8 de cada 256; m de 256 a 383). Elegir mal deja el m por debajo
de 153 y casi siempre pierde.

### Resultado

**R = 64 × A / D**, con un máximo de 255 [b26 `$8EE9`, tabla `$828C`]:

| R | Equivale a | Resultado |
|---|---|---|
| 154 o más | A ≥ 2,41 D | El atacante pasa limpio. Puede haber falta. |
| 96-153 | A ≥ 1,5 D | El atacante pasa, pero su ataque pierde D / 4 para el siguiente defensor. |
| 68-95 (Bloqueo: 48-95) | A ≥ 1,06 D (0,75 D) | Balón suelto y termina el duelo. |
| menos | | El defensor se queda el balón. |

El reparto de m del ataque es casi uniforme, así que A vale de media 0,75 P (*derivado*). Con potencias iguales y
la defensa que encaja, R queda cerca de 76: lo normal es un balón suelto. Con la defensa que no encaja, lo normal
es que el atacante pase.

**No hay más modificadores.** La zona, el lado, la distancia y el número de rivales no cuentan en el duelo. Varios
defensores solo pesan por esa resta de D / 4. El nivel suma 2 al índice y nada más [b26 `$803C`].

### Después del duelo

Quien pierde queda fuera de juego un momento: un defensor superado, 6 unidades de reloj; un atacante que pierde,
5. Mientras tanto no entra en ningún grupo [b26 `$9095`, b31 `$E47E`].

## Balón en el aire y en el área

### El balón en vuelo

Un tiro o un pase vuelan, y los jugadores del otro equipo en las casillas que cruza pueden interceptarlos sin
elegir nada: al tiro le oponen Bloqueo (m de 64 a 256) y al pase Corte (m de 0 a 230), sin técnica y sin gastar
Vigor [b26 `$87E1`, `$888B`, `$8DF7`]. Los umbrales son los de los duelos por el suelo. Con un tiro entran casi todos
los que estén en esas casillas; con un pase que cruza ciertas zonas del campo, muchos menos [b28 `$846A`].

Un tiro normal desde tu propio campo solo vuela 79 píxeles y cae suelto [b30 `$DD47`].

La altura del balón que queda en el aire sale de la técnica usada; si la técnica no la fija, se decide al azar
entre raso y alto [b30 `$DCDF`].

### Duelo en el área rival

Cuando un balón raso o alto llega al área (Y de 96 a 159, a 32 píxeles o menos de la línea de fondo), el
atacante elige Tiro, Pase, Dejar o Control, y los defensores Despeje, Corte, Apoyo o Quieto [b26 `$8B4A`]. Apoyo y
Quieto no entran en el duelo. El portero puede entrar (51 o 85 de cada 256 veces, según la casilla) y elige Salir
o Esperar. Esperar no entra en el duelo.

m de cada defensor [b26 `$8DC9`; * = puede tener crítico]:

| Ataque | Corte | Despeje | Portero (Salir) |
|---|---|---|---|
| Pase | 128-256 * | 64-256 | 64-256 |
| Control | 0-153 | 128-256 | 128-256 * |
| Tiro | 0-153 | 64-256 * | 128-256 * |
| Dejar | 64-256 | 0-153 | 0-153 |

Aquí no hay resta de D / 4:

| R | Resultado |
|---|---|
| 160 o más | El atacante supera a ese defensor. |
| 96-159 | Igual, sin posibilidad de falta. |
| 64-95 | Balón suelto. Un portero en Salir queda fuera de la portería 6 unidades. |
| menos | Corte se queda el balón; Despeje lo manda a un sitio al azar; el portero lo atrapa. |

Si el atacante los supera a todos, hace lo que eligió: Tiro va contra el portero (o a puerta vacía si el
portero salió y perdió), Pase sigue, Control lo deja a sus pies con duelo por el suelo contra los que hicieron
Apoyo, y Dejar deja pasar el balón a un compañero. Con Dejar y con los despejes, 224 de cada 256 veces el portero
recibe +26 de desconcierto (ver [Tiro contra el portero](#tiro-contra-el-portero)) [b31 `$E596`].

### Duelo en tu propia área

Si el balón llega al área de quien lo recibe, esa defensa elige Despeje, Pase o Control, y los rivales Disputa,
Corte, Apoyo o Quieto [b26 `$8978`]:

| Ataque | Corte | Disputa |
|---|---|---|
| Pase | 128-256 * | 128-256 |
| Control | 64-256 | 128-256 |
| Despeje | 0-153 | 64-256 * |

Los umbrales son los mismos (160, 96, 64). Con el peor resultado, Corte se queda el balón y Disputa lo deja suelto.

## Faltas y balón suelto

**Faltas** [b26 `$8E33`]: cuando el atacante pasa limpio (el mejor resultado), hay falta 64 de cada 256 veces fuera
del área y 16 de cada 256 dentro. Dentro del área es penalti; fuera, tiro libre. Desde cerca de la portería el tiro
libre es directo, con barrera: el tirador tiene +2 niveles y un jugador de la barrera +3 niveles con Bloqueo.

**Fuera de banda y de fondo:** el juego tiene saques de banda, córneres y saques de puerta [b26 `$8CA4`].

**Balón suelto** [b30 `$DE96`]: el jugador más cercano de cada equipo corre hacia el balón, cada uno a su velocidad
(cada jugador tiene una, que no sale en la ficha). El que llega primero se lo queda.

## Tiro contra el portero

### El tiro

Tu portero elige Parada (+8), Puños (+11) o, solo Warner, Salto tri. (+32, usa la Parada) [b26 `$84F8`, b30 `$D29A`]. El rival
elige por sí mismo (ver [Equipos rivales](#equipos-rivales)).

- **Valor del portero:** D = potencia × (128 a 256, al azar) / 256.
- **Crítico:** 12 de cada 256; **Benji, 50 de cada 256** [b26 `$853A`]. Un portero rival en plena jugada solo lo
  consigue si además sale otra tirada de 8 entre 256. En el crítico, m va de 256 a 383.
- **R = 192 × A / D + B**, con un máximo de 255 [b26 `$8F1F`].
- **B = cansancio + desconcierto**, los dos del portero:
  - **Cansancio:** suma 7 por cada tiro detenido o rechazado (11 con las técnicas marcadas con * en
    [Técnicas](#técnicas)), y vuelve a 0 al encajar un gol. Al usarlo **se le resta 9 × d**, con d la distancia de la
    tabla siguiente, y no baja de 0.
  - **Desconcierto:** 1 de cada 4 veces, tras un rechace o unos Puños, suma 79 (máximo 127). Baja 25 cada 4 unidades de
    reloj (*derivado*) y vuelve a 0 en cada saque de centro.

| R | Resultado |
|---|---|
| 192 o más | Gol. |
| 188-191 | Tiro, Volea o Cabezazo: gol. Técnica: el portero la atrapa. |
| 136-187 | Balón suelto (rechace). |
| menos de 136 | Parada: el portero atrapa el balón. Puños: lo manda a un sitio delante de la portería, suelto. |

Con A igual a D, R vale 192: **un tiro que iguala al portero es gol** (*derivado*). Parar el tiro exige que el
portero supere al tirador de verdad, sobre todo si está cansado.

### Distancia a la portería

Solo sirve para restar cansancio: un tiro no pierde fuerza con la distancia [b30 `$DD81`]. Desde tu línea de fondo, d
baja de 19 a 6, un punto cada 8 píxeles. En los últimos 48 píxeles antes de la línea de fondo rival, d sale de esta
tabla (columnas de 8 píxeles, la 5 es la pegada a la línea; filas de 8 píxeles, la 5 es la central):

| Fila | Col. 0 | Col. 1 | Col. 2 | Col. 3 | Col. 4 | Col. 5 |
|---|---|---|---|---|---|---|
| 0 (banda) | 5 | 5 | 5 | 5 | 5 | 5 |
| 1 | 4 | 4 | 4 | 4 | 4 | 5 |
| 2 | 4 | 3 | 3 | 3 | 3 | 5 |
| 3 | 4 | 3 | 2 | 2 | 2 | 5 |
| 4 | 4 | 3 | 2 | 1 | 1 | 5 |
| 5 (centro) | 4 | 3 | 2 | 1 | 0 | 5 |

### Salida del portero

Si el atacante llega a 12 píxeles o menos de la línea de fondo, delante de la portería (Y de 116 a 139), el
portero sale a su encuentro [b31 `$E27D`, b26 `$86F6`]. El atacante elige Tiro, Pase o Regate; Pase no
tiene duelo. El portero elige Para tiro (Vs tiro) o Para reg. (Vs reg.), con Vigor 50:

| Ataque | Para reg. | Para tiro |
|---|---|---|
| Tiro | 0-179 | 37-255, crítico |
| Regate | 50-255, crítico | 0-191 |

**R = 64 × A / D + B / 4.** Por encima de 168: el portero queda fuera (6 unidades) y un Tiro va a puerta vacía; un
Regate deja un tiro automático, gol 186 de cada 256 veces. De 83 a 168: balón suelto y portero fuera. Menos: lo
atrapa. A puerta vacía se marca 239 de cada 256 veces.

## Técnicas

Las técnicas suman su bonus al índice de la estadística correspondiente. Los tiros especiales usan siempre el
Tiro de la ficha, sea cual sea la altura del balón; la Volea y el Cabezazo usan el Tiro raso y el alto [b28
`$81AA`]. Los valores se dan como bonus de índice y coste de Vigor [tablas b28 `$9460`, `$9554`]; un guion significa
que solo la usan los rivales, que no pagan.

Las técnicas marcadas con * cansan más al portero (ver [Tiro contra el portero](#tiro-contra-el-portero)).

#### Tiros

| Técnica | Índice | Vigor | Balón | Tus jugadores | Rivales |
|---|---|---|---|---|---|
| Tiro | +1 | 80 | suelo | todos | todos |
| Volea | +5 | 90 | raso | todos | todos |
| Cabezazo | +5 | 90 | alto | todos | todos |
| Tiro con efecto * | +21 | 200 | suelo | Oliver | Toninho, Getulio, Diaz |
| Chil. efecto * | +34 | 320 | alto | Oliver |  |
| Tiro del halcón * | +16 | 200 | suelo | Everett | Everett |
| Volea halcón * | +22 | 240 | raso | Everett | Everett |
| Tiro de navaja | +17 | 200 | suelo | Peterson | Peterson |
| Catapulta | +18 | 200 | alto | Jason (con James), James (con Jason) | Jason, James |
| Tiro gemelo * | +19 | 180 | raso | Oliver (con Tom), Tom (con Oliver), Jason (con James), James (con Jason) | Jason, James, Sha, Kim |
| Tiro combinado * | +35 | 380 | raso, alto | Jason (con James), James (con Jason) | Jason, James |
| Tiro del águila * | +26 | 200 | suelo | Callaham | Callaham |
| Tiro del Tigre * | +21 | 240 | suelo | Lenders | Lenders |
| Neo Tigre * | +34 | 370 | suelo | Lenders | Lenders |
| Chilena * | +17 | 160 | alto | Oliver, Tom, Winters, Lenders, Callaham | Carlos, Winters, Callaham, Lenders, Victorino, Tom, Islas, Diaz, Schneider, Coimbra |
| Hiperchilena * | +24 | 250 | alto | Julian | Julian |
| Volea salto * | +24 | 250 | raso | Tom | Tom |
| Tigre efecto * | +45 | 200 | suelo | Oliver (con Lenders) |  |
| Ciclón * | +88 | 400 | suelo, raso, alto | Oliver |  |
| Combo Winters | +18 | 200 | suelo | Yuma (con Winters) | Yuma |
| Tiro banana | +19 | - | suelo |  | Liberio, Santamaria |
| Tiro propulsado | +19 | - | suelo |  | Nei |
| Tiro espejismo * | +22 | - | suelo |  | Carlos |
| Tiro Mach * | +26 | - | suelo |  | Coimbra |
| Tiro serpiente | +14 | - | suelo |  | Kapelman |
| Tiro Deslizante | +14 | - | suelo |  | Pierre |
| Cañonazo * | +15 | - | suelo |  | Napoleón |
| Tiro de fuego * | +21 | - | suelo |  | Schneider |
| Tiro dinamita | +17 | - | alto |  | Satrústegui |
| Cabeza cañón | +17 | - | alto |  | Dirceu |
| Cab. cohete | +13 | - | alto |  | Lampion |
| Pat. dragón * | +18 | - | alto |  | Li Hanne, Li Bankun |
| Tiro voltereta * | +17 | - | raso |  | Diaz |
| Cañón oblicuo * | +33 | - | raso, alto |  | Napoleón, Pierre |
| Doble anguila * | +20 | - | suelo |  | Zagallo |

#### Pases

| Técnica | Índice | Vigor | Tus jugadores | Rivales |
|---|---|---|---|---|
| Pase | +2 | 20 | todos | todos |
| Pase efecto | +21 | 40 | Oliver |  |
| Pase navaja | +26 | 40 | Peterson | Peterson |
| Pase liftado | +20 | - |  | Metza |

#### Regates

| Técnica | Índice | Vigor | Tus jugadores | Rivales |
|---|---|---|---|---|
| Regate | +2 | 40 | todos | todos |
| Sombrero | +7 | 90 | Oliver |  |
| Regate bruto | +13 | 60 | Lenders, Yuma | Zagallo, Yuma, Lenders, Sha, Napoleón, Libuta, Galván |
| F. fantasma | +12 | - |  | Nei |
| Regate doble | +18 | - |  | Carlos |
| Regate veloz | +11 | - |  | Islas |
| Regate erizo | +11 | - |  | Kaltz |

#### Combinaciones

| Técnica | Índice | Vigor | Tus jugadores | Rivales |
|---|---|---|---|---|
| Uno-dos | +12 | 60 | todos | todos |
| Pareja oro | +32 | 120 | Oliver (con Tom), Tom (con Oliver) | Pascal, Diaz |
| Pareja Tojú | +16 | 80 | Lenders (con Mellow), Mellow (con Lenders) | Lenders, Mellow |
| Atq. Géminis | +17 | 80 | Jason (con James), James (con Jason) | Jason, James |
| Atq. Eiffel | +18 | - |  | Napoleón, Pierre |

#### Bloqueos

| Técnica | Índice | Vigor | Tus jugadores | Rivales |
|---|---|---|---|---|
| Bloqueo | +1 | 70 | todos | todos |
| Bloqueo facial | +130 | 400 | Bruce | Bruce |
| Bloqueo aéreo | +28 | 180 | Jason (con James), James (con Jason) |  |
| Bloqueo fuerte | +25 | 180 | Yuma | Dirceu, Yuma, Libuta, Galván |

#### Segadas

| Técnica | Índice | Vigor | Tus jugadores | Rivales |
|---|---|---|---|---|
| Segada | +0 | 60 | todos | todos |
| Segada aérea | +35 | 200 | Jason (con James), James (con Jason) | Jason |
| Segada navaja | +28 | 200 | Peterson | Peterson |
| Segada fuerte | +25 | 200 | Yuma | Dirceu, Yuma, Libuta, Galván |
| Segada Tigre | +29 | 180 | Lenders | Lenders |

#### Cortes

| Técnica | Índice | Vigor | Tus jugadores | Rivales |
|---|---|---|---|---|
| Corte | +0 | 50 | todos | todos |
| Corte aéreo | +39 | 180 | Jason (con James), James (con Jason) | Jason |


Porteros, con Parada: **P. rodando** (Jaitch, +27), **P. doble** (Rashin, +28) y **P. giratoria** (Gertise, +37).

Un mismo personaje puede ser tuyo en una fase y rival en otra, con fichas distintas: Lenders juega con Tojú en el
Campeonato escolar y contigo en el Mundial. Las fichas de rival casi nunca piden compañero; las que lo piden no se
pueden usar, porque el juego lo busca solo entre tus jugadores [b28 `$8CD4`].

### Potencia de los tiros de tus estrellas

Potencia (*derivada*) en los niveles 1, 20 y 41. Un tiro con índice 191 o más vale 255.

| Jugador | Técnica | Nivel 1 | Nivel 20 | Nivel 41 |
|---|---|---|---|---|
| Oliver | Tiro con efecto | 22 | 61 | 186 |
| Oliver | Chilena | 20 | 55 | 170 |
| Oliver | Chil. efecto | 31 | 87 | 218 |
| Oliver | Tiro gemelo | 21 | 58 | 179 |
| Oliver | Ciclón | 133 | 232 | 253 |
| Oliver | Tigre efecto | 42 | 117 | 231 |
| Tom | Tiro gemelo | 20 | 56 | 175 |
| Tom | Chilena | 19 | 53 | 165 |
| Tom | Volea salto | 23 | 65 | 192 |
| Lenders | Tiro del Tigre | 22 | 61 | 186 |
| Lenders | Neo Tigre | 31 | 87 | 218 |
| Lenders | Chilena | 20 | 55 | 170 |
| Everett | Tiro del halcón | 16 | 45 | 141 |
| Everett | Volea halcón | 19 | 53 | 165 |
| Callaham | Tiro del águila | 22 | 61 | 186 |
| Callaham | Chilena | 17 | 48 | 149 |
| Jason | Catapulta | 15 | 43 | 133 |
| Jason | Tiro gemelo | 16 | 44 | 137 |
| Jason | Tiro combinado | 24 | 68 | 198 |

### Cuándo se pueden usar

Ni el nivel, ni la historia, ni ninguna decisión enseñan técnicas: casi todas están disponibles desde el primer
partido en que juega ese jugador [b28 `$8C4A`]. **Neo Tigre, por ejemplo, no tiene ninguna condición.**
Las excepciones:

- **Parejas:** Catapulta, Tiro gemelo, Combo Winters, Pareja oro, Pareja Tojú, Atq. Géminis y las defensas aéreas
  exigen que el compañero esté en el campo. Winters, Mellow y Julian empiezan en el banquillo.
- **Tiro combinado:** además de los gemelos, Yuma en el campo [b28 `$8CFA`].
- **Solo con esa altura de balón:** la columna Balón. Pases, regates y combinaciones, solo por el suelo.
- **Chil. efecto:** ver abajo.
- **Ciclón:** ver abajo.
- **Tigre efecto:** ver abajo.

### Chil. efecto y Meon

[b26 `$8570`, `$8E86`, b16 `$890D`, b0 `$825D`.] Meon, el portero del Gremio, para todas las técnicas:

1. Contra Meon, tu Tiro con efecto siempre se detiene, y cualquier otro tiro distinto del Tiro normal también, hasta el
   paso siguiente. El Tiro normal se juega como siempre.
2. Cada uno de esos otros tiros suma un punto. Con dos, en cuanto un compañero de Oliver lleva el balón por el campo
   rival, el balón va a Oliver y marca un gol automático con la Chil. efecto, que queda aprendida.
3. Si eso no ocurre, Oliver la aprende igualmente al ganar al Gremio [b0 `$825D`]. La contraseña guarda si ya la tiene.

### Ciclón

[b28 `$8D2A`, b30 `$D79F`.] Es el tiro más potente (+88). Oliver lo tiene **desde el partido contra Argentina** (el
siguiente a la victoria sobre Holanda, cuando dice «¡Ya tengo el Ciclón!»), con balón por el suelo, raso o alto,
salvo al lanzar tú un córner o un tiro libre directo [b26 `$932F`, `$943B`].

**El primer Ciclón de toda la partida es gol seguro:** no hay duelo con el portero ni con los defensores. Los
siguientes se juegan con normalidad. Eso queda guardado en la contraseña. La ficha lo muestra desde esa fase.

### Tigre efecto

[b16 `$8942`, b28 `$8D21`, b30 `$D23B`.] Técnica oculta, no sale en la ficha. Con Lenders en el campo, tu equipo
acumula tiros especiales: al segundo, hay 1 posibilidad entre 8 de que Oliver la tenga disponible durante 30 unidades
de reloj (5:00 de marcador), o el contador vuelve a 0. Se usa con balón por el suelo, con Lenders en el campo, y se gasta
al tirar. No se guarda en la contraseña. Vale +45 con 200 de Vigor: mucho mejor que el Tiro con efecto.

### Otras reglas

- **Bloqueo facial** (Bruce, +130): se mueve al último lugar del grupo de defensores y, si detiene el tiro, cobra 80
  de Vigor más [b26 `$8223`, `$81ED`].
- Uno-dos adelanta al jugador con el balón 24 píxeles, Pareja oro 56, Pareja Tojú y Atq. Géminis 32, Atq. Eiffel 48
  [b30 `$DFF4`].

## Experiencia y niveles

### Grupos

La experiencia no es de cada jugador: hay 10 contadores [`$0454`], uno por grupo [b1 `$B9D6`]. Los jugadores de un grupo
tienen el mismo nivel. Las estrellas van solas:

| Grupo | Sao Paulo | Newteam | Japón |
|---|---|---|---|
| 0 | Oliver | Morris | Oliver |
| 1 | Renato | Custer, Taylor | Crocker, Denver, Diamond, Carter, Mason |
| 2 | Lima, Marini | Crocker | Tom |
| 3 | Amaral | Denver | Bruce |
| 4 | Doutor | Tom | Everett, Jason, James, Yuma, Julian |
| 5 | Batista | Diamond | Winters, Peterson, Bright, Mellow |
| 6 | Tahamata | Carter | Lenders |
| 7 | Babington | Bruce | Callaham |
| 8 | Jiu | Everett | Benji |
| 9 | Platón | Mason | Warner |

### Puntos

- **Victoria:** todos los grupos reciben W, aunque no jueguen [b1 `$AF79`]. W sale en la tabla de [Los
  torneos](#los-torneos).
- **Derrota:** todos los grupos reciben W / 4. Perder y repetir también da experiencia.
- **Empate:** no da nada; siempre acaba en prórroga, penaltis, repetición o derrota.
- **Acciones de tu equipo, durante el partido** [b1 `$AFC2`]: **puntos = (W_bajo / 4) × F × 4 / 256**, con
  W_bajo = W módulo 256 y F de esta tabla, para el grupo del jugador. Ganar un duelo como atacante solo cuenta si
  había defensores. Los rivales no ganan nada.

| Clase | Quién | Gol | Atacante gana | Defensor gana | Portero gana |
|---|---|---|---|---|---|
| 0 | los demás | 48 | 12 | 4 | 8 |
| 1 | Lima, Marini | 32 | 8 | 2 | 6 |
| 2 | Custer, Taylor | 32 | 8 | 2 | 6 |
| 3 | Crocker, Denver, Diamond, Carter, Mason (Japón) | 24 | 4 | 2 | 4 |
| 4 | Everett, Jason, James, Yuma, Julian | 24 | 4 | 2 | 4 |
| 5 | Winters, Peterson, Bright, Mellow | 26 | 6 | 2 | 4 |

Un gol de Oliver contra Fluminense da (82 / 4) × 48 × 4 / 256 = 15 puntos. **Fallo del juego:** al calcular, el código
pierde la parte alta de W [b1 `$AFDD`], así que desde Francia, donde W pasa de 255, los puntos de acción se hunden: 266
módulo 256 son 10, y un gol da 1 punto.

Las finales de los torneos (Flamengo, Tojú, Japón) tienen W = 0 y no dan experiencia.

### Niveles

Nivel máximo: 64, que exige 65 535 puntos. La experiencia no pasa de ese número [b1 `$BA90`, `$B02E`].

| Nivel | Exp. | Nivel | Exp. | Nivel | Exp. | Nivel | Exp. |
|---|---|---|---|---|---|---|---|
| 1 | 0 | 17 | 4944 | 33 | 15152 | 49 | 30688 |
| 2 | 96 | 18 | 5456 | 34 | 15888 | 50 | 31952 |
| 3 | 208 | 19 | 6000 | 35 | 16632 | 51 | 33280 |
| 4 | 336 | 20 | 6576 | 36 | 17472 | 52 | 34688 |
| 5 | 528 | 21 | 7168 | 37 | 18320 | 53 | 36224 |
| 6 | 768 | 22 | 7776 | 38 | 19176 | 54 | 37856 |
| 7 | 1016 | 23 | 8400 | 39 | 20040 | 55 | 39632 |
| 8 | 1280 | 24 | 9032 | 40 | 20912 | 56 | 41440 |
| 9 | 1576 | 25 | 9672 | 41 | 21792 | 57 | 43456 |
| 10 | 1920 | 26 | 10320 | 42 | 22784 | 58 | 45504 |
| 11 | 2304 | 27 | 10976 | 43 | 23840 | 59 | 47568 |
| 12 | 2704 | 28 | 11640 | 44 | 24912 | 60 | 49668 |
| 13 | 3120 | 29 | 12312 | 45 | 26000 | 61 | 52096 |
| 14 | 3552 | 30 | 13000 | 46 | 27104 | 62 | 55200 |
| 15 | 4000 | 31 | 13704 | 47 | 28224 | 63 | 59392 |
| 16 | 4464 | 32 | 14424 | 48 | 29440 | 64 | 65535 |

Los niveles se recalculan al empezar el siguiente partido y al cargar una contraseña, no durante el partido [b1
`$A4EB`]. Si alguno cambia, sale la lista «Subes de nivel» con los nombres. Un nivel suma 2 al índice de cada
estadística y 1 al de Vigor; no hay nada al azar.

### Paso de la experiencia entre equipos

Al cambiar de equipo, los grupos nuevos heredan la experiencia de grupos antiguos [b1 `$B050`, tablas `$BB10-$BB2E`]:

| Grupo nuevo | Hereda de |
|---|---|
| Newteam: Tom | Oliver |
| Newteam: Morris, Custer y Taylor, Crocker, Denver | Batista, Lima y Marini, Renato, Amaral |
| Newteam: Diamond, Carter, Bruce, Everett, Mason | Jiu, Platón, Doutor, Babington, Tahamata |
| Sao Paulo otra vez: Oliver | Tom |
| Sao Paulo otra vez: Renato, Lima y Marini, Amaral | Crocker, Custer y Taylor, Denver |
| Sao Paulo otra vez: Doutor, Batista, Tahamata, Babington, Jiu, Platón | Bruce, Morris, Mason, Everett, Diamond, Carter |
| Japón: Oliver, Tom, Lenders | Oliver |
| Japón: Callaham | Babington |
| Japón: Benji, Warner | Renato |
| Japón: Bruce | Doutor |
| Japón: Crocker, Denver, Diamond, Carter, Mason | Lima y Marini |
| Japón: Everett, Jason, James, Yuma, Julian | Babington |
| Japón: Winters, Peterson, Bright, Mellow | Amaral |

Así, el contador de la estrella pasa de Oliver a Tom, de Tom a Oliver y de Oliver a tres jugadores de Japón.

## Estadísticas de tus jugadores

Valores en los niveles **1, 20 y 41**, en ese orden. El nivel 41 es el que el juego espera en la final (ver [Sin
usar](#sin-usar)). Los jugadores con la misma fila de valores van juntos.

| Jugador | Vigor | Regate | Pase | Tiro | Segada | Bloqueo | Corte |
|---|---|---|---|---|---|---|---|
| Oliver | 748/856/940 | 16/44/137 | 14/41/126 | 12/35/108 | 12/35/108 | 11/32/99 | 12/35/108 |
| Lima, Batista, Taylor | 400/562/712 | 8/23/72 | 8/23/72 | 8/23/72 | 8/23/72 | 8/23/72 | 8/23/72 |
| Marini, Custer | 400/562/712 | 8/23/72 | 8/23/72 | 8/23/72 | 8/24/74 | 8/23/72 | 8/24/74 |
| Amaral | 400/562/712 | 9/26/80 | 9/26/80 | 9/25/78 | 10/29/89 | 9/27/84 | 10/28/87 |
| Doutor | 400/562/712 | 9/26/80 | 9/26/80 | 9/25/78 | 11/30/94 | 9/27/84 | 9/26/82 |
| Tahamata | 400/562/712 | 9/25/78 | 8/24/76 | 8/24/74 | 8/24/74 | 8/23/72 | 8/23/72 |
| Babington | 400/562/712 | 12/33/102 | 12/35/108 | 9/27/84 | 9/26/80 | 9/26/80 | 9/25/78 |
| Jiu, Mason | 416/578/724 | 8/24/74 | 8/23/72 | 9/26/82 | 8/24/74 | 8/23/72 | 8/23/72 |
| Platón, Carter | 408/570/718 | 9/27/84 | 9/26/82 | 8/24/76 | 8/23/72 | 8/23/72 | 8/24/74 |
| Morris | 400/562/712 | 8/23/72 | 8/23/72 | 8/24/76 | 9/27/84 | 8/24/76 | 8/23/72 |
| Denver | 400/562/712 | 8/23/72 | 8/23/72 | 8/24/76 | 9/26/82 | 9/25/78 | 9/25/78 |
| Tom | 664/776/884 | 16/44/137 | 14/41/126 | 12/34/105 | 12/35/108 | 10/29/92 | 12/35/108 |
| Diamond | 416/578/724 | 8/24/76 | 9/25/78 | 9/26/80 | 8/23/72 | 8/23/72 | 9/26/80 |
| Bruce | 570/706/830 | 8/23/72 | 8/23/72 | 9/25/78 | 10/28/87 | 10/29/89 | 8/24/74 |
| Everett | 658/770/880 | 9/26/82 | 8/24/74 | 10/29/92 | 8/24/74 | 8/24/74 | 8/24/74 |
| Jason, James | 664/776/884 | 10/28/87 | 8/24/76 | 9/26/82 | 8/23/72 | 8/23/72 | 8/23/72 |
| Winters | 416/578/724 | 11/31/97 | 9/25/78 | 9/27/84 | 8/23/72 | 8/23/72 | 8/23/72 |
| Lenders | 712/824/916 | 10/29/89 | 9/26/82 | 12/35/108 | 13/36/111 | 12/34/105 | 8/24/74 |
| Peterson | 664/776/884 | 9/27/84 | 8/24/76 | 10/28/87 | 12/33/102 | 9/25/78 | 8/24/74 |
| Yuma | 650/764/876 | 9/26/82 | 8/24/74 | 10/28/87 | 10/29/92 | 12/35/108 | 8/24/74 |
| Callaham | 670/782/888 | 12/35/108 | 10/28/87 | 11/30/94 | 12/34/105 | 11/31/97 | 12/33/102 |
| Bright | 400/562/712 | 8/24/76 | 8/24/76 | 9/26/80 | 8/23/72 | 8/24/74 | 8/23/72 |
| Mellow | 400/562/712 | 11/30/94 | 10/28/87 | 8/24/74 | 8/23/72 | 8/23/72 | 8/23/72 |
| Julian | 634/752/868 | 19/53/165 | 17/49/153 | 14/41/126 | 17/49/153 | 12/33/102 | 19/53/165 |

Raso y Alto en el nivel 20, en el orden Control/Tiro/Dejar/Despeje/Disputa:

| Jugador | Raso | Alto |
|---|---|---|
| Oliver | 32/38/43/32/36 | 32/38/43/32/36 |
| Lima, Batista, Taylor | 23/23/23/23/23 | 23/23/23/23/23 |
| Marini, Custer | 23/24/24/24/26 | 23/24/24/24/26 |
| Amaral | 24/26/26/26/29 | 30/33/33/34/38 |
| Doutor | 29/32/32/33/37 | 24/26/26/26/29 |
| Tahamata | 24/25/27/24/26 | 24/25/27/24/26 |
| Babington | 29/28/34/25/28 | 29/28/34/25/28 |
| Jiu, Mason | 23/29/25/24/26 | 23/29/25/24/26 |
| Platón, Carter | 26/26/29/24/26 | 26/26/29/24/26 |
| Morris | 23/26/24/24/27 | 23/26/24/24/27 |
| Denver | 23/26/24/25/28 | 23/27/29/26/29 |
| Tom | 32/37/43/31/35 | 32/37/43/31/35 |
| Diamond | 23/27/26/24/26 | 29/32/35/29/33 |
| Bruce | 23/26/24/28/31 | 23/26/24/28/31 |
| Everett | 24/32/28/24/26 | 24/32/28/24/26 |
| Jason, James | 26/28/29/24/26 | 26/28/29/24/26 |
| Winters | 28/29/31/24/26 | 28/29/31/24/26 |
| Lenders | 29/38/35/34/38 | 29/38/35/34/38 |
| Peterson | 26/30/28/30/32 | 26/30/28/30/32 |
| Yuma | 24/29/27/29/34 | 24/31/29/32/37 |
| Callaham | 30/33/37/31/35 | 31/33/37/31/35 |
| Bright | 24/28/26/24/26 | 24/28/26/24/26 |
| Mellow | 27/25/30/24/26 | 27/25/30/24/26 |
| Julian | 39/44/55/45/34 | 39/44/55/45/34 |

| Portero | Vigor | Parada | Puños | Vs reg. | Vs tiro |
|---|---|---|---|---|---|
| Renato | 400/562/712 | 9/27/84 | 9/27/84 | 8/24/74 | 8/24/74 |
| Crocker | 400/562/712 | 8/23/72 | 9/25/78 | 8/24/74 | 8/24/74 |
| Benji | 634/752/868 | 26/74/206 | 29/80/213 | 17/47/145 | 17/47/145 |
| Warner | 570/706/830 | 17/48/149 | 23/65/192 | 14/39/120 | 14/39/120 |

## Tus equipos

No controlas siempre al mismo equipo [b2 `$AA47`]:

| Nº | Sao Paulo | Newteam | Japón |
|---|---|---|---|
| GK | Renato | Crocker | Warner |
| 2 | Lima | Custer | Peterson |
| 3 | Marini | Taylor | Yuma |
| 4 | Amaral | Bruce | Bruce |
| 5 | Doutor | Denver | Callaham |
| 6 | Batista | Morris | Jason |
| 7 | Tahamata | Carter | James |
| 8 | Babington | Diamond | Tom |
| 9 | Jiu | Everett | Lenders |
| 10 | Oliver | Tom | Oliver |
| 11 | Platón | Mason | Everett |
| Táctica inicial | 4:3:3 | 4:3:3 | 4:4:2 |

**Banquillo de Japón:** Winters, Mellow, Denver, Diamond, Carter, Mason, Bright, Julian, y los porteros Benji y Crocker.
Sao Paulo y Newteam no tienen banquillo. Tu equipo no tiene jugadores sin nombre.

- **Copa Río:** Sao Paulo, con Oliver.
- **Campeonato escolar:** Newteam, sin Oliver: la estrella es Tom.
- **Copa Japón:** Sao Paulo otra vez.
- **Mundial:** Japón.

Empiezas en el nivel 1. Todos los demás arrancan con la experiencia heredada (ver arriba), no con un nivel fijo.

## Táctica, Defensa y cambios

### Reunión

Antes de cada partido [b1 `$A64C`]:

- **INFO:** el entrenador habla del rival de esa fase.
- **NOTAS:** muestra una contraseña nueva.
- **EQUIPO:** el menú de equipo.
- **JUGAR:** empieza el partido.

En el descanso y antes de la prórroga también puedes abrir el menú de equipo. En el partido, a balón parado (después
de un gol y en los saques), un menú permite cambiar Táctica, Defensa y jugadores [b26 `$987B`].

### Táctica

La Táctica cambia las posiciones, no las estadísticas [b30 `$DC87`, b27 `$A6AD`]:

| Táctica | Líneas (según las posiciones) |
|---|---|
| 4:3:3 | 2-5 / 6-8 / 9-11 |
| 4:4:2 | 2-5 / 6-9 / 10-11 |
| 3:5:2 | 2-4 / 5-9 / 10-11 |
| Brasil | 2-5 / 6-7 / 8-11 |

Los números van con el puesto, no con el jugador. La fila de valores no cambia.

### Defensa

Solo cambia adónde corren los jugadores sin balón [b27 `$A103`, `$AB65`]. Hay 12 tablas (Táctica × Defensa) con 15
zonas del balón, 10 jugadores y dos posiciones al azar. Medias de las tablas (*derivado*):

- **Normal:** la colocación de base.
- **Presión:** los delanteros bajan unos 24 píxeles hacia el centro del campo y todos presionan juntos.
- **Contra:** defensas y medios se retrasan unos 12 píxeles; los delanteros se quedan arriba.

La máquina usa las mismas tablas con su Táctica y su Defensa.

### Cambios

- **Japón:** hasta 3 sustituciones por partido [b1 `$A8F8`]. Antes de empezar no cuentan. El que sale no puede volver [b1
  `$AABF`]. Los porteros del banquillo solo pueden sustituir al portero [b26 `$9A17`].
- **Sao Paulo y Newteam:** solo puedes cambiar de posición a dos jugadores del campo.
- **Nivel** muestra la ficha de cada jugador y, con otra pulsación, su lista de técnicas.

## Los torneos

Hay 34 fases en línea recta: no hay ramas [b0 `$8000`, `$0026`]. Quién es el rival depende solo de la fase, y las
victorias suben la fase de una en una. La «liguilla» del Mundial es una eliminatoria más: el juego no tiene tablas de
puntos.

| Fase | Tu equipo | Rival | Partes | Empate | Si pierdes, vuelves a | W |
|---|---|---|---|---|---|---|
| Copa Río, ronda 1 | Sao Paulo | Fluminense | 30:00 | prórroga y penaltis | Fluminense | 82 |
| Copa Río, ronda 2 | Sao Paulo | Corinthians | 30:00 | prórroga y penaltis | Fluminense | 84 |
| Copa Río, ronda 3 | Sao Paulo | Gremio | 30:00 | prórroga y penaltis | Gremio | 86 |
| Copa Río, ronda 4 | Sao Paulo | Palmeiras | 30:00 | prórroga y penaltis | Gremio | 88 |
| Copa Río, ronda 5 | Sao Paulo | Santos | 30:00 | prórroga y penaltis | Santos | 90 |
| Copa Río, final | Sao Paulo | Flamengo | 30:00 | prórroga y penaltis | Santos | 0 |
| Campeonato escolar, ronda 1 | Newteam | Kunimi | 30:00 | penaltis | Kunimi | 109 |
| Campeonato escolar, ronda 2 | Newteam | Akita | 30:00 | penaltis | Kunimi | 123 |
| Campeonato escolar, ronda 3 | Newteam | Tatsunami | 30:00 | penaltis | Tatsunami | 142 |
| Campeonato escolar, ronda 4 | Newteam | Mambo | 30:00 | penaltis | Tatsunami | 154 |
| Campeonato escolar, ronda 5 | Newteam | Flynet | 30:00 | penaltis | Flynet | 160 |
| Campeonato escolar, final | Newteam | Tojú | 35:00 | prórroga y penaltis | Flynet | 0 |
| Copa Japón, ronda 1 | Sao Paulo | Roma | 30:00 | prórroga y penaltis | Roma | 177 |
| Copa Japón, ronda 2 | Sao Paulo | Uruguay | 30:00 | prórroga y penaltis | Roma | 189 |
| Copa Japón, ronda 3 | Sao Paulo | Hamburgo | 30:00 | prórroga y penaltis | Hamburgo | 213 |
| Copa Japón, final | Sao Paulo | Japón | 35:00 | prórroga y penaltis | Hamburgo | 0 |
| Mundial: Asia, ronda 1 | Japón | Siria | 30:00 | prórroga y penaltis | Siria | 200 |
| Mundial: Asia, ronda 2 | Japón | China | 30:00 | prórroga y penaltis | Siria | 231 |
| Mundial: Asia, ronda 3 | Japón | Irán | 30:00 | prórroga y penaltis | Irán | 234 |
| Mundial: Asia, ronda 4 | Japón | Corea Norte | 30:00 | prórroga y penaltis | Irán | 237 |
| Mundial: Asia, ronda 5 | Japón | Arabia S. | 30:00 | prórroga y penaltis | Arabia S. | 240 |
| Mundial: Asia, final | Japón | Corea Sur | 30:00 | prórroga y penaltis | Arabia S. | 242 |
| Mundial: liguilla, gira | Japón | Vasco | 30:00 | cuenta como derrota | Vasco | 242 |
| Mundial: liguilla, ronda 1 | Japón | Polonia | 35:00 | prórroga y penaltis | Polonia | 245 |
| Mundial: liguilla, ronda 2 | Japón | Inglaterra | 35:00 | prórroga y penaltis | Polonia | 248 |
| Mundial: liguilla, ronda 3 | Japón | URSS | 35:00 | prórroga y penaltis | URSS | 254 |
| Mundial: liguilla, ronda 4 | Japón | Francia | 35:00 | prórroga y penaltis | URSS | 266 |
| Mundial: final, ronda 1 | Japón | México | 35:00 | prórroga y penaltis | México | 266 |
| Mundial: final, ronda 2 | Japón | Italia | 35:00 | prórroga y penaltis | México | 269 |
| Mundial: final, ronda 3 | Japón | Holanda | 35:00 | prórroga y penaltis | Holanda | 272 |
| Mundial: final, ronda 4 | Japón | Argentina | 35:00 | prórroga y penaltis | Holanda | 311 |
| Mundial: final, ronda 5 | Japón | Alemania | 35:00 | prórroga y penaltis | Alemania | 317 |
| Mundial: final, final | Japón | Brasil | 35:00 | prórroga; si sigue el empate, se repite el partido | Alemania | 325 |
| Mundial: final, repetición | Japón | Brasil | 35:00 | prórroga y penaltis | Alemania | 325 |

[Fases b1 `$BCD1`; empate b0 `$83BA`; derrota b0 `$8398`; W b1 `$BA4C`.] W es la experiencia de ganar ese partido; perderlo da
W / 4.

### Derrotas

No hay fin de partida. Tras una derrota vuelves a la fase de la columna «Si pierdes», sin perder experiencia ni
técnicas [b0 `$81E6`]. Las fases van por parejas, así que perder puede costar dos partidos:

- Perder contra Corinthians te devuelve a Fluminense.
- Perder la final del Mundial o su repetición te devuelve a Alemania.

Ningún partido exige perder y ninguno tiene una derrota preparada.

### Empates

- **Campeonato escolar, rondas 1-5:** penaltis directamente.
- **Vasco (gira del Mundial):** el empate cuenta como derrota, sin prórroga. Repites ese partido.
- **Final contra Brasil:** prórroga. Si sigue el empate, el partido se repite desde 0-0 como fase nueva, y esta vez Coimbra
  juega desde el inicio. La repetición sí llega a penaltis.
- **Todos los demás:** prórroga y penaltis.

El empate de la final no da experiencia: la repetición es una fase más.

### Reglas de cada equipo

[Todas las lecturas de `$002B`.]

- **Meon (Gremio):** ver [Chil. efecto y Meon](#chil-efecto-y-meon).
- **Mambo:** en la segunda parte entra Julian como nº 10 y los demás cambian de fila.
- **Japón (final de la Copa Japón):** en la segunda parte entra Julian como nº 11, en lugar de Everett.
- **Brasil:** en la segunda parte entra Coimbra, en lugar de Liberio [b30 `$DBEA`].

### Historia y resultado

Los partidos ganados solo hacen avanzar la historia. La escena de victoria sale una sola vez [`$00E4`, `$00E5`]; la
contraseña no guarda eso, así que las escenas anteriores al partido se repiten tras cargarla. El marcador no cambia nada:
ni la historia ni el final. Solo importa ganar.

## Equipos rivales

Los rivales juegan siempre en el nivel 1, también en la final: el byte de nivel de su ficha no se escribe nunca. Cada
uno tiene una fila fija de valores. Los sin nombre van por número. **Reg, Pas, Tir, Seg, Blo, Cor** = Regate, Pase, Tiro, Segada,
Bloqueo, Corte. **Raso** y **Alto** dan Control/Tiro/Dejar/Despeje/Disputa. Tras cada técnica va su potencia (*derivada*:
estadística más bonus). Pos. es el grupo de valores del juego; el puesto en el campo depende de la Táctica.

### Fluminense (Copa Río, ronda 1)

Táctica 4:3:3, defensa Normal.

| Jugador | Pos. | Reg | Pas | Tir | Seg | Blo | Cor | Raso | Alto | Técnicas |
|---|---|---|---|---|---|---|---|---|---|---|
| Nº 2, 3, 4, 5 | DF | 9 | 9 | 8 | 8 | 8 | 8 | 8/8/8/8/8 | 8/8/8/8/8 |  |
| Nº 6, 8, 10 | MF | 9 | 9 | 8 | 8 | 8 | 8 | 8/8/8/8/8 | 8/8/8/8/8 |  |
| Nº 7, 9, 11 | FW | 9 | 9 | 8 | 8 | 8 | 8 | 8/8/8/8/8 | 8/8/8/8/8 |  |

Portero sin nombre: Parada 9, Puños 9, Vs reg. 8, Vs tiro 8. Ante un tiro elige: Parada 3/8, Puños 5/8.

### Corinthians (Copa Río, ronda 2)

Táctica Brasil, defensa Normal.

| Jugador | Pos. | Reg | Pas | Tir | Seg | Blo | Cor | Raso | Alto | Técnicas |
|---|---|---|---|---|---|---|---|---|---|---|
| **Satrústegui** (nº 9) | FW | 13 | 14 | 10 | 8 | 8 | 8 | 8/10/9/8/8 | 10/10/11/8/8 | Tiro dinamita 16 |
| **Liberio** (nº 10) | MF | 14 | 13 | 10 | 8 | 8 | 8 | 10/10/10/8/8 | 10/10/10/8/8 | Tiro banana 17 |
| Nº 2, 3, 4, 5 | DF | 9 | 10 | 9 | 8 | 8 | 8 | 8/10/9/8/8 | 8/10/9/8/8 |  |
| Nº 6, 8 | MF | 9 | 10 | 9 | 8 | 8 | 8 | 8/10/9/8/8 | 8/10/9/8/8 |  |
| Nº 7, 11 | FW | 10 | 10 | 9 | 8 | 8 | 8 | 8/10/9/8/8 | 8/10/9/8/8 |  |

Portero sin nombre: Parada 10, Puños 10, Vs reg. 8, Vs tiro 8. Ante un tiro elige: Parada 2/8, Puños 6/8.

### Gremio (Copa Río, ronda 3)

Táctica 4:4:2, defensa Contra.

| Jugador | Pos. | Reg | Pas | Tir | Seg | Blo | Cor | Raso | Alto | Técnicas |
|---|---|---|---|---|---|---|---|---|---|---|
| **Da Silva** (nº 9) | FW | 15 | 13 | 13 | 10 | 10 | 10 | 12/13/15/11/12 | 12/13/15/11/12 |  |
| Nº 2, 3, 4, 5 | DF | 13 | 12 | 10 | 8 | 8 | 8 | 9/10/9/8/8 | 9/10/9/8/8 |  |
| Nº 6, 8, 10 | MF | 14 | 13 | 10 | 8 | 8 | 8 | 9/10/9/8/8 | 9/10/9/8/8 |  |
| Nº 7, 11 | FW | 14 | 13 | 10 | 8 | 8 | 8 | 9/10/9/8/8 | 9/10/9/8/8 |  |

Portero **Meon**: Parada 14, Puños 14, Vs reg. 37, Vs tiro 37. Ante un tiro elige: Puños 8/8.

### Palmeiras (Copa Río, ronda 4)

Táctica 4:3:3, defensa Contra.

| Jugador | Pos. | Reg | Pas | Tir | Seg | Blo | Cor | Raso | Alto | Técnicas |
|---|---|---|---|---|---|---|---|---|---|---|
| **Toninho** (nº 9) | FW | 17 | 15 | 10 | 12 | 10 | 10 | 13/15/16/12/12 | 13/15/16/12/12 | Tiro con efecto 18 |
| **Nei** (nº 11) | FW | 16 | 16 | 12 | 13 | 10 | 10 | 13/17/16/12/12 | 12/17/16/12/12 | Tiro propulsado 20, F. fantasma 22 |
| Nº 2, 3, 4, 5 | DF | 14 | 13 | 12 | 9 | 9 | 9 | 12/13/9/9/9 | 12/13/9/9/9 |  |
| Nº 6, 8, 10 | MF | 15 | 14 | 12 | 9 | 9 | 9 | 12/13/9/9/9 | 12/13/9/9/9 |  |
| Nº 7 | FW | 15 | 14 | 12 | 9 | 9 | 9 | 12/13/9/9/9 | 12/13/9/9/9 |  |

Portero sin nombre: Parada 13, Puños 13, Vs reg. 11, Vs tiro 11. Ante un tiro elige: Parada 3/8, Puños 5/8.

### Santos (Copa Río, ronda 5)

Táctica 4:4:2, defensa Contra.

| Jugador | Pos. | Reg | Pas | Tir | Seg | Blo | Cor | Raso | Alto | Técnicas |
|---|---|---|---|---|---|---|---|---|---|---|
| **Dirceu** (nº 4) | DF | 13 | 16 | 12 | 8 | 8 | 11 | 13/16/15/12/12 | 13/13/15/12/12 | Cabeza cañón 19, Bloqueo fuerte 16, Segada fuerte 16 |
| **Zagallo** (nº 9) | FW | 13 | 16 | 12 | 13 | 10 | 10 | 13/16/15/11/11 | 13/16/15/11/11 | Doble anguila 21, Regate bruto 18 |
| Nº 2, 3, 5 | DF | 16 | 14 | 13 | 9 | 9 | 9 | 13/13/9/9/9 | 13/13/9/9/9 |  |
| Nº 6, 8, 10 | MF | 16 | 14 | 13 | 9 | 9 | 9 | 13/13/9/9/9 | 13/13/9/9/9 |  |
| Nº 7, 11 | FW | 16 | 14 | 13 | 9 | 9 | 9 | 13/13/9/9/9 | 13/13/9/9/9 |  |

Portero sin nombre: Parada 12, Puños 14, Vs reg. 11, Vs tiro 11. Ante un tiro elige: Parada 3/8, Puños 5/8.

### Flamengo (Copa Río, final)

Táctica Brasil, defensa Normal.

| Jugador | Pos. | Reg | Pas | Tir | Seg | Blo | Cor | Raso | Alto | Técnicas |
|---|---|---|---|---|---|---|---|---|---|---|
| **Getulio** (nº 2) | DF | 16 | 17 | 14 | 14 | 13 | 14 | 14/17/18/12/12 | 14/17/18/12/12 | Tiro con efecto 24 |
| **Santamaria** (nº 6) | MF | 17 | 17 | 14 | 14 | 11 | 11 | 14/19/18/12/12 | 14/19/18/12/12 | Tiro banana 23 |
| **Carlos** (nº 10) | MF | 16 | 22 | 14 | 16 | 11 | 11 | 14/20/18/12/12 | 14/21/18/12/12 | Tiro espejismo 26, Chilena 22, Regate doble 26 |
| Nº 3, 4, 5 | DF | 17 | 14 | 14 | 11 | 11 | 10 | 13/14/11/9/9 | 13/14/11/9/9 |  |
| Nº 7, 9, 11 | FW | 17 | 14 | 14 | 11 | 11 | 10 | 13/14/14/9/9 | 13/14/14/9/9 |  |
| Nº 8 | MF | 17 | 14 | 14 | 11 | 11 | 10 | 13/14/14/9/9 | 13/14/14/9/9 |  |

Portero sin nombre: Parada 14, Puños 15, Vs reg. 12, Vs tiro 12. Ante un tiro elige: Parada 3/8, Puños 5/8.

### Kunimi (Campeonato escolar, ronda 1)

Táctica 4:3:3, defensa Normal.

| Jugador | Pos. | Reg | Pas | Tir | Seg | Blo | Cor | Raso | Alto | Técnicas |
|---|---|---|---|---|---|---|---|---|---|---|
| **Yuma** (nº 4) | DF | 17 | 18 | 13 | 9 | 9 | 11 | 14/17/20/16/14 | 14/17/20/16/14 | Combo Winters 22, Regate bruto 25, Bloqueo fuerte 17, Segada fuerte 17 |
| **Winters** (nº 9) | FW | 22 | 18 | 13 | 16 | 11 | 11 | 14/16/17/11/12 | 14/16/17/11/12 | Chilena 21 |
| Nº 2, 3, 5 | DF | 18 | 16 | 12 | 11 | 11 | 9 | 14/13/12/10/10 | 14/13/12/10/10 |  |
| Nº 6, 8, 10 | MF | 18 | 16 | 12 | 11 | 11 | 9 | 14/13/12/10/10 | 14/13/12/10/10 |  |
| Nº 7, 11 | FW | 18 | 16 | 12 | 11 | 11 | 9 | 14/13/12/10/10 | 14/13/12/10/10 |  |

Portero sin nombre: Parada 13, Puños 14, Vs reg. 13, Vs tiro 13. Ante un tiro elige: Parada 3/8, Puños 5/8.

### Akita (Campeonato escolar, ronda 2)

Táctica 4:4:2, defensa Contra.

| Jugador | Pos. | Reg | Pas | Tir | Seg | Blo | Cor | Raso | Alto | Técnicas |
|---|---|---|---|---|---|---|---|---|---|---|
| **Jason** (nº 9) | FW | 22 | 22 | 15 | 8 | 8 | 8 | 15/15/18/15/13 | 15/15/18/15/13 | Catapulta 24, Tiro gemelo 25, Atq. Géminis 35, Segada aérea 21, Corte aéreo 24 |
| **James** (nº 11) | FW | 22 | 22 | 15 | 8 | 8 | 8 | 15/15/18/15/13 | 15/15/18/15/13 | Catapulta 24, Tiro gemelo 25, Atq. Géminis 35 |
| Nº 2, 3, 4, 5 | DF | 20 | 17 | 13 | 12 | 12 | 11 | 15/14/13/10/11 | 15/14/13/10/11 |  |
| Nº 6, 8, 10 | MF | 21 | 18 | 14 | 12 | 12 | 11 | 15/14/13/10/11 | 15/14/13/10/11 |  |
| Nº 7 | FW | 21 | 18 | 14 | 12 | 12 | 11 | 15/14/13/10/11 | 15/14/13/10/11 |  |

Portero sin nombre: Parada 17, Puños 17, Vs reg. 16, Vs tiro 16. Ante un tiro elige: Parada 3/8, Puños 5/8.

### Tatsunami (Campeonato escolar, ronda 3)

Táctica 4:4:2, defensa Normal.

| Jugador | Pos. | Reg | Pas | Tir | Seg | Blo | Cor | Raso | Alto | Técnicas |
|---|---|---|---|---|---|---|---|---|---|---|
| **Peterson** (nº 4) | DF | 28 | 12 | 14 | 8 | 14 | 13 | 16/14/20/16/13 | 16/14/20/16/13 | Tiro de navaja 23, Pase navaja 24, Segada navaja 18 |
| Nº 2, 3, 5 | DF | 24 | 20 | 12 | 13 | 13 | 12 | 16/13/14/11/11 | 16/13/14/11/11 |  |
| Nº 6, 8, 10 | MF | 24 | 20 | 12 | 13 | 13 | 12 | 16/13/14/11/11 | 16/13/14/11/11 |  |
| Nº 7, 9, 11 | FW | 24 | 21 | 12 | 13 | 13 | 12 | 16/13/14/11/11 | 16/13/14/11/11 |  |

Portero **Sellers**: Parada 18, Puños 20, Vs reg. 15, Vs tiro 15. Ante un tiro elige: Parada 3/8, Puños 5/8.

### Mambo (Campeonato escolar, ronda 4)

Táctica 3:5:2, defensa Normal.

| Jugador | Pos. | Reg | Pas | Tir | Seg | Blo | Cor | Raso | Alto | Técnicas |
|---|---|---|---|---|---|---|---|---|---|---|
| Nº 2, 3, 4, 5 | DF | 26 | 22 | 14 | 14 | 14 | 12 | 18/14/15/12/13 | 18/14/15/12/13 |  |
| Nº 6, 8, 10 | MF | 27 | 23 | 14 | 14 | 14 | 12 | 18/15/15/12/13 | 18/15/15/12/13 |  |
| Nº 7, 9, 11 | FW | 27 | 23 | 14 | 14 | 14 | 12 | 18/15/15/12/13 | 18/15/15/12/13 |  |

Portero sin nombre: Parada 19, Puños 21, Vs reg. 16, Vs tiro 16. Ante un tiro elige: Parada 3/8, Puños 5/8.

En la segunda parte: entra **Julian** como nº 10 y los demás jugadores de campo usan otra fila:

| Jugador | Pos. | Reg | Pas | Tir | Seg | Blo | Cor | Raso | Alto | Técnicas |
|---|---|---|---|---|---|---|---|---|---|---|
| **Julian** (nº 10) | MF | 42 | 42 | 25 | 24 | 24 | 21 | 20/30/24/17/17 | 20/30/24/17/17 | Hiperchilena 48 |
| Los demás | - | 30 | 20 | 17 | 15 | 15 | 12 | 20/17/17/13/14 | 20/17/17/13/14 |  |

### Flynet (Campeonato escolar, ronda 5)

Táctica 4:3:3, defensa Normal.

| Jugador | Pos. | Reg | Pas | Tir | Seg | Blo | Cor | Raso | Alto | Técnicas |
|---|---|---|---|---|---|---|---|---|---|---|
| **Callaham** (nº 10) | MF | 32 | 31 | 14 | 17 | 17 | 14 | 17/15/21/18/15 | 17/15/21/18/15 | Tiro del águila 29, Chilena 23 |
| Nº 2, 3, 4, 5 | DF | 26 | 22 | 14 | 13 | 13 | 13 | 18/14/15/12/13 | 18/14/15/12/13 |  |
| Nº 6, 8 | MF | 27 | 23 | 14 | 13 | 13 | 13 | 18/15/15/12/13 | 18/15/15/12/13 |  |
| Nº 7, 9, 11 | FW | 27 | 23 | 14 | 13 | 13 | 13 | 18/15/15/12/13 | 18/15/15/12/13 |  |

Portero sin nombre: Parada 19, Puños 21, Vs reg. 16, Vs tiro 16. Ante un tiro elige: Parada 3/8, Puños 5/8.

### Tojú (Campeonato escolar, final)

Táctica Brasil, defensa Normal.

| Jugador | Pos. | Reg | Pas | Tir | Seg | Blo | Cor | Raso | Alto | Técnicas |
|---|---|---|---|---|---|---|---|---|---|---|
| **Mellow** (nº 6) | MF | 29 | 29 | 15 | 14 | 13 | 13 | 17/15/21/13/14 | 17/15/21/13/14 | Pareja Tojú 45 |
| **Lenders** (nº 9) | FW | 24 | 28 | 18 | 10 | 16 | 14 | 20/22/23/21/17 | 20/16/23/21/17 | Tiro del Tigre 32, Neo Tigre 45, Chilena 29, Regate bruto 34, Pareja Tojú 43, Segada Tigre 22 |
| **Bright** (nº 10) | MF | 29 | 26 | 16 | 15 | 14 | 13 | 18/17/15/17/15 | 18/17/15/17/15 |  |
| Nº 2, 3, 4, 5 | DF | 26 | 22 | 13 | 13 | 13 | 13 | 20/14/16/13/13 | 20/14/16/13/13 |  |
| Nº 7, 11 | FW | 26 | 22 | 13 | 13 | 13 | 13 | 20/14/16/13/13 | 20/14/16/13/13 |  |
| Nº 8 | MF | 26 | 22 | 13 | 13 | 13 | 13 | 20/14/16/13/13 | 20/14/16/13/13 |  |

Portero **Warner**: Parada 17, Puños 23, Vs reg. 18, Vs tiro 18. Ante un tiro elige: Puños 4/8, Salto tri. 4/8.

### Roma (Copa Japón, ronda 1)

Táctica 4:3:3, defensa Contra.

| Jugador | Pos. | Reg | Pas | Tir | Seg | Blo | Cor | Raso | Alto | Técnicas |
|---|---|---|---|---|---|---|---|---|---|---|
| **Lampion** (nº 9) | FW | 35 | 26 | 16 | 17 | 14 | 16 | 26/17/30/21/17 | 26/17/30/21/17 | Cab. cohete 23 |
| Nº 2, 3, 4, 5 | DF | 28 | 24 | 15 | 16 | 13 | 16 | 22/16/18/14/15 | 22/16/18/14/15 |  |
| Nº 6, 8, 10 | MF | 26 | 23 | 14 | 16 | 13 | 16 | 22/15/18/14/15 | 22/15/18/14/15 |  |
| Nº 7, 11 | FW | 26 | 23 | 14 | 16 | 13 | 16 | 22/15/18/14/15 | 22/15/18/14/15 |  |

Portero sin nombre: Parada 24, Puños 24, Vs reg. 17, Vs tiro 17. Ante un tiro elige: Parada 3/8, Puños 5/8.

### Uruguay (Copa Japón, ronda 2)

Táctica 4:4:2, defensa Normal.

| Jugador | Pos. | Reg | Pas | Tir | Seg | Blo | Cor | Raso | Alto | Técnicas |
|---|---|---|---|---|---|---|---|---|---|---|
| **Da Silva** (nº 9) | FW | 36 | 29 | 18 | 20 | 15 | 17 | 29/20/26/18/17 | 29/20/26/18/17 |  |
| **Victorino** (nº 11) | FW | 38 | 30 | 20 | 20 | 15 | 17 | 29/21/26/18/17 | 29/21/26/18/17 | Chilena 31 |
| Nº 2, 3, 4, 5 | DF | 33 | 29 | 16 | 17 | 15 | 17 | 24/17/20/16/17 | 24/17/20/16/17 |  |
| Nº 6, 8, 10 | MF | 35 | 30 | 17 | 17 | 15 | 17 | 24/18/20/16/17 | 24/18/20/16/17 |  |
| Nº 7 | FW | 35 | 30 | 17 | 17 | 15 | 17 | 24/18/20/16/17 | 24/18/20/16/17 |  |

Portero sin nombre: Parada 27, Puños 27, Vs reg. 18, Vs tiro 18. Ante un tiro elige: Parada 3/8, Puños 5/8.

### Hamburgo (Copa Japón, ronda 3)

Táctica Brasil, defensa Normal.

| Jugador | Pos. | Reg | Pas | Tir | Seg | Blo | Cor | Raso | Alto | Técnicas |
|---|---|---|---|---|---|---|---|---|---|---|
| **Metza** (nº 6) | MF | 32 | 21 | 17 | 20 | 15 | 21 | 29/17/26/18/17 | 29/17/26/18/17 | Pase liftado 36 |
| **Kapelman** (nº 7) | FW | 27 | 27 | 17 | 18 | 15 | 17 | 29/18/26/18/17 | 29/18/26/18/17 | Tiro serpiente 26 |
| **Kaltz** (nº 10) | MF | 29 | 27 | 17 | 23 | 15 | 28 | 29/17/26/18/17 | 29/17/26/18/17 | Regate erizo 39 |
| Nº 2, 3, 4, 5 | DF | 23 | 20 | 14 | 17 | 14 | 17 | 23/15/20/15/16 | 23/15/20/15/16 |  |
| Nº 8 | MF | 23 | 20 | 14 | 17 | 14 | 17 | 23/15/20/15/16 | 23/15/20/15/16 |  |
| Nº 9, 11 | FW | 23 | 20 | 14 | 17 | 14 | 17 | 23/15/20/15/16 | 23/15/20/15/16 |  |

Portero **Benji**: Parada 47, Puños 47, Vs reg. 27, Vs tiro 27. Ante un tiro elige: Parada 3/8, Puños 5/8.

### Japón (Copa Japón, final)

Táctica 4:4:2, defensa Normal.

| Jugador | Pos. | Reg | Pas | Tir | Seg | Blo | Cor | Raso | Alto | Técnicas |
|---|---|---|---|---|---|---|---|---|---|---|
| **Yuma** (nº 2) | DF | 29 | 22 | 15 | 14 | 16 | 14 | 26/18/22/18/21 | 26/19/23/20/22 | Combo Winters 25, Regate bruto 41, Bloqueo fuerte 32, Segada fuerte 27 |
| **Peterson** (nº 3) | DF | 29 | 23 | 15 | 17 | 14 | 16 | 27/18/22/18/20 | 27/18/22/18/20 | Tiro de navaja 24, Pase navaja 47, Segada navaja 37 |
| **Bruce** (nº 4) | DF | 25 | 22 | 14 | 19 | 16 | 16 | 24/16/20/17/19 | 24/16/20/17/19 | Bloqueo facial 241 |
| **Callaham** (nº 5) | DF | 38 | 26 | 14 | 23 | 17 | 22 | 32/20/29/19/21 | 33/20/29/19/21 | Tiro del águila 29, Chilena 23 |
| **Winters** (nº 6) | MF | 35 | 24 | 15 | 16 | 13 | 16 | 29/17/25/16/14 | 29/17/25/16/14 | Chilena 24 |
| **James** (nº 7) | FW | 30 | 23 | 14 | 12 | 10 | 12 | 28/16/24/14/16 | 28/16/24/14/16 | Tiro combinado 38, Atq. Géminis 37 |
| **Jason** (nº 8) | MF | 30 | 23 | 14 | 12 | 10 | 12 | 28/16/24/14/16 | 28/16/24/14/16 | Tiro combinado 38, Atq. Géminis 37, Segada aérea 31, Corte aéreo 35 |
| **Lenders** (nº 9) | FW | 31 | 25 | 19 | 18 | 19 | 16 | 30/24/28/21/23 | 30/24/28/21/23 | Tiro del Tigre 34, Neo Tigre 48, Chilena 30, Regate bruto 44, Segada Tigre 41 |
| **Tom** (nº 10) | MF | 48 | 39 | 18 | 24 | 17 | 24 | 34/22/35/19/21 | 34/22/35/19/21 | Chilena 29, Volea salto 36 |
| **Everett** (nº 11) | FW | 29 | 22 | 16 | 16 | 13 | 16 | 26/20/22/14/16 | 26/20/22/14/16 | Tiro del halcón 25, Volea halcón 29 |

Portero **Warner**: Parada 20, Puños 28, Vs reg. 24, Vs tiro 24. Ante un tiro elige: Puños 4/8, Salto tri. 4/8.

En la segunda parte entra **Julian** como nº 11:

| Jugador | Pos. | Reg | Pas | Tir | Seg | Blo | Cor | Raso | Alto | Técnicas |
|---|---|---|---|---|---|---|---|---|---|---|
| **Julian** (nº 11) | FW | 48 | 39 | 18 | 28 | 15 | 30 | 34/22/37/23/17 | 34/22/37/23/17 | Hiperchilena 36 |

### Siria (Mundial: Asia, ronda 1)

Táctica Brasil, defensa Contra.

| Jugador | Pos. | Reg | Pas | Tir | Seg | Blo | Cor | Raso | Alto | Técnicas |
|---|---|---|---|---|---|---|---|---|---|---|
| Nº 2, 3, 4, 5 | DF | 37 | 32 | 41 | 17 | 17 | 22 | 32/43/26/21/22 | 32/43/26/21/22 |  |
| Nº 6, 8, 10 | MF | 37 | 32 | 41 | 17 | 17 | 22 | 32/43/26/21/22 | 32/43/26/21/22 |  |
| Nº 7, 9, 11 | FW | 40 | 35 | 43 | 17 | 17 | 22 | 32/45/26/21/22 | 32/45/26/21/22 |  |

Portero sin nombre: Parada 30, Puños 30, Vs reg. 24, Vs tiro 24. Ante un tiro elige: Parada 3/8, Puños 5/8.

### China (Mundial: Asia, ronda 2)

Táctica 4:4:2, defensa Normal.

| Jugador | Pos. | Reg | Pas | Tir | Seg | Blo | Cor | Raso | Alto | Técnicas |
|---|---|---|---|---|---|---|---|---|---|---|
| **Li Bankun** (nº 9) | FW | 44 | 41 | 51 | 21 | 21 | 26 | 36/53/29/24/24 | 36/48/29/24/24 | Pat. dragón 82 |
| **Li Hanne** (nº 11) | FW | 44 | 41 | 51 | 21 | 21 | 26 | 36/53/29/24/24 | 36/48/29/24/24 | Pat. dragón 82 |
| Nº 2, 3, 4, 5 | DF | 39 | 34 | 45 | 18 | 18 | 23 | 34/48/28/22/23 | 34/48/28/22/23 |  |
| Nº 6, 8, 10 | MF | 41 | 36 | 48 | 18 | 18 | 23 | 34/51/28/22/23 | 34/51/28/22/23 |  |
| Nº 7 | FW | 41 | 36 | 48 | 18 | 18 | 23 | 34/51/28/22/23 | 34/51/28/22/23 |  |

Portero sin nombre: Parada 40, Puños 40, Vs reg. 27, Vs tiro 27. Ante un tiro elige: Parada 3/8, Puños 5/8.

### Irán (Mundial: Asia, ronda 3)

Táctica 4:3:3, defensa Normal.

| Jugador | Pos. | Reg | Pas | Tir | Seg | Blo | Cor | Raso | Alto | Técnicas |
|---|---|---|---|---|---|---|---|---|---|---|
| Nº 2, 3, 4, 5 | DF | 43 | 36 | 53 | 21 | 26 | 24 | 37/56/29/38/30 | 37/56/29/38/30 |  |
| Nº 6, 8, 10 | MF | 45 | 38 | 56 | 21 | 26 | 24 | 37/59/29/38/30 | 37/59/29/38/30 |  |
| Nº 7, 9, 11 | FW | 45 | 38 | 56 | 21 | 26 | 24 | 37/59/29/38/30 | 37/59/29/38/30 |  |

Portero sin nombre: Parada 45, Puños 45, Vs reg. 27, Vs tiro 27. Ante un tiro elige: Parada 3/8, Puños 5/8.

### Corea Norte (Mundial: Asia, ronda 4)

Táctica 3:5:2, defensa Normal.

| Jugador | Pos. | Reg | Pas | Tir | Seg | Blo | Cor | Raso | Alto | Técnicas |
|---|---|---|---|---|---|---|---|---|---|---|
| Nº 2, 3, 4, 5 | DF | 45 | 38 | 56 | 21 | 21 | 26 | 42/63/35/28/29 | 38/59/31/25/26 |  |
| Nº 6, 8, 10 | MF | 48 | 40 | 59 | 21 | 21 | 26 | 42/66/35/28/29 | 38/63/31/25/26 |  |
| Nº 7, 9, 11 | FW | 48 | 40 | 59 | 21 | 21 | 26 | 42/66/35/28/29 | 38/63/31/25/26 |  |

Portero sin nombre: Parada 51, Puños 51, Vs reg. 27, Vs tiro 27. Ante un tiro elige: Parada 3/8, Puños 5/8.

### Arabia S. (Mundial: Asia, ronda 5)

Táctica Brasil, defensa Presión.

| Jugador | Pos. | Reg | Pas | Tir | Seg | Blo | Cor | Raso | Alto | Técnicas |
|---|---|---|---|---|---|---|---|---|---|---|
| Nº 2, 3, 4, 5 | DF | 48 | 40 | 58 | 22 | 22 | 27 | 40/61/33/26/27 | 42/65/35/28/29 |  |
| Nº 6, 8, 10 | MF | 51 | 42 | 61 | 22 | 22 | 27 | 40/65/33/26/27 | 42/68/35/28/29 |  |
| Nº 7, 9, 11 | FW | 51 | 42 | 61 | 22 | 22 | 27 | 40/65/33/26/27 | 42/68/35/28/29 |  |

Portero sin nombre: Parada 61, Puños 61, Vs reg. 29, Vs tiro 29. Ante un tiro elige: Parada 3/8, Puños 5/8.

### Corea Sur (Mundial: Asia, final)

Táctica 4:3:3, defensa Normal.

| Jugador | Pos. | Reg | Pas | Tir | Seg | Blo | Cor | Raso | Alto | Técnicas |
|---|---|---|---|---|---|---|---|---|---|---|
| **Sha** (nº 9) | FW | 55 | 53 | 56 | 21 | 22 | 27 | 40/42/33/26/27 | 40/58/33/26/27 | Tiro gemelo 94, Regate bruto 78 |
| **Kim** (nº 10) | MF | 61 | 53 | 56 | 21 | 22 | 27 | 40/42/33/26/27 | 40/58/33/26/27 | Tiro gemelo 94 |
| Nº 2, 3, 4, 5 | DF | 52 | 48 | 51 | 18 | 22 | 27 | 40/53/33/26/27 | 40/53/33/26/27 |  |
| Nº 6, 8 | MF | 55 | 51 | 53 | 18 | 22 | 27 | 40/56/33/26/27 | 40/56/33/26/27 |  |
| Nº 7, 11 | FW | 55 | 51 | 53 | 18 | 22 | 27 | 40/56/33/26/27 | 40/56/33/26/27 |  |

Portero sin nombre: Parada 58, Puños 58, Vs reg. 29, Vs tiro 29. Ante un tiro elige: Parada 3/8, Puños 5/8.

### Vasco (Mundial: liguilla, gira)

Táctica Brasil, defensa Contra.

| Jugador | Pos. | Reg | Pas | Tir | Seg | Blo | Cor | Raso | Alto | Técnicas |
|---|---|---|---|---|---|---|---|---|---|---|
| Nº 2, 3, 4, 5 | DF | 37 | 32 | 44 | 17 | 17 | 22 | 32/47/26/21/22 | 32/47/26/21/22 |  |
| Nº 6, 8, 10 | MF | 37 | 32 | 44 | 17 | 17 | 22 | 32/47/26/21/22 | 32/47/26/21/22 |  |
| Nº 7, 9, 11 | FW | 37 | 32 | 44 | 17 | 17 | 22 | 32/47/26/21/22 | 32/47/26/21/22 |  |

Portero sin nombre: Parada 32, Puños 32, Vs reg. 18, Vs tiro 18. Ante un tiro elige: Parada 3/8, Puños 5/8.

### Polonia (Mundial: liguilla, ronda 1)

Táctica 4:4:2, defensa Contra.

| Jugador | Pos. | Reg | Pas | Tir | Seg | Blo | Cor | Raso | Alto | Técnicas |
|---|---|---|---|---|---|---|---|---|---|---|
| **Macher** (nº 11) | FW | 55 | 55 | 80 | 21 | 24 | 31 | 42/84/35/28/36 | 42/84/35/28/36 |  |
| Nº 2, 3, 4, 5 | DF | 48 | 48 | 42 | 20 | 23 | 29 | 42/44/35/28/32 | 42/44/35/28/32 |  |
| Nº 6, 8, 10 | MF | 51 | 51 | 44 | 20 | 23 | 29 | 42/47/35/28/32 | 42/47/35/28/32 |  |
| Nº 7, 9 | FW | 51 | 51 | 44 | 20 | 23 | 29 | 42/47/35/28/32 | 42/47/35/28/32 |  |

Portero **Jaitch**: Parada 52, Puños 65, Vs reg. 38, Vs tiro 38, P. rodando 108. Ante un tiro elige: Parada 8/8.

### Inglaterra (Mundial: liguilla, ronda 2)

Táctica 4:3:3, defensa Normal.

| Jugador | Pos. | Reg | Pas | Tir | Seg | Blo | Cor | Raso | Alto | Técnicas |
|---|---|---|---|---|---|---|---|---|---|---|
| **Montgomery** (nº 4) | DF | 55 | 65 | 87 | 21 | 48 | 30 | 44/92/37/41/34 | 47/99/39/43/36 |  |
| **Lorimar** (nº 9) | FW | 58 | 65 | 92 | 21 | 24 | 30 | 44/97/37/29/34 | 49/105/39/31/36 |  |
| Nº 2, 3, 5 | DF | 52 | 61 | 47 | 21 | 24 | 30 | 44/49/37/29/34 | 47/55/39/31/36 |  |
| Nº 6, 8, 10 | MF | 55 | 65 | 49 | 21 | 24 | 30 | 44/52/37/29/34 | 47/58/39/31/36 |  |
| Nº 7, 11 | FW | 55 | 65 | 49 | 21 | 24 | 30 | 44/52/37/29/34 | 47/58/39/31/36 |  |

Portero sin nombre: Parada 55, Puños 68, Vs reg. 40, Vs tiro 40. Ante un tiro elige: Parada 3/8, Puños 5/8.

### URSS (Mundial: liguilla, ronda 3)

Táctica 3:5:2, defensa Presión.

| Jugador | Pos. | Reg | Pas | Tir | Seg | Blo | Cor | Raso | Alto | Técnicas |
|---|---|---|---|---|---|---|---|---|---|---|
| **Belaev** (nº 9) | FW | 68 | 72 | 84 | 22 | 26 | 33 | 49/89/41/33/38 | 49/89/41/33/38 |  |
| Nº 2, 3, 4, 5 | DF | 61 | 68 | 55 | 23 | 27 | 34 | 49/58/41/33/38 | 49/58/41/33/38 |  |
| Nº 6, 8, 10 | MF | 68 | 76 | 61 | 23 | 27 | 34 | 49/65/41/33/38 | 49/65/41/33/38 |  |
| Nº 7, 11 | FW | 68 | 76 | 61 | 23 | 27 | 34 | 49/65/41/33/38 | 49/65/41/33/38 |  |

Portero **Rashin**: Parada 59, Puños 74, Vs reg. 48, Vs tiro 48, P. doble 126. Ante un tiro elige: Parada 8/8.

### Francia (Mundial: liguilla, ronda 4)

Táctica 4:4:2, defensa Presión.

| Jugador | Pos. | Reg | Pas | Tir | Seg | Blo | Cor | Raso | Alto | Técnicas |
|---|---|---|---|---|---|---|---|---|---|---|
| **Napoleón** (nº 9) | FW | 49 | 105 | 65 | 32 | 30 | 40 | 52/65/43/35/40 | 52/65/43/35/42 | Cañonazo 97, Cañón oblicuo 157, Regate bruto 70, Atq. Eiffel 170 |
| **Pierre** (nº 10) | MF | 84 | 111 | 65 | 34 | 42 | 51 | 52/66/43/35/40 | 52/66/43/35/42 | Tiro Deslizante 94, Cañón oblicuo 157, Atq. Eiffel 179 |
| Nº 2, 3, 4, 5 | DF | 65 | 94 | 52 | 24 | 29 | 34 | 52/55/43/35/40 | 52/55/43/35/42 |  |
| Nº 6, 8 | MF | 68 | 99 | 55 | 24 | 29 | 34 | 52/58/43/35/40 | 52/58/43/35/42 |  |
| Nº 7, 11 | FW | 68 | 99 | 55 | 24 | 29 | 34 | 52/58/43/35/40 | 52/58/43/35/42 |  |

Portero sin nombre: Parada 58, Puños 72, Vs reg. 51, Vs tiro 51. Ante un tiro elige: Parada 2/8, Puños 6/8.

### México (Mundial: final, ronda 1)

Táctica 4:3:3, defensa Contra.

| Jugador | Pos. | Reg | Pas | Tir | Seg | Blo | Cor | Raso | Alto | Técnicas |
|---|---|---|---|---|---|---|---|---|---|---|
| **Espanha** (nº 10) | MF | 105 | 123 | 87 | 29 | 34 | 40 | 55/99/45/37/42 | 55/99/45/37/42 |  |
| Nº 2, 3, 4, 5 | DF | 84 | 99 | 65 | 27 | 32 | 38 | 55/68/45/37/42 | 55/68/45/37/42 |  |
| Nº 6, 8 | MF | 89 | 105 | 68 | 27 | 32 | 38 | 55/72/45/37/42 | 55/72/45/37/42 |  |
| Nº 7, 9, 11 | FW | 89 | 105 | 68 | 27 | 32 | 38 | 55/72/45/37/42 | 55/72/45/37/42 |  |

Portero sin nombre: Parada 59, Puños 78, Vs reg. 51, Vs tiro 51. Ante un tiro elige: Parada 2/8, Puños 6/8.

### Italia (Mundial: final, ronda 2)

Táctica 4:4:2, defensa Contra.

| Jugador | Pos. | Reg | Pas | Tir | Seg | Blo | Cor | Raso | Alto | Técnicas |
|---|---|---|---|---|---|---|---|---|---|---|
| **Lampion** (nº 9) | FW | 80 | 89 | 68 | 36 | 44 | 32 | 65/72/70/43/49 | 68/66/74/45/52 | Cab. cohete 97 |
| Nº 2, 3, 4, 5 | DF | 68 | 78 | 58 | 32 | 40 | 27 | 58/61/63/39/44 | 61/65/66/41/47 |  |
| Nº 6, 8, 10 | MF | 72 | 82 | 61 | 32 | 40 | 27 | 58/65/63/39/44 | 61/68/66/41/47 |  |
| Nº 7, 11 | FW | 72 | 82 | 61 | 32 | 40 | 27 | 58/65/63/39/44 | 61/68/66/41/47 |  |

Portero **Hernández**: Parada 94, Puños 123, Vs reg. 78, Vs tiro 78. Ante un tiro elige: Puños 8/8.

### Holanda (Mundial: final, ronda 3)

Táctica 4:3:3, defensa Presión.

| Jugador | Pos. | Reg | Pas | Tir | Seg | Blo | Cor | Raso | Alto | Técnicas |
|---|---|---|---|---|---|---|---|---|---|---|
| **Libuta** (nº 4) | DF | 84 | 94 | 97 | 39 | 72 | 42 | 68/72/74/59/52 | 80/97/87/53/61 | Regate bruto 120, Bloqueo fuerte 141, Segada fuerte 76 |
| **Islas** (nº 9) | FW | 94 | 105 | 108 | 49 | 44 | 61 | 61/99/66/41/47 | 61/68/66/41/47 | Chilena 170, Regate veloz 126 |
| Nº 2, 3, 5 | DF | 78 | 87 | 61 | 34 | 34 | 36 | 61/65/66/41/47 | 61/65/66/41/47 |  |
| Nº 6, 8, 10 | MF | 82 | 89 | 65 | 34 | 34 | 36 | 61/68/66/41/47 | 61/68/66/41/47 |  |
| Nº 7, 11 | FW | 82 | 89 | 65 | 34 | 34 | 36 | 61/68/66/41/47 | 61/68/66/41/47 |  |

Portero sin nombre: Parada 72, Puños 94, Vs reg. 59, Vs tiro 59. Ante un tiro elige: Parada 2/8, Puños 6/8.

### Argentina (Mundial: final, ronda 4)

Táctica 3:5:2, defensa Normal.

| Jugador | Pos. | Reg | Pas | Tir | Seg | Blo | Cor | Raso | Alto | Técnicas |
|---|---|---|---|---|---|---|---|---|---|---|
| **Galván** (nº 4) | DF | 89 | 99 | 84 | 31 | 82 | 44 | 72/84/78/63/55 | 72/84/78/63/55 | Regate bruto 126, Bloqueo fuerte 161, Segada fuerte 61 |
| **Babington** (nº 8) | MF | 89 | 111 | 82 | 36 | 36 | 36 | 65/89/70/43/49 | 65/89/70/43/49 |  |
| **Satrústegui** (nº 9) | FW | 84 | 94 | 114 | 34 | 34 | 36 | 65/105/70/43/49 | 68/80/74/45/52 | Tiro dinamita 179 |
| **Diaz** (nº 10) | MF | 137 | 111 | 72 | 55 | 47 | 65 | 65/84/70/43/49 | 65/76/70/43/49 | Tiro con efecto 126, Chilena 114, Tiro voltereta 114, Pareja oro 217 |
| **Pascal** (nº 11) | FW | 94 | 105 | 82 | 36 | 36 | 36 | 65/92/70/43/49 | 65/92/70/43/49 | Pareja oro 213 |
| Nº 2, 3, 5 | DF | 78 | 87 | 66 | 34 | 34 | 32 | 61/70/66/41/47 | 61/70/66/41/47 |  |
| Nº 6 | MF | 78 | 87 | 66 | 34 | 34 | 32 | 61/70/66/41/47 | 61/70/66/41/47 |  |
| Nº 7 | FW | 78 | 87 | 66 | 34 | 34 | 32 | 61/70/66/41/47 | 61/70/66/41/47 |  |

Portero sin nombre: Parada 72, Puños 94, Vs reg. 63, Vs tiro 63. Ante un tiro elige: Parada 2/8, Puños 6/8.

Si Diaz decide irse solo (ver [Cómo juega la máquina](#cómo-juega-la-máquina)), los diez jugadores de campo pasan a esta fila hasta que tu equipo tiene el balón en campo argentino:

| Jugador | Pos. | Reg | Pas | Tir | Seg | Blo | Cor | Raso | Alto | Técnicas |
|---|---|---|---|---|---|---|---|---|---|---|
| Todos | - | 37 | 31 | 17 | 20 | 20 | 20 | 26/18/21/17/17 | 26/18/21/17/17 |  |

### Alemania (Mundial: final, ronda 5)

Táctica 3:5:2, defensa Normal.

| Jugador | Pos. | Reg | Pas | Tir | Seg | Blo | Cor | Raso | Alto | Técnicas |
|---|---|---|---|---|---|---|---|---|---|---|
| **Metza** (nº 5) | DF | 97 | 89 | 84 | 40 | 40 | 40 | 72/89/78/48/55 | 72/89/78/48/55 | Pase liftado 153 |
| **Kapelman** (nº 7) | FW | 94 | 105 | 89 | 36 | 36 | 32 | 61/99/66/41/47 | 61/99/66/41/47 | Tiro serpiente 130 |
| **Kaltz** (nº 8) | MF | 80 | 111 | 89 | 40 | 40 | 55 | 72/97/78/48/55 | 72/97/78/48/55 | Regate erizo 108 |
| **Margus** (nº 9) | FW | 82 | 97 | 80 | 36 | 36 | 32 | 61/82/66/41/47 | 68/92/74/45/52 |  |
| **Schester** (nº 10) | MF | 105 | 99 | 87 | 40 | 40 | 40 | 72/92/78/48/55 | 72/92/78/48/55 |  |
| **Schneider** (nº 11) | FW | 137 | 111 | 80 | 58 | 49 | 42 | 68/108/74/45/52 | 68/84/74/45/52 | Chilena 126, Tiro de fuego 141 |
| Nº 2, 3, 4 | DF | 82 | 92 | 76 | 36 | 36 | 32 | 61/80/66/41/47 | 61/80/66/41/47 |  |
| Nº 6 | MF | 82 | 92 | 76 | 36 | 36 | 32 | 61/80/66/41/47 | 61/80/66/41/47 |  |

Portero **Bauer**: Parada 105, Puños 130, Vs reg. 102, Vs tiro 102. Ante un tiro elige: Puños 8/8.

### Brasil (Mundial: final, final)

Táctica Brasil, defensa Normal.

| Jugador | Pos. | Reg | Pas | Tir | Seg | Blo | Cor | Raso | Alto | Técnicas |
|---|---|---|---|---|---|---|---|---|---|---|
| **Getulio** (nº 2) | DF | 111 | 97 | 53 | 45 | 41 | 44 | 70/99/76/47/53 | 70/99/76/47/53 | Tiro con efecto 94 |
| **Doutor** (nº 3) | DF | 97 | 97 | 84 | 41 | 41 | 42 | 74/89/80/49/56 | 70/84/76/47/53 |  |
| **Amaral** (nº 4) | DF | 97 | 97 | 84 | 41 | 41 | 42 | 70/84/76/47/53 | 74/89/80/49/56 |  |
| **Dirceu** (nº 5) | DF | 84 | 102 | 92 | 29 | 29 | 40 | 70/94/76/47/53 | 78/92/84/52/59 | Cabeza cañón 145, Bloqueo fuerte 56, Segada fuerte 56 |
| **Santamaria** (nº 6) | MF | 117 | 102 | 87 | 48 | 39 | 42 | 66/99/72/44/51 | 66/99/72/44/51 | Tiro banana 145 |
| **Zagallo** (nº 7) | FW | 84 | 111 | 80 | 39 | 39 | 36 | 66/99/72/44/51 | 66/99/72/44/51 | Doble anguila 137, Regate bruto 120 |
| **Toninho** (nº 8) | MF | 114 | 94 | 52 | 43 | 39 | 35 | 66/94/72/44/51 | 66/94/72/44/51 | Tiro con efecto 92 |
| **Carlos** (nº 9) | FW | 89 | 111 | 82 | 63 | 53 | 47 | 74/108/80/49/56 | 74/87/80/49/56 | Tiro espejismo 149, Chilena 130, Regate doble 145 |
| **Liberio** (nº 10) | MF | 114 | 94 | 84 | 43 | 39 | 37 | 66/94/72/44/51 | 66/94/72/44/51 | Tiro banana 141 |
| **Nei** (nº 11) | FW | 89 | 94 | 84 | 43 | 39 | 37 | 66/97/72/44/51 | 66/97/72/44/51 | Tiro propulsado 141, F. fantasma 123 |

Portero **Gertise**: Parada 76, Puños 153, Vs reg. 126, Vs tiro 126, P. giratoria 195. Ante un tiro elige: Parada 8/8.

En la segunda parte entra **Coimbra** como nº 10, en lugar de Liberio:

| Jugador | Pos. | Reg | Pas | Tir | Seg | Blo | Cor | Raso | Alto | Técnicas |
|---|---|---|---|---|---|---|---|---|---|---|
| **Coimbra** (nº 10) | MF | 198 | 111 | 94 | 68 | 55 | 47 | 76/123/82/51/58 | 76/97/82/51/58 | Chilena 149, Tiro Mach 186 |

### Brasil (Mundial: final, repetición)

Táctica Brasil, defensa Normal.

| Jugador | Pos. | Reg | Pas | Tir | Seg | Blo | Cor | Raso | Alto | Técnicas |
|---|---|---|---|---|---|---|---|---|---|---|
| **Getulio** (nº 2) | DF | 111 | 97 | 53 | 45 | 41 | 44 | 70/99/76/47/53 | 70/99/76/47/53 | Tiro con efecto 94 |
| **Doutor** (nº 3) | DF | 97 | 97 | 84 | 41 | 41 | 42 | 74/89/80/49/56 | 70/84/76/47/53 |  |
| **Amaral** (nº 4) | DF | 97 | 97 | 84 | 41 | 41 | 42 | 70/84/76/47/53 | 74/89/80/49/56 |  |
| **Dirceu** (nº 5) | DF | 84 | 102 | 92 | 29 | 29 | 40 | 70/94/76/47/53 | 78/92/84/52/59 | Cabeza cañón 145, Bloqueo fuerte 56, Segada fuerte 56 |
| **Santamaria** (nº 6) | MF | 117 | 102 | 87 | 48 | 39 | 42 | 66/99/72/44/51 | 66/99/72/44/51 | Tiro banana 145 |
| **Zagallo** (nº 7) | FW | 84 | 111 | 80 | 39 | 39 | 36 | 66/99/72/44/51 | 66/99/72/44/51 | Doble anguila 137, Regate bruto 120 |
| **Toninho** (nº 8) | MF | 114 | 94 | 52 | 43 | 39 | 35 | 66/94/72/44/51 | 66/94/72/44/51 | Tiro con efecto 92 |
| **Carlos** (nº 9) | FW | 89 | 111 | 82 | 63 | 53 | 47 | 74/108/80/49/56 | 74/87/80/49/56 | Tiro espejismo 149, Chilena 130, Regate doble 145 |
| **Coimbra** (nº 10) | MF | 198 | 111 | 94 | 68 | 55 | 47 | 76/123/82/51/58 | 76/97/82/51/58 | Chilena 149, Tiro Mach 186 |
| **Nei** (nº 11) | FW | 89 | 94 | 84 | 43 | 39 | 37 | 66/97/72/44/51 | 66/97/72/44/51 | Tiro propulsado 141, F. fantasma 123 |

Portero **Gertise**: Parada 76, Puños 153, Vs reg. 126, Vs tiro 126, P. giratoria 195. Ante un tiro elige: Parada 8/8.


## Cómo juega la máquina

Cada jugador rival tiene perfiles en su ficha [b28 `$9662`]. Cada vez que la pelota cambia de casilla, elige al azar 1 de 8
reacciones de la tabla de su perfil para esa zona [b28 `$8B0B`]. No mira el marcador, el reloj ni la fase: no hay ayudas
ni castigos por ir ganando o perdiendo [búsqueda de `$0028`, `$0029` en los bancos del partido].

### Ataque

Reparto, en octavos, para los jugadores con nombre [b29 `$B12E`, b28 `$875D`]. El tiro puede ser normal o su primera
técnica de la lista.

| Rivales | Delante de tu portería | Centro del campo | Su propio campo |
|---|---|---|---|
| Getulio (Flamengo), Kapelman (Hamburgo), Lenders (Japón), Kapelman (Alemania) | tiro 8 | tiro 8 | tiro 8 |
| Carlos (Flamengo), Victorino, Kaltz (Alemania), Carlos (Brasil) | tiro 7, pase 1 | tiro 7, pase 1 | tiro 7, pase 1 |
| Jason (Akita), James (Akita), Mellow, Bruce, Winters (Japón), James (Japón), Jason (Japón), Tom, Everett, Babington, Metza (Alemania), Dirceu (Brasil) | tiro 7, pase 1 | tiro 6, pase 2 | tiro 7, pase 1 |
| Santamaria (Flamengo), Lorimar, Belaev, Libuta, Santamaria (Brasil) | tiro 6, regate 1, pase 1 | tiro 5, regate 1, pase 2 | tiro 6, regate 1, pase 1 |
| Satrústegui (Corinthians), Dirceu (Santos), Lampion (Roma), Li Bankun, Li Hanne, Lampion (Italia), Satrústegui (Argentina), Schneider | tiro 5, regate 2, pase 1 | regate 6, pase 2 | regate 4, pase 3, uno-dos 1 |
| Nei (Palmeiras), Nei (Brasil) | tiro 5, regate 2, pase 1 | regate 5, pase 2, uno-dos 1 | regate 4, pase 3, uno-dos 1 |
| Yuma (Japón), Peterson (Japón), Callaham (Japón), Getulio (Brasil), Toninho (Brasil) | tiro 5, regate 2, pase 1 | regate 5, pase 3 | regate 3, pase 4, uno-dos 1 |
| Islas | tiro 5, regate 2, pase 1 | tiro 1, regate 5, pase 2 | regate 4, pase 3, uno-dos 1 |
| Liberio (Corinthians), Toninho (Palmeiras), Bright, Metza (Hamburgo), Margus | tiro 4, regate 3, pase 1 | regate 4, pase 3, uno-dos 1 | regate 3, pase 4, uno-dos 1 |
| Macher, Napoleón, Pierre, Espanha, Pascal | tiro 4, regate 2, pase 2 | tiro 4, regate 2, pase 2 | tiro 4, regate 2, pase 2 |
| Diaz | tiro 4, regate 3, pase 1 | regate 2, pase 3, irse solo 3 | regate 2, pase 3, uno-dos 1, irse solo 2 |
| Coimbra | tiro 4, regate 4 | regate 5, pase 2, uno-dos 1 | regate 4, pase 3, uno-dos 1 |
| Da Silva (Gremio), Winters (Kunimi), Da Silva (Uruguay) | tiro 3, regate 2, pase 3 | regate 2, pase 5, uno-dos 1 | regate 1, pase 6, uno-dos 1 |
| Zagallo (Santos), Montgomery, Zagallo (Brasil) | tiro 3, regate 4, pase 1 | regate 6, pase 1, uno-dos 1 | regate 5, pase 2, uno-dos 1 |
| Callaham (Flynet) | tiro 3, regate 5 | regate 7, pase 1 | regate 5, pase 2, uno-dos 1 |
| Lenders (Tojú) | tiro 3, regate 5 | regate 6, pase 2 | regate 5, pase 2, uno-dos 1 |
| Kaltz (Hamburgo), Sha, Kim | tiro 3, regate 3, pase 2 | regate 3, pase 3, uno-dos 2 | regate 2, pase 5, uno-dos 1 |
| Yuma (Kunimi), Peterson (Tatsunami) | regate 7, pase 1 | regate 7, pase 1 | regate 7, pase 1 |
| Galván, Schester, Doutor, Amaral, Liberio (Brasil) | regate 8 | regate 8 | regate 8 |

**Pase** [b28 `$8933`]: cada jugador tiene una fila con 8 objetivos y una regla: si el objetivo se queda detrás, busca a un
delantero, a otro al azar, o regatea.

**En el área** (balón raso o alto): el reparto cambia y las opciones son Tiro, Dejar, Pase y Control, o Control, Despeje,
Pase y el otro Despeje [b28 `$88DA`, `$88FD`].

### Defensa

Reparto, en octavos, para los jugadores con nombre [b29 `$B8AE`, b28 `$863F`], con su primera técnica de la lista:

| Rivales | En su área | Centro del campo | En tu campo |
|---|---|---|---|
| Sha, Kim | Segada 8 | Segada 8 | Segada 8 |
| Yuma (Kunimi), Montgomery, Libuta, Galván, Dirceu (Brasil) | Segada 6, Bloqueo 2 | Segada 5, Corte 3 | Segada 6, Corte 2 |
| Bruce | Segada 6, Bloqueo 2 | Segada 7, Bloqueo 1 | Segada 7, Bloqueo 1 |
| Dirceu (Santos), Santamaria (Flamengo), Winters (Kunimi), Jason (Akita), James (Akita), Callaham (Flynet), Mellow, Bright, Lampion (Roma), Da Silva (Uruguay), Victorino, Metza (Hamburgo), Kapelman (Hamburgo), Kaltz (Hamburgo), Callaham (Japón), Winters (Japón), James (Japón), Jason (Japón), Tom, Everett, Macher, Lorimar, Belaev, Napoleón, Pierre, Espanha, Lampion (Italia), Islas, Babington, Diaz, Pascal, Metza (Alemania), Kapelman (Alemania), Kaltz (Alemania), Margus, Schester, Schneider, Getulio (Brasil), Doutor, Amaral, Santamaria (Brasil), Zagallo (Brasil), Toninho (Brasil), Carlos (Brasil), Liberio (Brasil), Nei (Brasil), Coimbra | Segada 4, Bloqueo 4 | Segada 4, Corte 3, Bloqueo 1 | Segada 5, Corte 3 |
| Yuma (Japón) | Segada 4, Bloqueo 4 | Segada 6, Bloqueo 2 | Segada 8 |
| Satrústegui (Corinthians), Liberio (Corinthians), Da Silva (Gremio), Toninho (Palmeiras), Nei (Palmeiras), Zagallo (Santos), Getulio (Flamengo), Carlos (Flamengo), Li Bankun, Li Hanne, Satrústegui (Argentina) | Segada 1, Corte 5, Bloqueo 2 | Segada 1, Corte 6, Bloqueo 1 | Segada 1, Corte 6, Bloqueo 1 |
| Peterson (Tatsunami), Lenders (Tojú), Peterson (Japón), Lenders (Japón) | Segada 1, Corte 6, Bloqueo 1 | Segada 1, Corte 6, Bloqueo 1 | Corte 7, Bloqueo 1 |

Los jugadores sin nombre usan sus propios perfiles. Mirar la tabla ayuda: si un rival casi siempre hace Corte, regatea;
si casi siempre hace Segada, pasa.

En el aire, los defensores eligen entre Apoyo, Despeje o Disputa y Corte, según el perfil.

### Portero

[b28 `$85B5`, b29 `$BA2E`.] Cada portero tiene tres listas de 8: para un tiro (la que da cada tabla de rivales), para un
balón al área (Salir o Esperar) y para una salida (Para reg. o Para tiro). Jaitch, Rashin y Gertise hacen siempre Parada,
con su técnica.

### Diaz

Diaz es el único jugador con una reacción especial [b28 `$8860`]: en el centro del campo o en su campo (3 y 2 de cada 8
reacciones), puede irse solo. Entonces **todo el equipo argentino**, él incluido, pasa a la fila que da la tabla de
Argentina, mucho más floja, y su Defensa cambia a Presión. Dura hasta que tu equipo tiene el balón en campo argentino [b31
`$E1FD`, b26 `$904E`]. El código tiene otra reacción parecida para el nº 10 (fila `$C9`, Regate 189), pero ningún perfil
la activa.

## Penaltis

[b26 `$9509`.] El tirador elige lado (izquierda, centro o derecha) y el portero también. Nadie paga Vigor. El tirador usa Tiro
y el portero Puños (+11); R = 192 × A / D + B, y 3 % de crítico.

- **Mismo lado y R menor de 200:** parado, balón suelto.
- **Lado izquierdo o derecho:** 31 de cada 256 veces se va fuera.
- **Lo demás:** gol. Un tiro al centro nunca se va fuera.

La máquina elige lado al azar, sin mirar lo que haces [b28 `$84FF`].

**Tanda** [b26 `$95E1`]: empieza un equipo al azar. Cinco tiradores cada uno; tú eliges 5 de tus 10 de campo y su orden.
Luego, muerte súbita. Termina cuando la ventaja no se puede remontar.

## Reloj

- Cada parte dura 30:00 en el marcador: 180 unidades de 10 segundos. Contra Tojú, Japón y desde Polonia, 35:00 (210
  unidades). La prórroga son dos partes de 15:00 [b30 `$D183`].
- Una unidad pasa cada 11 fotogramas de juego.
- Los duelos gastan unidades según el resultado y las acciones sin defensores casi nada [b26 `$9095`, `$90DD`].
- Al llegar a 0 hay un descuento acumulado: goles +2, saques de puerta +2, faltas +1 o +4, penaltis +5, y la mitad de las
  veces 12 más [b26 `$9110`, b30 `$D1F3`].
- Con 5:00 por jugar cambia la música.
- **Saque inicial:** contra Fluminense sacas tú; si no, al azar. En la segunda parte saca el otro. Tras un gol saca el que lo
  encaja [b30 `$DB46`].

## Contraseña

Las notas guardan [b1 `$A0CF`, `$A2DD`]:

- La fase.
- La experiencia de los 10 grupos, a cuartos de nivel: al cargarla, sube al final de su cuarto. Por eso una contraseña
  puede regalar unos pocos puntos, nunca quitarlos.
- Si Oliver ya usó su primer Ciclón.
- Si tiene la Chil. efecto.
- Si Julian empieza el partido siguiente sin Vigor.
- Una suma de control de 12 bits. Si falla, se oye un error y no se pierde lo escrito.

No guarda la Táctica ni la Defensa (vuelven a las del equipo), los cambios de posición, las escenas ya vistas ni el Tigre
efecto armado.

Tiene 18 símbolos de 64 (6 bits cada uno). Cada vez que abres NOTAS sale otra contraseña para la misma partida: hay 64 formas,
porque lleva un número al azar [b1 `$A0C0`]. La versión japonesa usa kana con la misma rejilla: cada casilla es igual en las dos
versiones, así que una contraseña japonesa se convierte casilla por casilla.

### Una contraseña por capítulo

Para la versión traducida. En cada una, todos tienen el nivel que espera el juego. La casilla **F** de la rejilla termina
la entrada.

| Inicio | Nivel | Contraseña |
|---|---|---|
| Copa Río | 1 | `():;«»"abcdefghK1*` |
| Campeonato escolar | 9 | `4«Yw8b3A¿f7H*z4s?!` |
| Copa Japón | 17 | `)R*s»1)wc5»Agk!v1L` |
| Mundial: Asia | 22 | `pMp1tRt5x1x9Bmn9pP` |
| Mundial: liguilla (Vasco) | 27 | `7!7a?+?e=/=i(xDB?!` |
| Mundial: final (México) | 32 | `e+nPi/sYn;w3sM1+"z` |
| Final contra Brasil | 41 | `d7+kh?/qm=;ur7;mHP` |
| Repetición de la final | 41 | `k+:tq/"xu;dBy+3=4n` |

## Final y contenido oculto

### Final

Solo hay uno [b0 `$8206`, b19 `$B000`]. Al ganar a Brasil (en la final o en su repetición) sale la escena de victoria y después
el reparto: Carlos, Meon, Bruce, Yuma, Jason, James, Peterson, Julian, Callaham, Everett, Victorino, Kaltz, Pierre, Napoleón, Diaz,
Pascal, Schneider, Coimbra, Tom, Warner, Lenders, Benji y Oliver, y luego el equipo de Tecmo, hasta el autor original, Yoichi
Takahashi. El marcador y las técnicas no cambian nada.

### Escenas ocultas

En cuatro momentos de la historia, el cursor que parpadea espera un botón. Normalmente se sigue con A; **con B + Abajo
pulsados** se abre una escena extra [b0 `$874C`, sub-escenas `$62-$65` del banco 6]:

| Momento | Escena |
|---|---|
| Inicio de la partida, tras «¡En el Sao Paulo FC, Oliver empieza una nueva batalla!» | La llegada de Oliver a Brasil tres años antes, y Roberto avisa de Carlos |
| Copa Río ganada | Mighty Bomb Jack sale al campo |
| Campeonato escolar ganado | Chico Banzai sale corriendo al campo |
| Tras ganar a Alemania | Schneider da a Oliver el teléfono de ayuda de Tecmo. Muestra tus goles de ese partido |

### Pantalla de sonido

**A + B + Start en el título** abre la prueba de sonido [b0 `$80D4`, b2 `$A3D8`]: Arriba y Abajo eligen de 0 a 99, A suena, B para, Start
vuelve al título.

### Sin usar

- Un **selector de fases** de depuración [b2 `$A8FE`]: elige fase y da a cada grupo la experiencia que los autores esperaban ahí. Nada lo
  llama. De esa tabla sale el nivel 41 de la final; solo con victorias se llega a cerca del nivel 19 (*derivado*).
- La escena `$09`, la narración de inicio del Campeonato escolar: ninguna tabla la llama.
- Los dos «Salida» y el «Pase» del portero: salen en la ficha y el partido no los lee.

## Curiosidades

- **Perder da experiencia.** Una derrota da W / 4 a todos y se repite la fase: se puede subir de nivel perdiendo, salvo
  contra los rivales con W = 0.
- **Benji** tiene unas 4 veces más críticos que los demás porteros.
- **Faltas:** a diferencia del primer juego, aquí hay faltas, tiros libres y penaltis en jugada.
