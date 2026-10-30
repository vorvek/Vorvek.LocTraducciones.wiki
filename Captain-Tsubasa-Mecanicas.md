# Captain Tsubasa: mecánicas del juego

> **Aviso: spoilers.** Esta página explica cómo funciona el juego por dentro y revela los dos torneos: los
> rivales, los jugadores que se unen a tu equipo y los tiros especiales.

Volver a la página del parche: [Captain Tsubasa](Captain-Tsubasa).

Los datos salen del código del juego (la ROM japonesa de *Captain Tsubasa*) y se comprobaron en un emulador
siempre que fue posible. Entre corchetes van algunas direcciones del código para quien quiera comprobarlas:
«b6 `$C146`» es la dirección `$C146` del banco 6. Los nombres son los de esta traducción: Vigor, Pase,
Regate, Tiro, Segada, Marca y Corte; en los porteros, Parada, Puños y Pase. En defensa, las órdenes son
Segada, Corte, Marcaje y Quieto.

El nivel es el que muestra la pantalla del equipo (de 1 a 32).

*Tecmo Cup - Football Game* es este mismo juego con otros nombres: el código y las tablas son iguales. La
página [Tecmo Cup - Football Game: mecánicas del juego](Tecmo-Cup-Football-Game-Mecanicas) da los mismos
valores con los nombres de esa versión.

## Contenido

- [Vigor](#vigor)
- [Cómo se decide un duelo](#cómo-se-decide-un-duelo)
- [El campo por casillas](#el-campo-por-casillas)
- [Tiros](#tiros)
- [Experiencia y niveles](#experiencia-y-niveles)
- [Estadísticas de tu equipo](#estadísticas-de-tu-equipo)
- [Tu equipo](#tu-equipo)
- [Los torneos](#los-torneos)
- [Equipos rivales](#equipos-rivales)
- [Cómo juega la máquina](#cómo-juega-la-máquina)
- [Tanda de penaltis](#tanda-de-penaltis)
- [Reloj](#reloj)
- [Contraseña](#contraseña)
- [Curiosidades](#curiosidades)

## Vigor

Cada jugador de tu equipo tiene un Vigor máximo de 800 en el nivel 1, que sube hasta 1000 en el nivel 32
(800 + 200 × (nivel − 1) / 31, igual para todos, también para los porteros). Al empezar cada partido, todos
tienen el Vigor al máximo.

### Coste de cada acción

| Acción | Vigor |
|---|---|
| Tiro, Volea, Cabezazo, Plancha, Chilena | 80 |
| Tiro gemelo | 120 |
| Tiro con efecto, Tiro de navaja, Tiro del águila, Tiro del halcón, Catapulta, Tiro combinado | 200 |
| Tigre Gemelo | 250 |
| Tiro del Tigre | 300 |
| Neo Tigre | 380 |
| Pase | 30 |
| Combi | 60 |
| Regate con rivales encima | 40 |
| Regate sin nadie cerca | 0 |
| Correr con el balón | 3 por paso |
| Segada | 50 |
| Marcaje | 30 |
| Corte | 25 |
| Quieto | 0 |
| Portero: Parada | 20 |
| Portero: Puños | 40 |
| Portero: Salto (solo Warner) | 200 |

[Tiros: tabla b0 `$9C46`. Pase, Combi y Regate: b0 `$8FDC-$8FE6`. Defensa y portero: tabla b0 `$9C6A`.]

Moverse sin el balón no cuesta nada.

**Los rivales no gastan Vigor.** Su Vigor está siempre a 0 y el juego no les cobra ninguna acción, así que
pueden usar sus tiros especiales todas las veces que quieran [b0 `$86A8`].

### Recuperación

- +1 a cada jugador cada 50 segundos de reloj (36 por cada parte).
- En el descanso: + 1/4 del valor máximo.
- Antes de la prórroga: + 1/2 del valor máximo.
- Julian es una excepción (ver [Curiosidades](#curiosidades)).

### Vigor bajo

- **Tiro y Combi:** si no tienes Vigor suficiente, no puedes usarlos.
- **Pase y Regate:** se hacen igual y el Vigor queda en 0. Un Regate con el Vigor a 0 vale la cuarta parte.
- **Defensa y portero:** se hacen igual, el Vigor queda en 0 y el valor del jugador baja a la cuarta parte
  en ese duelo [b0 `$8C89`].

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
  - **Marcaje** no es débil contra nada.
- En el 3 % de los casos (solo si la acción no es débil) el defensor tiene **suerte**: suma su valor entero.
- **Quieto** no entra en el duelo.

### Resultado

Cociente = Ataque / Defensa [b0 `$8AE1`, tabla `$9C17`]:

| Cociente | Resultado |
|---|---|
| 160 o más | El atacante pasa limpio. |
| 96-159 | El atacante pasa, pero el balón pierde un poco de fuerza. |
| 64-95 | Balón suelto. Con Marcaje, cuenta como si el defensor ganara. |
| menos de 64 | Gana el defensor. Con Segada o Corte, se queda el balón. Con Marcaje, detiene la acción: el atacante conserva el balón y elige otra vez. |

El primer defensor que para el balón termina el duelo; los demás no actúan. Un defensor superado queda
fuera de la jugada un rato (Marcaje 170 s, Corte 120 s, Segada 220 s en el reloj del juego).

Con valores iguales, el cociente medio sale alrededor de 77: lo normal es un balón suelto. Para pasar limpio
con regularidad hace falta más o menos el doble de valor que el defensor, o que el defensor use una acción
débil. Contra un rival que casi siempre hace Segada, pasa el balón (ver [Cómo juega la
máquina](#cómo-juega-la-máquina)).

### Tiro contra el portero

Si el tiro llega a la portería, el portero hace Parada o Puños (Warner también tiene Salto) [b0
`$9146-$9334`]:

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

- **Portero fuera de la jugada:** después de un balón suelto o de unos Puños, el portero queda fuera de la
  jugada 1 de cada 4 veces, y el siguiente tiro tiene esa ventaja de +24.
- **Cansancio del portero:** se reinicia en cada saque desde el centro. Cada tiro desde el último tercio del
  campo lo cansa (los tiros especiales, más). A partir de unos 11 disparos normales seguidos sin gol, cada
  tiro da más ventaja al tirador.
- **Alcance:** depende de la distancia de la casilla y del nivel del tirador (ver [Distancia a la
  portería](#distancia-a-la-portería)). Desde más lejos, el balón se queda corto.

## El campo por casillas

El juego no usa el campo dibujado, sino una rejilla de 10 × 6 casillas de 16 × 16 píxeles: 160 × 96 píxeles
en total, la misma escala que el mapa del menú de pase [b0 `$AAAD`]. Los jugadores y el balón se mueven
píxel a píxel, pero muchas reglas solo miran la casilla. El equipo que ataca juega siempre hacia la derecha:
cuando ataca la máquina, el juego le da la vuelta al campo [b0 `$AA9C`], así que estos mapas sirven para los
dos equipos. Casi todas las reglas tratan igual las dos bandas.

### Distancia a la portería

![Distancia de cada casilla a la portería rival](images/tsubasa-campo-distancia.png)

Cada casilla tiene una distancia de 1 (boca de gol) a 10 [tabla b0 `$9C37`]. Sirve para dos cosas:

- **Ventaja del tirador contra el portero:** −6 por cada punto de distancia (ver [Tiro contra el
  portero](#tiro-contra-el-portero)).
- **Alcance:** el balón avanza un punto de distancia por paso y cada paso gasta uno de alcance [b0
  `$9158`]. El tirador tiene (nivel − 1, máximo 7) + 4 de alcance, así que tu tiro llega a la portería
  desde una distancia de hasta alcance + 1: 5 en el nivel 1, 6 en el nivel 2, y todo el campo desde el
  nivel 6. Si no llega, el balón se queda corto. La máquina es más prudente: solo tira si su alcance llega a
  la distancia de la casilla [b0 `$9F4E`].

### Ángulo del tiro

![Zonas donde un tiro vale la mitad](images/tsubasa-campo-angulo.png)

El juego mide la dirección desde el balón hasta el centro de la casilla del portero rival (puntos
amarillos). Si esa dirección se separa del eje del campo unos 44° o más, el tiro vale la mitad [b0 `$9B21`,
tabla `$BB75`]. El punto de mira es la casilla del portero si el tirador está rodeado, y la casilla de al
lado (la otra fila de la boca de gol) si no lo está. Como el balón se mueve píxel a píxel, la línea cruza las
casillas:

- **Rojo:** el tiro vale la mitad en los dos casos.
- **Amarillo:** vale la mitad solo en uno de los dos (según si el tirador está rodeado).
- **Verde:** el tiro vale entero.
- Las dos casillas de la boca de gol (marco azul) nunca dividen el tiro.

### Centros

![Casillas de los centros](images/tsubasa-campo-centros.png)

Un pase solo puede ir por alto si sale de una casilla **P** (las dos casillas de cada banda junto a la línea
de fondo rival) hacia un compañero que está en una casilla **R**, delante de la portería [b0 `$95EF`].
Entonces es un centro: alto el 13 % de las veces para tu equipo (la mitad de las veces para la máquina) y
bajo el resto. Con un centro bajo, el que lo recibe puede rematar de Volea o de Plancha; con uno alto, de
Cabezazo o de Chilena. Cualquier otro pase va por el suelo, y el que lo recibe solo puede usar los tiros de
balón por el suelo.

### Zonas

![Tercios, filas y zonas especiales](images/tsubasa-campo-zonas.png)

- **Tercios** (Propio, Medio y Ataque) [b0 `$A653`]: la máquina decide su ataque según el tercio y, en el
  tercio de ataque, según la fila: **B** banda, **I** intermedia, **C** centro (ver [Cómo juega la
  máquina](#cómo-juega-la-máquina)). Los tiros desde el tercio de ataque cansan al portero.
- **Boca de gol** (marco amarillo): desde aquí la máquina siempre tira, y el ángulo nunca divide el tiro.
- **Zona del Neo Tigre** (casillas **N** y la boca de gol) [b0 `$9E2C`]: Lenders tiene que fallar el Tiro
  del Tigre desde aquí para aprender el Neo Tigre.

## Tiros

### Potencia

La potencia de un tiro sale de una sola tabla, que sube un 10 % por paso [b7 `$E365`]:

| Índice | 0-11 | 12-23 | 24-35 | 36-47 |
|---|---|---|---|---|
| Potencia | 7 8 8 9 10 10 11 13 14 15 17 18 | 20 22 24 26 29 32 35 38 41 45 50 54 | 60 65 71 78 85 94 102 112 122 133 144 160 | 175 191 209 229 248 249 250 251 252 253 254 255 |

**Índice = (nivel − 1) + bonus de tiro del personaje (máximo 31) + bonus del tiro.** El Tiro tiene bonus 0,
así que su potencia es el «Tiro» de la pantalla del equipo.

Bonus de tiro de los personajes [b7 `$E2F8`]: Lenders 6; Oliver, Tom y Julian 5; Jason, James, Callaham y
Everett 3; Mason, Diamond, Bruce y Peterson 2; Carter, Denver, Yuma y Bright 1; los demás 0.

| Tiro | Bonus | Vigor | Quién | Cuándo |
|---|---|---|---|---|
| Tiro | 0 | 80 | todos | balón por el suelo |
| Volea | +1 | 80 | todos | centro bajo |
| Cabezazo | +1 | 80 | todos | centro alto |
| Plancha | +2 | 80 | Oliver, Tom, Lenders, Callaham, Julian, Diamond, Bruce, Cramer, Winters, Mellow, Warner | centro bajo |
| Chilena | +4 | 80 | Oliver, Tom, Lenders, Callaham, Julian | centro alto |
| Tiro con efecto | +5 | 200 | Oliver | balón por el suelo; desde el nivel 3 |
| Tiro del halcón | +5 | 200 | Everett | balón por el suelo |
| Tiro de navaja | +6 | 200 | Peterson | balón por el suelo |
| Tiro del águila | +6 | 200 | Callaham | balón por el suelo |
| Tiro del Tigre | +6 | 300 | Lenders | balón por el suelo |
| Catapulta | +6 | 200 | Jason, James | centro; los dos gemelos en tu equipo, sin Yuma |
| Tiro gemelo | +7 | 120 | Oliver y Tom; Jason y James | centro; la pareja en tu equipo |
| Tiro combinado | +9 | 200 | Jason, James | centro; los gemelos y Yuma en tu equipo |
| Neo Tigre | +10 | 380 | Lenders | cuando lo aprende (ver abajo) |
| Tigre Gemelo | +13 | 250 | Oliver | durante unos minutos (ver abajo) |

[Bonus: b7 `$E314`. Quién: listas b3 `$FD68`; condiciones b3 `$C461`.]

Solo los rivales tienen el Tiro deslizante (Pierre, +2), el Cañonazo (Napoleón, +2) y el Tiro de fuego
(Schneider, +4). Diaz también tiene el Tiro con efecto.

Ejemplo: Oliver en el nivel 20 tiene índice 19 + 5 = 24. Su Tiro vale 60, su Tiro con efecto 94 (índice 29)
y su Tigre Gemelo 191 (índice 37). Lenders en el nivel 20: Tiro 65, Tiro del Tigre 112 y Neo Tigre 160.

**Centros:** un pase va por alto solo si sale desde una banda junto a la línea de fondo rival hacia un
compañero delante de la portería (ver [Centros](#centros)). Para tu equipo, el centro es alto el 13 % de
las veces y bajo el resto; para la máquina, alto la mitad de las veces [b0 `$95EF`].

### Tiros que se desbloquean

- **Tiro con efecto (Oliver):** desde el nivel 3 (120 puntos de experiencia) [b3 `$C490`].
- **Neo Tigre (Lenders):** con Lenders en tu equipo y en el nivel 12 o más, Lenders tiene que fallar dos veces
  el Tiro del Tigre (sin gol y sin dar en el poste) en el mismo partido, desde la zona de delante de la
  portería. Al terminar ese
  partido sale una escena y desde entonces lo tiene siempre. La contraseña lo guarda [b0 `$93CB`, b4
  `$C050`].
- **Tigre Gemelo (Oliver):** con Oliver en el nivel 14 o más y Lenders en el campo, después de tres tiros
  especiales de tu equipo sin gol en el mismo partido. Dura 5 minutos de reloj y desaparece al usarlo o
  cuando tu equipo marca [b0 `$9405`, `$873B`].
- **Parejas:** el juego mira al empezar cada partido quién está en el campo [b3 `$C38F`]. Oliver y Tom
  juntos: Tiro gemelo y Combi. Jason y James juntos: Tiro gemelo y Catapulta; con Yuma también en tu equipo,
  Tiro combinado en lugar de Catapulta. Oliver y Lenders juntos: permiten el Tigre Gemelo.
- **Combi:** solo aparece cuando el jugador con el balón está rodeado y es de una pareja. En tu equipo, solo
  Oliver y Tom. En la máquina, los gemelos (Hotdog) y la pareja Pierre y Napoleón [b0 `$A352`].

## Experiencia y niveles

### Grupos

La experiencia no es de cada jugador: es de 8 grupos. Todos los jugadores de un grupo tienen el mismo nivel
[b6 `$CF73`, b3 `$FF6D`].

| Grupo | Torneo nacional (Newteam) | Torneo de Francia (Japón) |
|---|---|---|
| 1 | Oliver | Oliver |
| 2 | Mason | Callaham |
| 3 | Carter | Lenders |
| 4 | Diamond | Warner |
| 5 | Bruce | Tom, Julian, Benji |
| 6 | Denver | Diamond |
| 7 | Crocker | Mason, Carter, Denver, Crocker, Mellow |
| 8 | Vance, Newman, Cramer, Ship | Bruce, Peterson, Jason, James, Yuma, Winters, Bright, Everett |

Después de la final del torneo nacional, los grupos nuevos copian experiencia de los antiguos [b6 `$D352`]:
los grupos 2-5 empiezan con la experiencia de Oliver, el grupo 6 con la de Diamond, el grupo 7 con la de
Mason y el grupo 8 con la de Bruce. Por eso Carter, Denver y Crocker pasan al nivel de Mason. Vance, Newman,
Cramer y Ship dejan el equipo.

### Experiencia al final del partido

Al acabar cada partido, **los 8 grupos** reciben M puntos si ganas o empatas, o M / 4 si pierdes, aunque sus
jugadores no hayan jugado [b6 `$D389`]. La tanda de penaltis cuenta para el resultado. Un partido perdido y
repetido también da experiencia.

| Rival | M | Rival | M |
|---|---|---|---|
| Nishiki | 44 | Malasia, Canadá | 240 |
| Majestic | 52 | Bélgica, Portugal | 300 |
| Army | 84 | Tojú (amistoso) | 300 |
| Hotdog | 96 | España | 360 |
| Muppet | 100 | Inglaterra, Polonia | 400 |
| Hirado | 112 | Uruguay | 480 |
| Flynet | 132 | Italia | 500 |
| Tojú (final) | 140 | Argentina | 540 |
| | | Francia | 600 |
| | | Alemania | 640 |

### Experiencia durante el partido

Solo para tu equipo, y solo al grupo del jugador que hace la acción [b3 `$FEC9`]:

| Acción | Puntos base según la clase del jugador (0 / 1 / 2 / 3 / 4) |
|---|---|
| Marcar un gol | 44 / 20 / 22 / 29 / 24 |
| Parar un tiro (portero) o recuperar el balón (defensor) | 10 / 3 / 4 / 5 / 3 |

**Puntos = base × M / 256** (máximo 255). Clases: en el torneo nacional todos son de clase 0, salvo Vance,
Newman, Cramer y Ship (clase 4). En el Torneo de Francia: clase 0 Oliver, Diamond, Callaham, Lenders y
Warner; clase 1 Bruce, Peterson, Jason, James, Yuma, Winters, Bright y Everett; clase 2 Mason, Carter,
Denver, Crocker y Mellow; clase 3 Tom, Julian y Benji.

Un gol de Oliver contra Alemania da 44 × 640 / 256 = 110 puntos.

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

[b6 `$CF34`, `$CE13`.] El juego calcula los niveles al volver a la pantalla del entrenador después de cada
partido, y el entrenador nombra a los jugadores que han mejorado. No hay límite: un grupo puede subir
varios niveles de una vez. Los valores nuevos se usan desde el partido siguiente.

## Estadísticas de tu equipo

El juego no guarda las estadísticas: las calcula cada vez a partir del nivel. No hay nada al azar. Todos los
personajes usan las mismas curvas; cada uno tiene un **bonus de niveles** en algunas estadísticas [b0
`$ABC4`, tablas b7 `$DDF8`, `$E238`].

**Nivel efectivo = nivel + bonus (máximo 32).**

| Personaje | Pase | Regate | Tiro | Segada | Marca | Corte |
|---|---|---|---|---|---|---|
| Oliver | +8 | +8 | +5 | +4 | +4 | +4 |
| Mason | 0 | 0 | +2 | 0 | 0 | 0 |
| Carter | +1 | +2 | +1 | 0 | 0 | 0 |
| Diamond | +2 | 0 | +2 | 0 | 0 | 0 |
| Bruce | 0 | 0 | +2 | +3 | 0 | +2 |
| Denver | 0 | 0 | +1 | +1 | +1 | +1 |
| Vance, Newman, Cramer, Ship | 0 | 0 | 0 | 0 | 0 | 0 |
| Peterson | 0 | +2 | +2 | +6 | +2 | 0 |
| Jason, James | +1 | +2 | +3 | 0 | 0 | 0 |
| Yuma | 0 | 0 | +1 | +6 | 0 | +4 |
| Winters | +1 | +3 | 0 | 0 | 0 | 0 |
| Callaham | +2 | +5 | +3 | +4 | +5 | +4 |
| Lenders | +2 | +6 | +6 | +10 | 0 | 0 |
| Mellow | +2 | +3 | 0 | 0 | 0 | 0 |
| Bright | +1 | +1 | +1 | +1 | 0 | 0 |
| Tom | +8 | +8 | +5 | +4 | +1 | +4 |
| Julian | +8 | +8 | +5 | +12 | +7 | +15 |
| Everett | +1 | +2 | +3 | 0 | 0 | 0 |

| Portero | Pase | Parada | Puños |
|---|---|---|---|
| Crocker | 0 | 0 | 0 |
| Warner | +15 | +3 | +3 |
| Benji | +15 | +12 | +12 |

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
| Oliver | 17/44/115/153 | 17/44/115/153 | 10/26/65/112 | 13/34/88/172 | 7/18/49/95 | 13/34/88/172 |
| Mason | 8/20/53/153 | 8/20/53/153 | 8/20/50/112 | 9/23/60/172 | 5/12/33/95 | 9/23/60/172 |
| Carter | 9/22/59/153 | 9/25/65/153 | 8/18/45/112 | 9/23/60/172 | 5/12/33/95 | 9/23/60/172 |
| Diamond | 9/25/65/153 | 8/20/53/153 | 8/20/50/112 | 9/23/60/172 | 5/12/33/95 | 9/23/60/172 |
| Bruce | 8/20/53/153 | 8/20/53/153 | 8/20/50/112 | 11/31/80/172 | 5/12/33/95 | 10/28/71/172 |
| Denver | 8/20/53/153 | 8/20/53/153 | 8/18/45/112 | 9/25/66/172 | 5/14/37/95 | 10/25/66/172 |
| Vance, Newman, Cramer, Ship | 8/20/53/153 | 8/20/53/153 | 7/17/41/112 | 9/23/60/172 | 5/12/33/95 | 9/23/60/172 |
| Peterson | 8/20/53/153 | 9/25/65/153 | 8/20/50/112 | 15/41/107/172 | 6/15/40/95 | 9/23/60/172 |
| Jason, James | 9/22/59/153 | 9/25/65/153 | 9/22/54/112 | 9/23/60/172 | 5/12/33/95 | 9/23/60/172 |
| Yuma | 8/20/53/153 | 8/20/53/153 | 8/18/45/112 | 15/41/107/172 | 5/12/33/95 | 13/34/88/172 |
| Winters | 9/22/59/153 | 10/27/71/153 | 7/17/41/112 | 9/23/60/172 | 5/12/33/95 | 9/23/60/172 |
| Callaham | 9/25/65/153 | 12/33/86/153 | 9/22/54/112 | 13/34/88/172 | 8/20/54/95 | 13/34/88/172 |
| Lenders | 9/25/65/153 | 14/36/95/153 | 11/29/71/112 | 23/60/157/172 | 5/12/33/95 | 9/23/60/172 |
| Mellow | 9/25/65/153 | 10/27/71/153 | 7/17/41/112 | 9/23/60/172 | 5/12/33/95 | 9/23/60/172 |
| Bright | 9/22/59/153 | 8/22/59/153 | 8/18/45/112 | 9/25/66/172 | 5/12/33/95 | 9/23/60/172 |
| Tom | 17/44/115/153 | 17/44/115/153 | 10/26/65/112 | 13/34/88/172 | 5/14/37/95 | 13/34/88/172 |
| Julian | 17/44/115/153 | 17/44/115/153 | 10/26/65/112 | 28/71/172/172 | 9/25/65/95 | 37/97/172/172 |
| Everett | 9/22/59/153 | 9/25/65/153 | 9/22/54/112 | 9/23/60/172 | 5/12/33/95 | 9/23/60/172 |

| Portero | Pase | Parada | Puños |
|---|---|---|---|
| Crocker | 12/42/111/255 | 9/23/60/172 | 11/28/74/211 |
| Warner | 69/211/255/255 | 11/31/80/172 | 14/37/98/211 |
| Benji | 69/211/255/255 | 28/73/172/172 | 34/89/211/211 |

## Tu equipo

- **Torneo nacional (Newteam):** Oliver, Mason, Carter, Diamond, Bruce, Denver, Crocker (portero), Vance,
  Newman, Cramer y Ship. Son 11 justos: no hay banquillo.
- **Después de la final del torneo nacional:** se unen Peterson, Jason, James, Yuma, Winters, Callaham,
  Lenders, Mellow, Warner (portero), Bright, Julian (que hasta entonces entrenaba al equipo) y Everett. Se
  van Vance, Newman, Cramer y Ship. En el amistoso empiezan en el banquillo Mason, Carter, Diamond, Bruce,
  Crocker, Mellow, Bright y Julian.
- **Tom:** se une si lo encuentras en la búsqueda por París, que sale después del amistoso y después de cada
  partido del Torneo de Francia mientras no lo hayas encontrado. Puede jugar desde el primer partido del
  grupo. Llega con la experiencia de su grupo (la de Julian), no en el nivel 1.
- **Benji (portero):** solo está en la plantilla en la final contra Alemania, y empieza en el banquillo:
  tienes que hacer tú el cambio.

## Los torneos

### Orden de los partidos

| Partido | Rival |
|---|---|
| Torneo nacional, rondas 1-6 | Nishiki, Majestic, Army, Hotdog, Muppet, Hirado |
| Torneo nacional, semifinal | Flynet |
| Torneo nacional, final | Tojú |
| Amistoso (ya como Japón) | Tojú, con otro equipo sin estrellas |
| Torneo de Francia, grupo (rondas 1-4) | 2 equipos de {Argentina, Uruguay, Italia} y 2 de {Inglaterra, Bélgica, Portugal, España, Polonia, Malasia, Canadá}, por sorteo |
| Torneo de Francia, ronda 5 | el equipo de {Argentina, Uruguay, Italia} que no salió en el sorteo |
| Torneo de Francia, semifinal | Francia |
| Torneo de Francia, final | Alemania |

[Contador de partidos `$064F`; rivales b5 `$D42F`; sorteo b6 `$C146`.] El sorteo tiene dos bombos: el
primero con Argentina, Uruguay e Italia, y el segundo con los otros siete equipos. Cuenta el sorteo de la
pantalla del entrenador antes del amistoso, y la contraseña lo guarda. Con los dos equipos de cada bombo en
el orden de la tabla, el grupo se juega así: ronda 1, el primero del segundo bombo; ronda 2, el segundo del
primer bombo; ronda 3, el segundo del segundo bombo; ronda 4, el primero del primer bombo. Los otros cinco
equipos del segundo bombo no salen en esa partida.

En el grupo, una victoria vale 2 puntos y un empate 1; los empates en puntos se deciden por la diferencia de
goles y después por los goles a favor. Los otros partidos del grupo no se juegan: el juego tiene sus
resultados escritos de antemano [b6 `$CEF0`].

### Derrotas

Después de una derrota vuelves a la pantalla del entrenador y repites [b6 `$D318`]. No hay fin de partida.

- **Torneo nacional:** los partidos van por parejas (rondas 1-2, 3-4, 5-6, semifinal-final). Si pierdes,
  vuelves al primer partido de la pareja: perder la ronda 2 significa jugar otra vez contra el Nishiki. Si
  pierdes la final, repites también la semifinal.
- **Amistoso:** se repite.
- **Grupo del Torneo de Francia:** las derrotas no se repiten. Si al final de los 4 partidos quedas tercero
  o peor, repites el grupo entero contra los mismos rivales.
- **Ronda 5, semifinal y final del Torneo de Francia:** si pierdes, vuelves a la ronda 5.

### Empates

- Rondas 1-6 y semifinal del torneo nacional: tanda de penaltis directamente.
- Final del torneo nacional: prórroga de 2 × 10 minutos. Si sigue el empate, el partido termina así y
  cuenta como victoria: el título se comparte y el final cambia (ver [Curiosidades](#curiosidades)).
- Amistoso y grupo del Torneo de Francia: el empate se queda.
- Ronda 5, semifinal y final del Torneo de Francia: prórroga y, si sigue el empate, penaltis.

Un empate nunca cuenta como derrota: para pasar de ronda basta con no perder [b6 `$D46D`, b0 `$8218`].

## Equipos rivales

Valores de cada jugador rival. Los jugadores sin nombre van por número. Los rivales no usan niveles como tu
equipo: cada uno tiene una fila fija de la tabla de estadísticas. Entre paréntesis, la potencia de cada tiro
especial. Los rivales no gastan Vigor. El juego nunca muestra estos valores: los recuadros del partido solo
muestran a tus jugadores.

### Nishiki (Torneo nacional, ronda 1)

| Jugador | Pos. | Pase | Regate | Tiro | Segada | Marca | Corte | Tiros especiales (potencia) |
|---|---|---|---|---|---|---|---|---|
| Nº 2, 3, 4, 5 | DF | 8 | 8 | 7 | 9 | 5 | 9 |  |
| Nº 6, 8, 10 | MF | 8 | 8 | 7 | 8 | 5 | 8 |  |
| Nº 7, 9, 11 | FW | 8 | 8 | 7 | 8 | 5 | 8 |  |

Portero: Parada 9, Puños 11, Pase 12.

### Majestic (Torneo nacional, ronda 2)

| Jugador | Pos. | Pase | Regate | Tiro | Segada | Marca | Corte | Tiros especiales (potencia) |
|---|---|---|---|---|---|---|---|---|
| **Eagles** (nº 9) | FW | 10 | 9 | 11 | 11 | 6 | 11 |  |
| **Hilton** (nº 10) | MF | 11 | 11 | 8 | 11 | 5 | 11 |  |
| Nº 2, 3, 4, 5 | DF | 8 | 8 | 7 | 9 | 5 | 9 |  |
| Nº 6, 8 | MF | 8 | 8 | 7 | 9 | 5 | 9 |  |
| Nº 7, 11 | FW | 8 | 8 | 7 | 9 | 5 | 9 |  |

Portero: Parada 9, Puños 12, Pase 13.

### Army (Torneo nacional, ronda 3)

| Jugador | Pos. | Pase | Regate | Tiro | Segada | Marca | Corte | Tiros especiales (potencia) |
|---|---|---|---|---|---|---|---|---|
| **Peterson** (nº 4) | DF | 11 | 14 | 11 | 21 | 5 | 11 | Tiro de navaja 15 |
| Nº 2, 3, 5 | DF | 11 | 11 | 10 | 13 | 7 | 13 |  |
| Nº 6, 8, 10 | MF | 10 | 10 | 9 | 11 | 6 | 11 |  |
| Nº 7, 9, 11 | FW | 9 | 9 | 8 | 10 | 6 | 10 |  |

Portero: Parada 13, Puños 16, Pase 17.

### Hotdog (Torneo nacional, ronda 4)

| Jugador | Pos. | Pase | Regate | Tiro | Segada | Marca | Corte | Tiros especiales (potencia) |
|---|---|---|---|---|---|---|---|---|
| **Jason** (nº 9) | FW | 17 | 17 | 10 | 19 | 8 | 14 | Catapulta 17 |
| **James** (nº 10) | MF | 17 | 17 | 10 | 19 | 8 | 14 | Catapulta 17 |
| Nº 2, 3, 4, 5 | DF | 12 | 12 | 10 | 14 | 8 | 14 |  |
| Nº 6, 8 | MF | 12 | 12 | 10 | 14 | 8 | 14 |  |
| Nº 7, 11 | FW | 10 | 10 | 9 | 11 | 6 | 11 |  |

Portero: Parada 14, Puños 17, Pase 19.

### Muppet (Torneo nacional, ronda 5)

| Jugador | Pos. | Pase | Regate | Tiro | Segada | Marca | Corte | Tiros especiales (potencia) |
|---|---|---|---|---|---|---|---|---|
| Nº 2, 3, 4, 5 | DF | 12 | 12 | 10 | 14 | 8 | 14 |  |
| Nº 6, 8, 10 | MF | 12 | 12 | 10 | 14 | 8 | 14 |  |
| Nº 7, 9, 11 | FW | 14 | 14 | 11 | 15 | 8 | 15 |  |

Portero: Parada 15, Puños 19, Pase 21.

### Hirado (Torneo nacional, ronda 6)

| Jugador | Pos. | Pase | Regate | Tiro | Segada | Marca | Corte | Tiros especiales (potencia) |
|---|---|---|---|---|---|---|---|---|
| **Yuma** (nº 5) | DF | 20 | 22 | 18 | 25 | 13 | 17 |  |
| **Winters** (nº 9) | FW | 17 | 20 | 18 | 21 | 13 | 17 | Plancha 15 |
| Nº 2, 3, 4 | DF | 15 | 15 | 13 | 17 | 9 | 17 |  |
| Nº 6, 8, 10 | MF | 17 | 17 | 14 | 19 | 10 | 19 |  |
| Nº 7, 11 | FW | 15 | 15 | 13 | 17 | 9 | 17 |  |

Portero: Parada 17, Puños 21, Pase 23.

### Flynet (Torneo nacional, semifinal)

| Jugador | Pos. | Pase | Regate | Tiro | Segada | Marca | Corte | Tiros especiales (potencia) |
|---|---|---|---|---|---|---|---|---|
| **Callaham** (nº 10) | MF | 27 | 27 | 18 | 28 | 26 | 28 | Plancha 17, Chilena 20, Tiro del águila 24 |
| Nº 2, 3, 4, 5 | DF | 18 | 18 | 15 | 21 | 11 | 21 |  |
| Nº 6, 8 | MF | 15 | 15 | 13 | 17 | 9 | 17 |  |
| Nº 7, 9, 11 | FW | 15 | 15 | 13 | 17 | 9 | 17 |  |

Portero: Parada 23, Puños 28, Pase 42.

### Tojú (Torneo nacional, final)

| Jugador | Pos. | Pase | Regate | Tiro | Segada | Marca | Corte | Tiros especiales (potencia) |
|---|---|---|---|---|---|---|---|---|
| **Lenders** (nº 9) | FW | 27 | 40 | 20 | 48 | 12 | 41 | Plancha 20, Chilena 24, Tiro del Tigre 29 |
| **Mellow** (nº 10) | MF | 22 | 22 | 13 | 21 | 13 | 21 | Plancha 13 |
| **Bright** (nº 11) | FW | 25 | 25 | 20 | 28 | 15 | 28 |  |
| Nº 2, 3, 4, 5 | DF | 14 | 14 | 11 | 15 | 8 | 15 |  |
| Nº 6, 8 | MF | 14 | 14 | 11 | 15 | 8 | 15 |  |
| Nº 7 | FW | 14 | 14 | 11 | 15 | 8 | 15 |  |

Portero: **Warner**, Parada 37, Puños 45, Pase 69.

### Tojú (amistoso, ya como Japón)

| Jugador | Pos. | Pase | Regate | Tiro | Segada | Marca | Corte | Tiros especiales (potencia) |
|---|---|---|---|---|---|---|---|---|
| Nº 2, 3, 4, 5 | DF | 18 | 18 | 15 | 21 | 11 | 21 |  |
| Nº 6, 8, 10 | MF | 18 | 18 | 15 | 21 | 11 | 21 |  |
| Nº 7, 9, 11 | FW | 22 | 22 | 18 | 25 | 14 | 25 |  |

Portero: Parada 23, Puños 28, Pase 42.

### Argentina (ARG) (Torneo de Francia: grupo o ronda 5)

| Jugador | Pos. | Pase | Regate | Tiro | Segada | Marca | Corte | Tiros especiales (potencia) |
|---|---|---|---|---|---|---|---|---|
| **Pascal** (nº 9) | FW | 71 | 71 | 45 | 45 | 47 | 60 |  |
| **Diaz** (nº 10) | MF | 86 | 115 | 65 | 88 | 62 | 80 | Plancha 65, Chilena 78, Tiro con efecto 85 |
| Nº 2, 3, 4, 5 | DF | 44 | 44 | 35 | 50 | 27 | 50 |  |
| Nº 6, 8 | MF | 44 | 44 | 35 | 50 | 27 | 50 |  |
| Nº 7, 11 | FW | 48 | 48 | 38 | 55 | 30 | 55 |  |

Portero: Parada 66, Puños 81, Pase 122.

### Uruguay (URU) (Torneo de Francia: grupo o ronda 5)

| Jugador | Pos. | Pase | Regate | Tiro | Segada | Marca | Corte | Tiros especiales (potencia) |
|---|---|---|---|---|---|---|---|---|
| **Victorino** (nº 9) | FW | 44 | 65 | 65 | 50 | 38 | 50 |  |
| Nº 2, 3, 4, 5 | DF | 44 | 44 | 35 | 50 | 27 | 50 |  |
| Nº 6, 8, 10 | MF | 44 | 44 | 35 | 50 | 27 | 50 |  |
| Nº 7, 11 | FW | 44 | 59 | 45 | 50 | 32 | 41 |  |

Portero: Parada 66, Puños 81, Pase 122.

### Italia (ITA) (Torneo de Francia: grupo o ronda 5)

| Jugador | Pos. | Pase | Regate | Tiro | Segada | Marca | Corte | Tiros especiales (potencia) |
|---|---|---|---|---|---|---|---|---|
| Nº 2, 3, 4, 5 | DF | 44 | 44 | 35 | 50 | 27 | 50 |  |
| Nº 6, 8, 10 | MF | 44 | 44 | 35 | 50 | 27 | 50 |  |
| Nº 7, 9, 11 | FW | 44 | 59 | 45 | 50 | 32 | 41 |  |

Portero: **Hernández**, Parada 117, Puños 144, Pase 232.

### Inglaterra (ING) (Torneo de Francia: grupo)

| Jugador | Pos. | Pase | Regate | Tiro | Segada | Marca | Corte | Tiros especiales (potencia) |
|---|---|---|---|---|---|---|---|---|
| **Montgomery** (nº 4) | DF | 48 | 48 | 54 | 80 | 42 | 55 |  |
| **Lineker** (nº 9) | FW | 48 | 48 | 54 | 50 | 32 | 41 |  |
| Nº 2, 3, 5 | DF | 44 | 44 | 35 | 50 | 27 | 50 |  |
| Nº 6, 8, 10 | MF | 44 | 59 | 45 | 50 | 32 | 41 |  |
| Nº 7, 11 | FW | 44 | 59 | 45 | 50 | 32 | 41 |  |

Portero: Parada 34, Puños 41, Pase 62.

### Bélgica (BEL) (Torneo de Francia: grupo)

| Jugador | Pos. | Pase | Regate | Tiro | Segada | Marca | Corte | Tiros especiales (potencia) |
|---|---|---|---|---|---|---|---|---|
| Nº 2, 3, 4, 5 | DF | 33 | 33 | 26 | 37 | 20 | 37 |  |
| Nº 6, 8, 10 | MF | 33 | 33 | 26 | 37 | 20 | 37 |  |
| Nº 7, 9, 11 | FW | 44 | 44 | 35 | 50 | 27 | 50 |  |

Portero: Parada 45, Puños 55, Pase 83.

### Portugal (POR) (Torneo de Francia: grupo)

| Jugador | Pos. | Pase | Regate | Tiro | Segada | Marca | Corte | Tiros especiales (potencia) |
|---|---|---|---|---|---|---|---|---|
| **Sharana** (nº 10) | MF | 48 | 48 | 38 | 55 | 30 | 55 |  |
| Nº 2, 3, 4, 5 | DF | 48 | 48 | 34 | 37 | 29 | 37 |  |
| Nº 6, 8 | MF | 48 | 48 | 34 | 37 | 29 | 37 |  |
| Nº 7, 9, 11 | FW | 48 | 48 | 34 | 37 | 29 | 37 |  |

Portero: Parada 45, Puños 55, Pase 83.

### España (ESP) (Torneo de Francia: grupo)

| Jugador | Pos. | Pase | Regate | Tiro | Segada | Marca | Corte | Tiros especiales (potencia) |
|---|---|---|---|---|---|---|---|---|
| **Argos** (nº 7) | FW | 53 | 71 | 45 | 37 | 29 | 26 |  |
| Nº 2, 3, 4, 5 | DF | 36 | 36 | 29 | 41 | 22 | 41 |  |
| Nº 6, 8, 10 | MF | 36 | 36 | 29 | 41 | 22 | 41 |  |
| Nº 9, 11 | FW | 44 | 59 | 45 | 50 | 32 | 41 |  |

Portero: Parada 41, Puños 50, Pase 75.

### Polonia (POL) (Torneo de Francia: grupo)

| Jugador | Pos. | Pase | Regate | Tiro | Segada | Marca | Corte | Tiros especiales (potencia) |
|---|---|---|---|---|---|---|---|---|
| **Macher** (nº 11) | FW | 48 | 48 | 45 | 55 | 42 | 32 |  |
| Nº 2, 3, 4, 5 | DF | 40 | 40 | 32 | 45 | 25 | 45 |  |
| Nº 6, 8, 10 | MF | 40 | 40 | 32 | 45 | 25 | 45 |  |
| Nº 7, 9 | FW | 40 | 40 | 36 | 32 | 35 | 32 |  |

Portero: Parada 55, Puños 67, Pase 101.

### Malasia (MAS) (Torneo de Francia: grupo)

| Jugador | Pos. | Pase | Regate | Tiro | Segada | Marca | Corte | Tiros especiales (potencia) |
|---|---|---|---|---|---|---|---|---|
| Nº 2, 3, 4, 5 | DF | 30 | 30 | 24 | 34 | 18 | 34 |  |
| Nº 6, 8, 10 | MF | 30 | 30 | 24 | 34 | 18 | 34 |  |
| Nº 7, 9, 11 | FW | 30 | 30 | 24 | 34 | 18 | 34 |  |

Portero: Parada 31, Puños 37, Pase 57.

### Canadá (CAN) (Torneo de Francia: grupo)

| Jugador | Pos. | Pase | Regate | Tiro | Segada | Marca | Corte | Tiros especiales (potencia) |
|---|---|---|---|---|---|---|---|---|
| Nº 2, 3, 4, 5 | DF | 33 | 33 | 26 | 37 | 20 | 37 |  |
| Nº 6, 8, 10 | MF | 30 | 30 | 24 | 34 | 18 | 34 |  |
| Nº 7, 9, 11 | FW | 33 | 33 | 26 | 37 | 20 | 37 |  |

Portero: Parada 34, Puños 41, Pase 62.

### Francia (FRA) (Torneo de Francia, semifinal)

| Jugador | Pos. | Pase | Regate | Tiro | Segada | Marca | Corte | Tiros especiales (potencia) |
|---|---|---|---|---|---|---|---|---|
| **Napoleón** (nº 9) | FW | 78 | 78 | 78 | 66 | 49 | 71 | Cañonazo 78 |
| **Pierre** (nº 10) | MF | 95 | 95 | 71 | 107 | 59 | 107 | Plancha 85, Chilena 102, Tiro deslizante 85 |
| Nº 2, 3, 4, 5 | DF | 104 | 95 | 65 | 60 | 51 | 66 |  |
| Nº 6, 8 | MF | 104 | 95 | 65 | 60 | 51 | 66 |  |
| Nº 7, 11 | FW | 104 | 95 | 65 | 60 | 51 | 66 |  |

Portero: Parada 60, Puños 74, Pase 111.

### Alemania (ALE) (Torneo de Francia, final)

| Jugador | Pos. | Pase | Regate | Tiro | Segada | Marca | Corte | Tiros especiales (potencia) |
|---|---|---|---|---|---|---|---|---|
| **Margus** (nº 7) | FW | 86 | 86 | 65 | 97 | 54 | 97 | Plancha 78 |
| **Kaltz** (nº 8) | MF | 104 | 104 | 71 | 68 | 56 | 71 | Plancha 94 |
| **Schneider** (nº 9) | FW | 115 | 115 | 102 | 71 | 72 | 97 | Plancha 102, Chilena 122, Tiro de fuego 122 |
| **Schester** (nº 10) | MF | 104 | 95 | 65 | 60 | 51 | 66 |  |
| Nº 2, 3, 4, 5 | DF | 44 | 44 | 35 | 50 | 27 | 50 |  |
| Nº 6 | MF | 44 | 44 | 35 | 50 | 27 | 50 |  |
| Nº 11 | FW | 44 | 44 | 35 | 50 | 27 | 50 |  |

Portero: **Bauer**, Parada 175, Puños 207, Pase 255.

## Cómo juega la máquina

**Defensa** [b0 `$8B77`, tablas del banco 5]: cada rival con nombre elige su acción al azar con estas
probabilidades (en octavos):

| Rivales | Segada | Corte | Marcaje |
|---|---|---|---|
| Peterson, Yuma, Lenders, Victorino, Montgomery, Lineker, Napoleón, Kaltz, Schneider | 7 | 1 | 0 |
| Macher | 6 | 1 | 1 |
| Callaham, Diaz, Pierre, Margus | 6 | 0 | 2 |
| Eagles, Hilton, Jason, James, Winters, Bright, Pascal, Argos | 5 | 2 | 1 |
| Mellow, Sharana, Schester | 1 | 6 | 1 |

Los porteros: Warner usa Puños 5/8 y Salto 3/8; Hernández, Parada 4/8 y Puños 4/8; Bauer, Parada 5/8 y
Puños 3/8.

Casi todos los rivales usan mucho la Segada, que es débil contra el Pase y la Combi. Contra ellos, pasa el
balón.

**Ataque** [b0 `$9EB9`]: en las dos casillas delante de tu portería, la máquina siempre tira. En el resto
del campo elige entre regate, pase o tiro según el jugador y la zona, y solo tira si llega a la portería.
Cuando la rodean, usa la Combi la mitad de las veces si tiene pareja; si no, regatea. Lenders tira desde
cualquier parte del último tercio del campo; Peterson y Victorino, desde el centro. Napoleón, Jason, James,
Winters y Yuma no tiran nunca por su cuenta, salvo delante de la portería.

## Tanda de penaltis

[b3 `$C191-$C31C`.] Cinco tiradores por equipo, alternos; empieza un equipo al azar. Si siguen empatados,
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

Las notas de Patty guardan el número de partido, la experiencia de los 8 grupos, el sorteo del Torneo de
Francia, tus resultados en el grupo, cómo va la búsqueda de Tom en París y si Lenders ya aprendió el Neo
Tigre, más una suma de control [codificador b6 `$C606`]. No guardan el nivel (sale de la experiencia) ni el
Vigor.

## Curiosidades

- **El corazón de Julian:** en los últimos 5 minutos de cada parte, el Vigor de Julian baja a 0, y no
  recupera nada en el descanso ni antes de la prórroga [b0 `$A68E`, b6 `$D237`]. Empieza la segunda parte
  casi sin Vigor y solo recupera el punto de cada 50 segundos. En la serie, Julian tiene un problema de
  corazón y solo puede jugar unos minutos.
- **Título compartido:** si la final del torneo nacional contra el Tojú termina en empate después de la
  prórroga, Newteam y Tojú comparten el título y el final del torneo cambia, como en el manga.
- **Experiencia compartida:** la experiencia del partido va al grupo, así que una parada de Crocker en
  Francia también sube a Mason, Carter, Denver y Mellow.
- **Los fichajes no empiezan de cero:** Callaham, Lenders, Warner y Julian llegan con la experiencia de
  Oliver; Tom y Benji, con la del grupo de Julian; Mellow, con la de Mason; y Peterson, Jason, James, Yuma,
  Winters, Bright y Everett, con la de Bruce.
- **Cinco equipos se quedan en casa:** de los siete equipos del segundo bombo, cada partida solo usa dos.
- **Francia** tiene los mejores jugadores sin nombre del juego, pero **Alemania** tiene a Schneider y a
  Bauer, el mejor portero (Parada 175).
- **Tecmo Cup:** *Tecmo Cup - Football Game* usa el mismo código y los mismos datos con otros nombres:
  Robin es Oliver, Damon es Lenders, Eddie es Warner, Elvis es Julian y Cecil es Tom.
