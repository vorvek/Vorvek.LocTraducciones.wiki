# Tecmo Cup - Football Game: mecánicas del juego

> **Aviso: spoilers.** Esta página explica cómo funciona el juego por dentro y revela todo el torneo: los
> rivales, los jugadores que se unen a tu equipo y los tiros especiales.

Volver a la página del parche: [Tecmo Cup - Football Game](Tecmo-Cup-Football-Game).

Los datos salen del código del juego (la ROM española de Tecmo Cup) y se comprobaron en un emulador siempre
que fue posible. Entre corchetes van algunas direcciones del código para quien quiera comprobarlas: «b3
`$FED8`» es la dirección `$FED8` del banco 3. Los nombres son los de esta traducción: Vigor (en inglés
*Guts*), Pase, Regate, Tiro, Segada, Marca y Corte; en los porteros, Parada, Puños y Pase.

El nivel es el que muestra la pantalla del equipo (de 1 a 32).

*Tecmo Cup - Football Game* es *Captain Tsubasa* con otros nombres: el código y las tablas son iguales. La
página [Captain Tsubasa: mecánicas del juego](Captain-Tsubasa-Mecanicas) da los mismos valores con los
nombres de esa versión (Robin es Oliver, Damon es Lenders, Eddie es Warner, Elvis es Julian y Cecil es Tom).

## Contenido

- [Vigor](#vigor)
- [Cómo se decide un duelo](#cómo-se-decide-un-duelo)
- [El campo por casillas](#el-campo-por-casillas)
- [Tiros](#tiros)
- [Experiencia y niveles](#experiencia-y-niveles)
- [Estadísticas de tu equipo](#estadísticas-de-tu-equipo)
- [Tu equipo](#tu-equipo)
- [El torneo](#el-torneo)
- [Equipos rivales](#equipos-rivales)
- [Cómo juega la máquina](#cómo-juega-la-máquina)
- [Tanda de penaltis](#tanda-de-penaltis)
- [Reloj](#reloj)
- [Contraseña](#contraseña)
- [Curiosidades](#curiosidades)

## Vigor

Cada jugador de tu equipo tiene un Vigor máximo de 800 en el nivel 1, que sube hasta 1000 en el nivel 32
(800 + 200 × (nivel − 1) / 31, igual para todos). Al empezar cada partido, todos tienen el Vigor al máximo.

### Coste de cada acción

| Acción | Vigor |
|---|---|
| Disparo, Tiro volea, Cabezazo, Remate de C., Chilena | 80 |
| Tiro Doble | 120 |
| Híper tiro, Tiro Pasión, Tiro Jet, T.Fuerte, Acróbata, C-Acróbata | 200 |
| Griterío | 250 |
| Rugido | 300 |
| Cañonazo | 380 |
| Pase | 30 |
| Combi | 60 |
| Regate con rivales encima | 40 |
| Regate sin nadie cerca | 0 |
| Correr con el balón | 3 por paso |
| Segada | 50 |
| Marca | 30 |
| Corte | 25 |
| Espera | 0 |
| Portero: Parada | 20 |
| Portero: Puños | 40 |
| Portero: Salto (solo Eddie) | 200 |

[Tiros: tabla b0 `$9C29`. Pase, Combi y Regate: b0 `$8FCE-$8FD8`. Defensa y portero: tabla b0 `$9C4D`.]

Moverse sin el balón no cuesta nada.

**Los rivales no gastan Vigor.** Su Vigor está siempre a 0 y el juego no les cobra ninguna acción, así que
pueden usar sus tiros especiales todas las veces que quieran [b0 `$86A6`, `$8F72`].

### Recuperación

- +1 a cada jugador cada 50 segundos de reloj (36 por cada parte).
- En el descanso: + 1/4 del valor máximo. 
- Antes de la prórroga: + 1/2 del valor máximo.

### Vigor bajo

- **Tiro y Combi:** si no tienes Vigor suficiente, no puedes usarlos.
- **Pase y Regate:** se hacen igual y el Vigor queda en 0. Un Regate con el Vigor a 0 vale la cuarta parte.
- **Defensa y portero:** se hacen igual, el Vigor queda en 0 y el valor del jugador baja a la cuarta parte
  en ese duelo [b0 `$8C86`].

Tener el Vigor alto no da ninguna ventaja: solo importa tener suficiente para la acción.

## Cómo se decide un duelo

Cuando un rival llega hasta el jugador con el balón, cada defensor del grupo hace su acción por turno. El
juego calcula una fuerza de ataque y una de defensa con un número al azar, y las divide.

### Fuerza del ataque

- Valor del atacante: Tiro (la potencia del tiro elegido, ver [Tiros](#tiros)), Pase o Regate. La Combi usa
  el Pase × 1,5.
- **Ataque = valor × (128 a 256, al azar) / 4.** En el 3 % de los casos sale un **crítico**: el
  multiplicador pasa a 256-263.
- Un tiro con mucho ángulo (unos 44° o más respecto al eje del campo) vale la mitad, salvo desde la boca de
  gol (ver [Ángulo del tiro](#ángulo-del-tiro)).

### Fuerza de la defensa

- Valor del defensor: Segada, Marca o Corte, según la acción.
- **Defensa = valor × (64 a 255, al azar) / 256.**
- Algunas acciones son **débiles** contra un tipo de ataque. Entonces el número al azar va de 0 a 127:
  - **Corte** es débil contra el Tiro y el Regate.
  - **Segada** es débil contra el Pase y la Combi.
  - **Marca** no es débil contra nada.
- En el 3 % de los casos (solo si la acción no es débil) el defensor tiene **suerte**: suma su valor entero.
- **Espera** no entra en el duelo.

### Resultado

Cociente = Ataque / Defensa [b0 `$8ADF`, tabla `$9BFA`]:

| Cociente | Resultado |
|---|---|
| 160 o más | El atacante pasa limpio. |
| 96-159 | El atacante pasa, pero el balón pierde un poco de fuerza. |
| 64-95 | Balón suelto. Con Marca, cuenta como si el defensor ganara. |
| menos de 64 | Gana el defensor. Con Segada o Corte, se queda el balón. Con Marca, detiene la acción: el atacante conserva el balón y elige otra vez. |

El primer defensor que para el balón termina el duelo; los demás no actúan. Un defensor superado queda
fuera de la jugada un rato (Marca 170 s, Corte 120 s, Segada 220 s en el reloj del juego).

Con valores iguales, el cociente medio sale alrededor de 77: lo normal es un balón suelto. Para pasar limpio
con regularidad hace falta más o menos el doble de valor que el defensor, o que el defensor use una acción
débil. Contra un rival que casi siempre hace Segada, pasa el balón (ver [Cómo juega la
máquina](#cómo-juega-la-máquina)).

### Tiro contra el portero

Si el tiro llega a la portería, el portero hace Parada o Puños (Eddie también tiene Salto) [b0 `$9131-$931B`]:

- **Defensa del portero** = Parada o Puños × (128 a 255, al azar) / 256. En el 3 % de los casos suma su
  valor entero.
- **Cociente** = Ataque / Defensa + una **ventaja del tirador** de 0 a 42:
  - +24 si el portero quedó fuera de la jugada, +18 si el tirador no estaba rodeado;
  - −6 por cada paso de distancia a la portería (de 1 en la boca de gol a 10 desde lejos);
  - + el **cansancio del portero** (ver abajo); no baja de 0 ni pasa de 42.

| Cociente | Resultado |
|---|---|
| 64 o más | Gol. Pero 1 de cada 8 de estos tiros da en el poste y el balón queda suelto. |
| 40-63 | Rechace: balón suelto. Con Parada (cociente hasta 61), el portero atrapa el balón. |
| menos de 40 | Parada: con Parada el portero atrapa el balón; con Puños, el balón queda suelto. |

- **Cansancio del portero:** se reinicia en cada saque desde el centro. Cada tiro desde el último tercio del
  campo lo cansa (los tiros especiales, más). A partir de unos 11 disparos normales seguidos sin gol, cada
  tiro da más ventaja al tirador.
- **Alcance:** depende de la distancia de la casilla y del nivel del tirador (ver [Distancia a la
  portería](#distancia-a-la-portería)). Desde más lejos, el balón se queda corto.

## El campo por casillas

El juego no usa el campo dibujado, sino una rejilla de 10 × 6 casillas de 16 × 16 píxeles: 160 × 96 píxeles
en total, la misma escala que el mapa del menú de pase [b0 `$AA77`]. Los jugadores y el balón se mueven
píxel a píxel, pero muchas reglas solo miran la casilla. El equipo que ataca juega siempre hacia la derecha:
cuando ataca la máquina, el juego le da la vuelta al campo [b0 `$AA66`], así que estos mapas sirven para los
dos equipos. Casi todas las reglas tratan igual las dos bandas. Son las mismas reglas que en *Captain
Tsubasa* (ver [sus mapas](Captain-Tsubasa-Mecanicas#el-campo-por-casillas)): el código solo cambia de
dirección, y los tiros registrados en el emulador dan los mismos valores en los dos juegos.

### Distancia a la portería

![Distancia de cada casilla a la portería rival](images/tsubasa-campo-distancia.png)

Cada casilla tiene una distancia de 1 (boca de gol) a 10 [tabla b0 `$9C1A`]. Sirve para dos cosas:

- **Ventaja del tirador contra el portero:** −6 por cada punto de distancia (ver [Tiro contra el
  portero](#tiro-contra-el-portero)).
- **Alcance:** el balón avanza un punto de distancia por paso y cada paso gasta uno de alcance [b0
  `$9143`]. El tirador tiene (nivel − 1, máximo 7) + 4 de alcance, así que tu tiro llega a la portería
  desde una distancia de hasta alcance + 1: 5 en el nivel 1, 6 en el nivel 2, y todo el campo desde el
  nivel 6. Si no llega, el balón se queda corto. La máquina es más prudente: solo tira si su alcance llega a
  la distancia de la casilla [b0 `$9F23`].

### Ángulo del tiro

![Zonas donde un tiro vale la mitad](images/tsubasa-campo-angulo.png)

El juego mide la dirección desde el balón hasta el centro de la casilla del portero rival (puntos
amarillos). Si esa dirección se separa del eje del campo unos 44° o más, el tiro vale la mitad [b0 `$9B07`,
tabla `$BB1B`]. El punto de mira es la casilla del portero si el tirador está rodeado, y la casilla de al
lado (la otra fila de la boca de gol) si no lo está. Como el balón se mueve píxel a píxel, la línea cruza las
casillas:

- **Rojo:** el tiro vale la mitad en los dos casos.
- **Amarillo:** vale la mitad solo en uno de los dos (según si el tirador está rodeado).
- **Verde:** el tiro vale entero.
- Las dos casillas de la boca de gol (marco azul) nunca dividen el tiro.

### Centros

![Casillas de los centros](images/tsubasa-campo-centros.png)

Un pase solo puede ir por alto si sale de una casilla **P** (las dos casillas de cada banda junto a la línea
de fondo rival) hacia un compañero que está en una casilla **R**, delante de la portería [b0 `$95E7`].
Entonces es un centro: alto el 13 % de las veces para tu equipo (la mitad de las veces para la máquina) y
bajo el resto. Con un centro bajo, el que lo recibe puede rematar de Tiro volea o de Remate de C.; con uno
alto, de Cabezazo o de Chilena. Cualquier otro pase va por el suelo, y el que lo recibe solo puede usar los
tiros de balón por el suelo.

### Zonas

![Tercios, filas y zonas especiales](images/tsubasa-campo-zonas.png)

- **Tercios** (Propio, Medio y Ataque) [b0 `$A628`]: la máquina decide su ataque según el tercio y, en el
  tercio de ataque, según la fila: **B** banda, **I** intermedia, **C** centro (ver [Cómo juega la
  máquina](#cómo-juega-la-máquina)). Los tiros desde el tercio de ataque cansan al portero.
- **Boca de gol** (marco amarillo): desde aquí la máquina siempre tira, y el ángulo nunca divide el tiro.
- **Zona del Cañonazo** (casillas moradas) [b0 `$9E08`]: Damon tiene que fallar el Rugido desde aquí para
  aprender el Cañonazo.

## Tiros

### Potencia

La potencia de un tiro sale de una sola tabla, que sube un 10 % por paso [b7 `$E08E`]:

| Índice | 0-11 | 12-23 | 24-35 | 36-47 |
|---|---|---|---|---|
| Potencia | 7 8 8 9 10 10 11 13 14 15 17 18 | 20 22 24 26 29 32 35 38 41 45 50 54 | 60 65 71 78 85 94 102 112 122 133 144 160 | 175 191 209 229 248 249 250 251 252 253 254 255 |

**Índice = (nivel − 1) + bonus de tiro del personaje (máximo 31) + bonus del tiro.** El Disparo tiene
bonus 0, así que su potencia es el «Tiro» de la pantalla del equipo.

Bonus de tiro de los personajes [b7 `$E021`]: Damon 6; Robin, Cecil y Elvis 5; Paolo, Marko, Roger y Karl
3; Kevin, Ralph, Brook y Simon 2; Brett, James, Nigel y Hans 1; los demás 0.

| Tiro | Bonus | Vigor | Quién | Cuándo |
|---|---|---|---|---|
| Disparo | 0 | 80 | todos | balón por el suelo |
| Tiro volea | +1 | 80 | todos | centro bajo |
| Cabezazo | +1 | 80 | todos | centro alto |
| Remate de C. | +2 | 80 | Robin, Ralph, Brook, Alvan, Peter, Roger, Damon, Otto, Eddie, Cecil, Elvis | centro bajo |
| Chilena | +4 | 80 | Robin, Roger, Damon, Cecil, Elvis | centro alto |
| Híper tiro | +5 | 200 | Robin | desde el nivel 3 |
| T.Fuerte | +5 | 200 | Karl | balón por el suelo |
| Tiro Pasión | +6 | 200 | Simon | balón por el suelo |
| Tiro Jet | +6 | 200 | Roger | balón por el suelo |
| Rugido | +6 | 300 | Damon | balón por el suelo |
| Acróbata | +6 | 200 | Paolo, Marko | centro; los dos gemelos en el campo, sin Nigel |
| Tiro Doble | +7 | 120 | Paolo y Marko; Robin y Cecil | centro; la pareja en tu equipo |
| C-Acróbata | +9 | 200 | Paolo, Marko | centro; los gemelos y Nigel en tu equipo |
| Cañonazo | +10 | 380 | Damon | cuando lo aprende (ver abajo) |
| Griterío | +13 | 250 | Robin | durante unos minutos (ver abajo) |

Solo los rivales tienen el Leopardo (Stefan, +2), el Golpe oso (Franz, +2) y el Trallazo (Ayrton, +4).

Ejemplo: Robin en el nivel 20 tiene índice 19 + 5 = 24. Su Disparo vale 60, su Híper tiro 94 (índice 29) y
su Griterío 191 (índice 37).

**Centros:** un pase va por alto solo si sale desde una banda junto a la línea de fondo rival hacia un
compañero delante de la portería (ver [Centros](#centros)). Para tu equipo, el centro es alto el 13 % de
las veces y bajo el resto; para la máquina, alto la mitad de las veces.

### Tiros que se desbloquean

- **Híper tiro (Robin):** desde el nivel 3 (120 puntos de experiencia) [b3 `$C46D`].
- **Cañonazo (Damon):** con Damon en tu equipo y en el nivel 12 o más, Damon tiene que fallar dos veces el
  Rugido (sin gol) en el mismo partido desde la zona del Cañonazo (ver [Zonas](#zonas)). Al terminar ese
  partido sale la escena «¡Damon va a darlo todo! ¡Ha decidido usar su Cañonazo!» y desde entonces lo tiene
  siempre. La contraseña lo guarda [b0 `$93B0`, b4 `$C050`].
- **Griterío (Robin):** con Robin en el nivel 14 o más y Damon en el campo, después de tres tiros especiales
  de tu equipo sin gol en el mismo partido. Dura 5 minutos de reloj y desaparece al usarlo o cuando tu
  equipo marca [b0 `$93E9`, `$8739`].
- **Parejas:** el juego mira al empezar cada partido quién está en el campo [b3 `$C36D`]. Robin y Cecil
  juntos: Tiro Doble y Combi. Paolo y Marko juntos: Tiro Doble (solo en tu equipo) y Acróbata. Paolo, Marko
  y Nigel en tu equipo: C-Acróbata en lugar de Acróbata. Robin y Damon juntos: permiten el Griterío.
- **Combi:** solo aparece cuando el jugador con el balón está rodeado y es de una pareja. En tu equipo, solo
  Robin y Cecil. En la máquina, los gemelos y la pareja Stefan y Franz.

## Experiencia y niveles

### Grupos

La experiencia no es de cada jugador: es de 8 grupos. Todos los jugadores de un grupo tienen el mismo nivel
[b6 `$CFF6`].

| Grupo | Torneo nacional (RAZORS) | Copa Tecmo (TOPS) |
|---|---|---|
| 1 | Robin | Robin |
| 2 | Kevin | Roger |
| 3 | Brett | Damon |
| 4 | Ralph | Eddie |
| 5 | Brook | Cecil, Elvis, Lucas |
| 6 | James | Ralph |
| 7 | John | Kevin, Brett, James, John, Otto |
| 8 | David, Mark, Alvan, Felix | Brook, Simon, Paolo, Marko, Nigel, Peter, Hans, Karl |

Al pasar a los TOPS, los grupos nuevos copian experiencia de los antiguos [b6 `$D3D5`]: los fichajes de los
grupos 2-5 empiezan con la experiencia de Robin, el grupo 6 con la de Ralph, el grupo 7 con la de Kevin y el
grupo 8 con la de Brook. Por eso Brett, James y John bajan al nivel de Kevin. David, Mark, Alvan y Felix
dejan el equipo.

### Experiencia al final del partido

Al acabar cada partido, **los 8 grupos** reciben M puntos si ganas o empatas (en la liguilla), o M / 4 si pierdes,
aunque sus jugadores no hayan jugado [b6 `$D40C`]. Un partido perdido y repetido también da experiencia.

| Rival | M | Rival | M |
|---|---|---|---|
| GEMS | 44 | Uruguay, Checoslovaquia | 240 |
| ROSES | 52 | Polonia, China | 300 |
| BOMBS | 84 | SEALS (amistoso) | 300 |
| FROGS | 96 | Austria | 360 |
| ROCKS | 100 | Japón, Argentina | 400 |
| ZAPS | 112 | Camerún | 480 |
| NINJA | 132 | CEI | 500 |
| SEALS (final) | 140 | Arabia | 540 |
| | | Alemania | 600 |
| | | Brasil | 640 |

### Experiencia durante el partido

Solo para tu equipo, y solo al grupo del jugador que hace la acción [b3 `$FEC9`]:

| Acción | Puntos base según la clase del jugador (0 / 1 / 2 / 3 / 4) |
|---|---|
| Marcar un gol | 44 / 20 / 22 / 29 / 24 |
| Parar un tiro (portero) o recuperar el balón (defensor) | 10 / 3 / 4 / 5 / 3 |

**Puntos = base × M / 256** (máximo 255). Clases: en el torneo nacional todos son de clase 0, salvo David,
Mark, Alvan y Felix (clase 4). En la Copa Tecmo: clase 0 Robin, Ralph, Roger, Damon y Eddie; clase 1 Brook,
Simon, Paolo, Marko, Nigel, Peter, Hans y Karl; clase 2 Kevin, Brett, James, John y Otto; clase 3 Cecil,
Elvis y Lucas.

Un gol de Robin contra Brasil da 44 × 640 / 256 = 110 puntos.

### Un error de la versión española

La versión española de Tecmo Cup tiene un error en la experiencia durante el partido. Al preparar esa
versión, Tecmo cambió de sitio la variable que indica qué jugador tiene el balón, pero la rutina de
experiencia sigue leyendo la dirección antigua [b3 `$FED8`]. Por eso esos puntos van al jugador equivocado:

- Si no has abierto la pantalla del equipo desde que encendiste la consola, todos van al portero, también
  por los goles en contra y por los balones que recupera el rival.
- Si la has abierto, van a un jugador que depende de un contador de esa pantalla y, en la mayoría de los
  casos, a nadie.

La versión inglesa no tiene este error. La experiencia del final del partido funciona bien.

La versión parcheada por esta traducción también tiene la corrección desde su versión 1.3.

### Niveles

| Nivel | Experiencia | Nivel | Experiencia | Nivel | Experiencia | Nivel | Experiencia |
|---|---|---|---|---|---|---|---|
| 1 | 0 | 9 | 1080 | 17 | 6536 | 25 | 25769 |
| 2 | 50 | 10 | 1384 | 18 | 7933 | 26 | 29827 |
| 3 | 120 | 11 | 1762 | 19 | 9563 | 27 | 34363 |
| 4 | 222 | 12 | 2230 | 20 | 11451 | 28 | 39412 |
| 5 | 350 | 13 | 2804 | 21 | 13625 | 29 | 45014 |
| 6 | 490 | 14 | 3502 | 22 | 16113 | 30 | 51208 |
| 7 | 645 | 15 | 4343 | 23 | 18946 | 31 | 58034 |
| 8 | 838 | 16 | 5347 | 24 | 22153 | 32 | 65535 |

[b6 `$CFB7`, `$CE96`.] El juego calcula los niveles al volver a la pantalla del entrenador después de cada
partido, y el entrenador nombra a los jugadores que han mejorado. No hay límite: un grupo puede subir
varios niveles de una vez. Los valores nuevos se usan desde el partido siguiente.

## Estadísticas de tu equipo

El juego no guarda las estadísticas: las calcula cada vez a partir del nivel. No hay nada al azar. Todos los
personajes usan las mismas curvas; cada uno tiene un **bonus de niveles** en algunas estadísticas [b0
`$AB8D`, tablas b7 `$DB21`, `$DF61`].

**Nivel efectivo = nivel + bonus (máximo 32).**

| Personaje | Pase | Regate | Tiro | Segada | Marca | Corte |
|---|---|---|---|---|---|---|
| Robin | +8 | +8 | +5 | +4 | +4 | +4 |
| Kevin | 0 | 0 | +2 | 0 | 0 | 0 |
| Brett | +1 | +2 | +1 | 0 | 0 | 0 |
| Ralph | +2 | 0 | +2 | 0 | 0 | 0 |
| Brook | 0 | 0 | +2 | +3 | 0 | +2 |
| James | 0 | 0 | +1 | +1 | +1 | +1 |
| David, Mark, Alvan, Felix | 0 | 0 | 0 | 0 | 0 | 0 |
| Simon | 0 | +2 | +2 | +6 | +2 | 0 |
| Paolo, Marko | +1 | +2 | +3 | 0 | 0 | 0 |
| Nigel | 0 | 0 | +1 | +6 | 0 | +4 |
| Peter | +1 | +3 | 0 | 0 | 0 | 0 |
| Roger | +2 | +5 | +3 | +4 | +5 | +4 |
| Damon | +2 | +6 | +6 | +10 | 0 | 0 |
| Otto | +2 | +3 | 0 | 0 | 0 | 0 |
| Hans | +1 | +1 | +1 | +1 | 0 | 0 |
| Cecil | +8 | +8 | +5 | +4 | +1 | +4 |
| Elvis | +8 | +8 | +5 | +12 | +7 | +15 |
| Karl | +1 | +2 | +3 | 0 | 0 | 0 |

| Portero | Pase | Parada | Puños |
|---|---|---|---|
| John | 0 | 0 | 0 |
| Eddie | +15 | +3 | +3 |
| Lucas | +15 | +12 | +12 |

El Vigor máximo no tiene bonus.

### Curvas

| Nivel efectivo | Vigor máx. | Pase | Regate | Tiro | Segada | Marca | Corte | Pase (GK) | Parada | Puños |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 800 | 8 | 8 | 7 | 9 | 5 | 9 | 12 | 9 | 11 |
| 2 | 806 | 9 | 8 | 8 | 9 | 5 | 10 | 13 | 9 | 12 |
| 3 | 812 | 9 | 9 | 8 | 10 | 6 | 10 | 14 | 10 | 13 |
| 4 | 819 | 10 | 10 | 9 | 11 | 6 | 11 | 15 | 11 | 14 |
| 5 | 825 | 11 | 11 | 10 | 13 | 7 | 13 | 17 | 13 | 16 |
| 6 | 832 | 12 | 12 | 10 | 14 | 8 | 14 | 19 | 14 | 17 |
| 7 | 838 | 14 | 14 | 11 | 15 | 8 | 15 | 21 | 15 | 19 |
| 8 | 845 | 15 | 15 | 13 | 17 | 9 | 17 | 23 | 17 | 21 |
| 9 | 851 | 17 | 17 | 14 | 19 | 10 | 19 | 25 | 19 | 23 |
| 10 | 858 | 18 | 18 | 15 | 21 | 11 | 21 | 28 | 21 | 25 |
| 11 | 864 | 20 | 20 | 17 | 23 | 12 | 23 | 42 | 23 | 28 |
| 12 | 870 | 22 | 22 | 18 | 25 | 14 | 25 | 47 | 25 | 31 |
| 13 | 877 | 25 | 25 | 20 | 28 | 15 | 28 | 51 | 28 | 34 |
| 14 | 883 | 27 | 27 | 22 | 31 | 17 | 31 | 57 | 31 | 37 |
| 15 | 890 | 30 | 30 | 24 | 34 | 18 | 34 | 62 | 34 | 41 |
| 16 | 896 | 33 | 33 | 26 | 37 | 20 | 37 | 69 | 37 | 45 |
| 17 | 903 | 36 | 36 | 29 | 41 | 22 | 41 | 75 | 41 | 50 |
| 18 | 909 | 40 | 40 | 32 | 45 | 25 | 45 | 83 | 45 | 55 |
| 19 | 916 | 44 | 44 | 35 | 50 | 27 | 50 | 91 | 50 | 61 |
| 20 | 922 | 48 | 48 | 38 | 55 | 30 | 55 | 101 | 55 | 67 |
| 21 | 929 | 53 | 53 | 41 | 60 | 33 | 60 | 111 | 60 | 74 |
| 22 | 935 | 59 | 59 | 45 | 66 | 37 | 66 | 122 | 66 | 81 |
| 23 | 941 | 65 | 65 | 50 | 71 | 40 | 71 | 134 | 73 | 89 |
| 24 | 948 | 71 | 71 | 54 | 80 | 44 | 80 | 148 | 80 | 98 |
| 25 | 954 | 78 | 78 | 60 | 88 | 49 | 88 | 194 | 88 | 108 |
| 26 | 961 | 86 | 86 | 65 | 97 | 54 | 97 | 211 | 97 | 119 |
| 27 | 967 | 95 | 95 | 71 | 107 | 59 | 107 | 228 | 107 | 131 |
| 28 | 974 | 104 | 104 | 78 | 117 | 65 | 117 | 232 | 117 | 144 |
| 29 | 980 | 115 | 115 | 85 | 129 | 72 | 129 | 255 | 129 | 158 |
| 30 | 987 | 126 | 126 | 94 | 142 | 79 | 142 | 255 | 142 | 174 |
| 31 | 993 | 139 | 139 | 102 | 157 | 87 | 157 | 255 | 157 | 191 |
| 32 | 1000 | 153 | 153 | 112 | 172 | 95 | 172 | 255 | 172 | 211 |

### Valores en los niveles 1, 11, 21 y 32

| Personaje | Pase | Regate | Tiro | Segada | Marca | Corte |
|---|---|---|---|---|---|---|
| Robin | 17/44/115/153 | 17/44/115/153 | 10/26/65/112 | 13/34/88/172 | 7/18/49/95 | 13/34/88/172 |
| Kevin | 8/20/53/153 | 8/20/53/153 | 8/20/50/112 | 9/23/60/172 | 5/12/33/95 | 9/23/60/172 |
| Brett | 9/22/59/153 | 9/25/65/153 | 8/18/45/112 | 9/23/60/172 | 5/12/33/95 | 9/23/60/172 |
| Ralph | 9/25/65/153 | 8/20/53/153 | 8/20/50/112 | 9/23/60/172 | 5/12/33/95 | 9/23/60/172 |
| Brook | 8/20/53/153 | 8/20/53/153 | 8/20/50/112 | 11/31/80/172 | 5/12/33/95 | 10/28/71/172 |
| James | 8/20/53/153 | 8/20/53/153 | 8/18/45/112 | 9/25/66/172 | 5/14/37/95 | 10/25/66/172 |
| David, Mark, Alvan, Felix | 8/20/53/153 | 8/20/53/153 | 7/17/41/112 | 9/23/60/172 | 5/12/33/95 | 9/23/60/172 |
| Simon | 8/20/53/153 | 9/25/65/153 | 8/20/50/112 | 15/41/107/172 | 6/15/40/95 | 9/23/60/172 |
| Paolo, Marko | 9/22/59/153 | 9/25/65/153 | 9/22/54/112 | 9/23/60/172 | 5/12/33/95 | 9/23/60/172 |
| Nigel | 8/20/53/153 | 8/20/53/153 | 8/18/45/112 | 15/41/107/172 | 5/12/33/95 | 13/34/88/172 |
| Peter | 9/22/59/153 | 10/27/71/153 | 7/17/41/112 | 9/23/60/172 | 5/12/33/95 | 9/23/60/172 |
| Roger | 9/25/65/153 | 12/33/86/153 | 9/22/54/112 | 13/34/88/172 | 8/20/54/95 | 13/34/88/172 |
| Damon | 9/25/65/153 | 14/36/95/153 | 11/29/71/112 | 23/60/157/172 | 5/12/33/95 | 9/23/60/172 |
| Otto | 9/25/65/153 | 10/27/71/153 | 7/17/41/112 | 9/23/60/172 | 5/12/33/95 | 9/23/60/172 |
| Hans | 9/22/59/153 | 8/22/59/153 | 8/18/45/112 | 9/25/66/172 | 5/12/33/95 | 9/23/60/172 |
| Cecil | 17/44/115/153 | 17/44/115/153 | 10/26/65/112 | 13/34/88/172 | 5/14/37/95 | 13/34/88/172 |
| Elvis | 17/44/115/153 | 17/44/115/153 | 10/26/65/112 | 28/71/172/172 | 9/25/65/95 | 37/97/172/172 |
| Karl | 9/22/59/153 | 9/25/65/153 | 9/22/54/112 | 9/23/60/172 | 5/12/33/95 | 9/23/60/172 |

| Portero | Pase | Parada | Puños |
|---|---|---|---|
| John | 12/42/111/255 | 9/23/60/172 | 11/28/74/211 |
| Eddie | 69/211/255/255 | 11/31/80/172 | 14/37/98/211 |
| Lucas | 69/211/255/255 | 28/73/172/172 | 34/89/211/211 |

## Tu equipo

- **Torneo nacional (RAZORS):** Robin, Kevin, Brett, Ralph, Brook, James, John (portero), David, Mark, Alvan
  y Felix. Son 11 justos: no hay banquillo.
- **Después de la final del torneo nacional (TOPS):** se unen Simon, Paolo, Marko, Nigel, Peter, Roger,
  Damon, Otto, Eddie (portero), Hans, Elvis y Karl. Se van David, Mark, Alvan y Felix. Salen de inicio Eddie;
  Nigel, James, Simon y Roger; Marko, Peter y Robin; Karl, Damon y Paolo. Los demás empiezan en el banquillo
  [alineación b0 `$85C4`].
- **Cecil:** se une solo, al ganar el amistoso. En el *Captain Tsubasa* japonés había que buscar a su
  personaje (Taro Misaki) por París después del amistoso y de cada partido del torneo mundial; Tecmo quitó la
  búsqueda y el juego lo da por encontrado nada más empezarla [b5 `$D71E`]. Puede jugar desde el primer
  partido del grupo, desde el banquillo. Comparte grupo de experiencia con Elvis y Lucas.
- **Lucas (portero):** solo está en la plantilla en la final contra Brasil, y empieza en el banquillo:
  tienes que hacer tú el cambio [b1 `$C8B6`].

## El torneo

### Orden de los partidos

| Partido | Rival |
|---|---|
| Torneo nacional 1-6 | GEMS, ROSES, BOMBS, FROGS, ROCKS, ZAPS |
| Semifinal nacional | NINJA |
| Final nacional | SEALS |
| Amistoso (ya como TOPS) | SEALS, con otro equipo sin estrellas |
| Copa Tecmo, grupo (4 partidos) | 2 equipos de {Arabia, Camerún, CEI} y 2 de {Japón, Polonia, China, Austria, Argentina, Uruguay, Checoslovaquia}, por sorteo |
| Copa Tecmo, eliminatoria | el equipo de {Arabia, Camerún, CEI} que no salió en el sorteo |
| Copa Tecmo, semifinal | Alemania |
| Copa Tecmo, final | Brasil |

[Contador de partidos `$064F`; rivales b5 `$D42F`; sorteo b6 `$C146`.] En el grupo, una victoria vale 2
puntos y un empate 1; los empates en puntos se deciden por la diferencia de goles y después por los goles a
favor. Los otros partidos del grupo no se juegan: el juego tiene sus resultados escritos de antemano [b6
`$CF73`].

### Derrotas

Después de una derrota vuelves a la pantalla del entrenador y repites [b6 `$D39B`].

- **Torneo nacional:** los partidos van por parejas (1-2, 3-4, 5-6, semifinal-final). Si pierdes, vuelves
  al primer partido de la pareja. Si pierdes la final, repites también la semifinal.
- **Amistoso:** se repite.
- **Grupo de la Copa Tecmo:** las derrotas no se repiten. Si al final de los 4 partidos quedas tercero o
  peor, repites el grupo entero contra los mismos rivales.
- **Eliminatoria, semifinal y final de la Copa Tecmo:** si pierdes, vuelves a la eliminatoria.

### Empates

- Partidos 1-6 y semifinal del torneo nacional: tanda de penaltis directamente.
- Final nacional: prórroga de 2 × 10 minutos. Si sigue el empate, el partido termina así y cuenta como
  victoria.
- Amistoso y grupo de la Copa Tecmo: el empate se queda.
- Eliminatoria, semifinal y final de la Copa Tecmo: prórroga y, si sigue el empate, penaltis.

Un empate nunca cuenta como derrota: para pasar de ronda basta con no perder [b6 `$D4F0`].

## Equipos rivales

Valores de cada jugador rival. Los jugadores sin nombre van por número. Los rivales no usan niveles como tu
equipo: cada uno tiene una fila fija de la tabla de estadísticas. Entre paréntesis, la potencia de cada tiro
especial. Los rivales no gastan Vigor.

### GEMS (Torneo nacional, partido 1)

| Jugador | Pos. | Pase | Regate | Tiro | Segada | Marca | Corte | Tiros especiales (potencia) |
|---|---|---|---|---|---|---|---|---|
| Nº 2, 3, 4, 5 | DF | 8 | 8 | 7 | 9 | 5 | 9 | |
| Nº 6, 8, 10 | MF | 8 | 8 | 7 | 8 | 5 | 8 | |
| Nº 7, 9, 11 | FW | 8 | 8 | 7 | 8 | 5 | 8 | |

Portero: Parada 9, Puños 11, Pase 12.

### ROSES (Torneo nacional, partido 2)

| Jugador | Pos. | Pase | Regate | Tiro | Segada | Marca | Corte | Tiros especiales (potencia) |
|---|---|---|---|---|---|---|---|---|
| **Eric** (nº 9) | FW | 10 | 9 | 11 | 11 | 6 | 11 |  |
| **Jean** (nº 10) | MF | 11 | 11 | 8 | 11 | 5 | 11 |  |
| Nº 2, 3, 4, 5 | DF | 8 | 8 | 7 | 9 | 5 | 9 | |
| Nº 6, 8 | MF | 8 | 8 | 7 | 9 | 5 | 9 | |
| Nº 7, 11 | FW | 8 | 8 | 7 | 9 | 5 | 9 | |

Portero: Parada 9, Puños 12, Pase 13.

### BOMBS (Torneo nacional, partido 3)

| Jugador | Pos. | Pase | Regate | Tiro | Segada | Marca | Corte | Tiros especiales (potencia) |
|---|---|---|---|---|---|---|---|---|
| **Simon** (nº 4) | DF | 11 | 14 | 11 | 21 | 5 | 11 | Tiro Pasión 15 |
| Nº 2, 3, 5 | DF | 11 | 11 | 10 | 13 | 7 | 13 | |
| Nº 6, 8, 10 | MF | 10 | 10 | 9 | 11 | 6 | 11 | |
| Nº 7, 9, 11 | FW | 9 | 9 | 8 | 10 | 6 | 10 | |

Portero: Parada 13, Puños 16, Pase 17.

### FROGS (Torneo nacional, partido 4)

| Jugador | Pos. | Pase | Regate | Tiro | Segada | Marca | Corte | Tiros especiales (potencia) |
|---|---|---|---|---|---|---|---|---|
| **Paolo** (nº 9) | FW | 17 | 17 | 10 | 19 | 8 | 14 | Acróbata 17 |
| **Marko** (nº 10) | MF | 17 | 17 | 10 | 19 | 8 | 14 | Acróbata 17 |
| Nº 2, 3, 4, 5 | DF | 12 | 12 | 10 | 14 | 8 | 14 | |
| Nº 6, 8 | MF | 12 | 12 | 10 | 14 | 8 | 14 | |
| Nº 7, 11 | FW | 10 | 10 | 9 | 11 | 6 | 11 | |

Portero: Parada 14, Puños 17, Pase 19.

### ROCKS (Torneo nacional, partido 5)

| Jugador | Pos. | Pase | Regate | Tiro | Segada | Marca | Corte | Tiros especiales (potencia) |
|---|---|---|---|---|---|---|---|---|
| Nº 2, 3, 4, 5 | DF | 12 | 12 | 10 | 14 | 8 | 14 | |
| Nº 6, 8, 10 | MF | 12 | 12 | 10 | 14 | 8 | 14 | |
| Nº 7, 9, 11 | FW | 14 | 14 | 11 | 15 | 8 | 15 | |

Portero: Parada 15, Puños 19, Pase 21.

### ZAPS (Torneo nacional, partido 6)

| Jugador | Pos. | Pase | Regate | Tiro | Segada | Marca | Corte | Tiros especiales (potencia) |
|---|---|---|---|---|---|---|---|---|
| **Nigel** (nº 5) | DF | 20 | 22 | 18 | 25 | 13 | 17 |  |
| **Peter** (nº 9) | FW | 17 | 20 | 18 | 21 | 13 | 17 | Remate de C. 15 |
| Nº 2, 3, 4 | DF | 15 | 15 | 13 | 17 | 9 | 17 | |
| Nº 6, 8, 10 | MF | 17 | 17 | 14 | 19 | 10 | 19 | |
| Nº 7, 11 | FW | 15 | 15 | 13 | 17 | 9 | 17 | |

Portero: Parada 17, Puños 21, Pase 23.

### NINJA (Torneo nacional, semifinal)

| Jugador | Pos. | Pase | Regate | Tiro | Segada | Marca | Corte | Tiros especiales (potencia) |
|---|---|---|---|---|---|---|---|---|
| **Roger** (nº 10) | MF | 27 | 27 | 18 | 28 | 26 | 28 | Remate de C. 17, Chilena 20, Tiro Jet 24 |
| Nº 2, 3, 4, 5 | DF | 18 | 18 | 15 | 21 | 11 | 21 | |
| Nº 6, 8 | MF | 15 | 15 | 13 | 17 | 9 | 17 | |
| Nº 7, 9, 11 | FW | 15 | 15 | 13 | 17 | 9 | 17 | |

Portero: Parada 23, Puños 28, Pase 42.

### SEALS (Torneo nacional, final)

| Jugador | Pos. | Pase | Regate | Tiro | Segada | Marca | Corte | Tiros especiales (potencia) |
|---|---|---|---|---|---|---|---|---|
| **Damon** (nº 9) | FW | 27 | 40 | 20 | 48 | 12 | 41 | Remate de C. 20, Chilena 24, Rugido 29 |
| **Otto** (nº 10) | MF | 22 | 22 | 13 | 21 | 13 | 21 | Remate de C. 13 |
| **Hans** (nº 11) | FW | 25 | 25 | 20 | 28 | 15 | 28 |  |
| Nº 2, 3, 4, 5 | DF | 14 | 14 | 11 | 15 | 8 | 15 | |
| Nº 6, 8 | MF | 14 | 14 | 11 | 15 | 8 | 15 | |
| Nº 7 | FW | 14 | 14 | 11 | 15 | 8 | 15 | |

Portero: **Eddie**, Parada 37, Puños 45, Pase 69.

### SEALS (amistoso) (Amistoso con los TOPS)

| Jugador | Pos. | Pase | Regate | Tiro | Segada | Marca | Corte | Tiros especiales (potencia) |
|---|---|---|---|---|---|---|---|---|
| Nº 2, 3, 4, 5 | DF | 18 | 18 | 15 | 21 | 11 | 21 | |
| Nº 6, 8, 10 | MF | 18 | 18 | 15 | 21 | 11 | 21 | |
| Nº 7, 9, 11 | FW | 22 | 22 | 18 | 25 | 14 | 25 | |

Portero: Parada 23, Puños 28, Pase 42.

### Arabia (EAU)

| Jugador | Pos. | Pase | Regate | Tiro | Segada | Marca | Corte | Tiros especiales (potencia) |
|---|---|---|---|---|---|---|---|---|
| **Yahya** (nº 9) | FW | 71 | 71 | 45 | 45 | 47 | 60 |  |
| **Osman** (nº 10) | MF | 86 | 115 | 65 | 88 | 62 | 80 | Remate de C. 65, Chilena 78, Híper tiro 85 |
| Nº 2, 3, 4, 5 | DF | 44 | 44 | 35 | 50 | 27 | 50 | |
| Nº 6, 8 | MF | 44 | 44 | 35 | 50 | 27 | 50 | |
| Nº 7, 11 | FW | 48 | 48 | 38 | 55 | 30 | 55 | |

Portero: Parada 66, Puños 81, Pase 122.

### Camerún (CAM)

| Jugador | Pos. | Pase | Regate | Tiro | Segada | Marca | Corte | Tiros especiales (potencia) |
|---|---|---|---|---|---|---|---|---|
| **Jawhar** (nº 9) | FW | 44 | 65 | 65 | 50 | 38 | 50 |  |
| Nº 2, 3, 4, 5 | DF | 44 | 44 | 35 | 50 | 27 | 50 | |
| Nº 6, 8, 10 | MF | 44 | 44 | 35 | 50 | 27 | 50 | |
| Nº 7, 11 | FW | 44 | 59 | 45 | 50 | 32 | 41 | |

Portero: Parada 66, Puños 81, Pase 122.

### CEI

| Jugador | Pos. | Pase | Regate | Tiro | Segada | Marca | Corte | Tiros especiales (potencia) |
|---|---|---|---|---|---|---|---|---|
| Nº 2, 3, 4, 5 | DF | 44 | 44 | 35 | 50 | 27 | 50 | |
| Nº 6, 8, 10 | MF | 44 | 44 | 35 | 50 | 27 | 50 | |
| Nº 7, 9, 11 | FW | 44 | 59 | 45 | 50 | 32 | 41 | |

Portero: **Jozef**, Parada 117, Puños 144, Pase 232.

### Japón (JAP)

| Jugador | Pos. | Pase | Regate | Tiro | Segada | Marca | Corte | Tiros especiales (potencia) |
|---|---|---|---|---|---|---|---|---|
| **Honda** (nº 4) | DF | 48 | 48 | 54 | 80 | 42 | 55 |  |
| **Suzuki** (nº 9) | FW | 48 | 48 | 54 | 50 | 32 | 41 |  |
| Nº 2, 3, 5 | DF | 44 | 44 | 35 | 50 | 27 | 50 | |
| Nº 6, 8, 10 | MF | 44 | 59 | 45 | 50 | 32 | 41 | |
| Nº 7, 11 | FW | 44 | 59 | 45 | 50 | 32 | 41 | |

Portero: Parada 34, Puños 41, Pase 62.

### Polonia (POL)

| Jugador | Pos. | Pase | Regate | Tiro | Segada | Marca | Corte | Tiros especiales (potencia) |
|---|---|---|---|---|---|---|---|---|
| Nº 2, 3, 4, 5 | DF | 33 | 33 | 26 | 37 | 20 | 37 | |
| Nº 6, 8, 10 | MF | 33 | 33 | 26 | 37 | 20 | 37 | |
| Nº 7, 9, 11 | FW | 44 | 44 | 35 | 50 | 27 | 50 | |

Portero: Parada 45, Puños 55, Pase 83.

### China (CHN)

| Jugador | Pos. | Pase | Regate | Tiro | Segada | Marca | Corte | Tiros especiales (potencia) |
|---|---|---|---|---|---|---|---|---|
| **Son** (nº 10) | MF | 48 | 48 | 38 | 55 | 30 | 55 |  |
| Nº 2, 3, 4, 5 | DF | 48 | 48 | 34 | 37 | 29 | 37 | |
| Nº 6, 8 | MF | 48 | 48 | 34 | 37 | 29 | 37 | |
| Nº 7, 9, 11 | FW | 48 | 48 | 34 | 37 | 29 | 37 | |

Portero: Parada 45, Puños 55, Pase 83.

### Austria (AUT)

| Jugador | Pos. | Pase | Regate | Tiro | Segada | Marca | Corte | Tiros especiales (potencia) |
|---|---|---|---|---|---|---|---|---|
| **Weber** (nº 7) | FW | 53 | 71 | 45 | 37 | 29 | 26 |  |
| Nº 2, 3, 4, 5 | DF | 36 | 36 | 29 | 41 | 22 | 41 | |
| Nº 6, 8, 10 | MF | 36 | 36 | 29 | 41 | 22 | 41 | |
| Nº 9, 11 | FW | 44 | 59 | 45 | 50 | 32 | 41 | |

Portero: Parada 41, Puños 50, Pase 75.

### Argentina (ARG)

| Jugador | Pos. | Pase | Regate | Tiro | Segada | Marca | Corte | Tiros especiales (potencia) |
|---|---|---|---|---|---|---|---|---|
| **Jabir** (nº 11) | FW | 48 | 48 | 45 | 55 | 42 | 32 |  |
| Nº 2, 3, 4, 5 | DF | 40 | 40 | 32 | 45 | 25 | 45 | |
| Nº 6, 8, 10 | MF | 40 | 40 | 32 | 45 | 25 | 45 | |
| Nº 7, 9 | FW | 40 | 40 | 36 | 32 | 35 | 32 | |

Portero: Parada 55, Puños 67, Pase 101.

### Uruguay (URU)

| Jugador | Pos. | Pase | Regate | Tiro | Segada | Marca | Corte | Tiros especiales (potencia) |
|---|---|---|---|---|---|---|---|---|
| Nº 2, 3, 4, 5 | DF | 30 | 30 | 24 | 34 | 18 | 34 | |
| Nº 6, 8, 10 | MF | 30 | 30 | 24 | 34 | 18 | 34 | |
| Nº 7, 9, 11 | FW | 30 | 30 | 24 | 34 | 18 | 34 | |

Portero: Parada 31, Puños 37, Pase 57.

### Checoslovaquia (CHE)

| Jugador | Pos. | Pase | Regate | Tiro | Segada | Marca | Corte | Tiros especiales (potencia) |
|---|---|---|---|---|---|---|---|---|
| Nº 2, 3, 4, 5 | DF | 33 | 33 | 26 | 37 | 20 | 37 | |
| Nº 6, 8, 10 | MF | 30 | 30 | 24 | 34 | 18 | 34 | |
| Nº 7, 9, 11 | FW | 33 | 33 | 26 | 37 | 20 | 37 | |

Portero: Parada 34, Puños 41, Pase 62.

### Alemania (ALE) (Copa Tecmo, semifinal)

| Jugador | Pos. | Pase | Regate | Tiro | Segada | Marca | Corte | Tiros especiales (potencia) |
|---|---|---|---|---|---|---|---|---|
| **Franz** (nº 9) | FW | 78 | 78 | 78 | 66 | 49 | 71 | Golpe oso 78 |
| **Stefan** (nº 10) | MF | 95 | 95 | 71 | 107 | 59 | 107 | Remate de C. 85, Chilena 102, Leopardo 85 |
| Nº 2, 3, 4, 5 | DF | 104 | 95 | 65 | 60 | 51 | 66 | |
| Nº 6, 8 | MF | 104 | 95 | 65 | 60 | 51 | 66 | |
| Nº 7, 11 | FW | 104 | 95 | 65 | 60 | 51 | 66 | |

Portero: Parada 60, Puños 74, Pase 111.

### Brasil (BRA) (Copa Tecmo, final)

| Jugador | Pos. | Pase | Regate | Tiro | Segada | Marca | Corte | Tiros especiales (potencia) |
|---|---|---|---|---|---|---|---|---|
| **Pedro** (nº 7) | FW | 86 | 86 | 65 | 97 | 54 | 97 | Remate de C. 78 |
| **Nelson** (nº 8) | MF | 104 | 104 | 71 | 68 | 56 | 71 | Remate de C. 94 |
| **Ayrton** (nº 9) | FW | 115 | 115 | 102 | 71 | 72 | 97 | Remate de C. 102, Chilena 122, Trallazo 122 |
| **Jose** (nº 10) | MF | 104 | 95 | 65 | 60 | 51 | 66 |  |
| Nº 2, 3, 4, 5 | DF | 44 | 44 | 35 | 50 | 27 | 50 | |
| Nº 6 | MF | 44 | 44 | 35 | 50 | 27 | 50 | |
| Nº 11 | FW | 44 | 44 | 35 | 50 | 27 | 50 | |

Portero: **Arthur**, Parada 175, Puños 207, Pase 255.

## Cómo juega la máquina

**Defensa** [b0 `$8B75`, tablas del banco 5]: cada rival con nombre elige su acción al azar con estas
probabilidades (en octavos):

| Rivales | Segada | Corte | Marca |
|---|---|---|---|
| Jean, Eric, Paolo, Marko, Peter, Hans | 5 | 2 | 1 |
| Simon, Nigel, Damon, Franz, Ayrton, Nelson | 7 | 1 | 0 |
| Roger, Stefan, Pedro | 6 | 0 | 2 |
| Otto, Jose | 1 | 6 | 1 |

Los porteros: Eddie usa Puños 5/8 y Salto 3/8; Arthur, Parada 5/8 y Puños 3/8.

Casi todos los rivales con nombre usan mucho la Segada, que es débil contra el Pase y la Combi. Contra
ellos, pasa el balón.

**Ataque** [b0 `$9E8F`]: en las dos casillas delante de tu portería, la máquina siempre tira. En el resto
del campo elige entre regate, pase o tiro según el jugador y la zona, y solo tira si llega a la portería.
Cuando la rodean, usa la Combi la mitad de las veces si tiene pareja; si no, regatea.

## Tanda de penaltis

[b3 `$C178-$C2FC`.] Cinco tiradores por equipo, alternos; empieza un equipo al azar. Si siguen empatados,
se repite el orden hasta que una ronda decide. El tirador elige un lado y el portero otro; la máquina elige
al azar.

- **El portero va al otro lado:** gol, salvo 1 de cada 8 tiros, que se van fuera.
- **El portero acierta el lado:** gol solo si el Tiro del tirador es más o menos igual o mayor que el Pase
  del portero (el valor de portero que el juego llama «Pase»), y tampoco entra 1 de cada 8.

## Reloj

- Cada parte dura 30:00 en el marcador: 180 unidades de 10 segundos. La prórroga dura 10:00 por parte.
- Cada paso con el balón gasta una unidad. Un tiro o un pase gastan 3, la Combi 8, el Regate 3, y cada
  defensor superado 2 más.
- Tu equipo saca en la primera parte y la máquina en la segunda.
- No hay faltas ni fueras de juego: el juego no los comprueba.

## Contraseña

Las notas de Anne guardan el número de partido, la experiencia de los 8 grupos, el sorteo de la Copa Tecmo,
si Cecil está en el equipo y si Damon ya aprendió el Cañonazo, más una suma de control [codificador b6
`$C606`]. No guardan el nivel (sale de la experiencia) ni el Vigor.

## Curiosidades

- **El corazón de Elvis:** en los últimos 5 minutos de cada parte, el Vigor de Elvis baja a 0, y no
  recupera nada en el descanso [b0 `$A660`, b6 `$D2BA`]. Es el Jun Misugi del *Captain Tsubasa* original,
  que tiene un problema de corazón.
- **Los gemelos:** como rivales (FROGS), Paolo y Marko solo pueden usar el Acróbata. El Tiro Doble y el
  C-Acróbata solo funcionan en tu equipo.
- **Alemania** tiene mejores jugadores sin nombre que **Brasil**, pero Brasil tiene los mejores rivales del
  juego y a Arthur, el mejor portero (Parada 175).
