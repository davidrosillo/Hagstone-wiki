# Pruebas y dificultad

Cuando el resultado de una acción está en duda y hay algo en juego, se hace una **prueba**:

> **d20 + modificador de atributo + ½ nivel (redondeando arriba) ≥ DC**

Todo ese bono ya está en la ficha. El jugador tira, suma, canta el total. Si iguala o supera la DC que el director anunció, lo consigue.

## La escala de dificultad

| Dificultad | DC | Cuándo |
|---|---|---|
| Fácil | 10 | Un reto para alguien sin preparación; un profesional ni tira |
| Normal | 15 | La tarea estándar con algo en juego |
| Difícil | 20 | Requiere talento real o buenas condiciones |
| Muy difícil | 25 | Al límite de lo humano |
| Casi imposible | 30 | Hazaña legendaria |

Escala de diez en diez. Un personaje competente de nivel bajo supera lo normal (DC 15) cerca de la mitad de las veces; lo difícil (DC 20) es una apuesta de verdad.

## El bono por nivel (½ nivel)

Subir de nivel te hace mejor **en todo**, no solo en combate. El bono por nivel es **⌈nivel / 2⌉** (la mitad, redondeando hacia arriba):

| Nivel | Bono por nivel |
|---|---|
| 1–2 | +1 |
| 3–4 | +2 |
| 5–6 | +3 |
| 7–8 | +4 |
| 9–10 | +5 |
| 11–12 | +6 |

Un héroe de nivel 12 con un buen atributo (+2) tira a +8: la DC 20 aún le falla más de la mitad de las veces.

## Dados de ventaja y desventaja

Las circunstancias inclinan la balanza:

- Te dan **un dado de ventaja**: una **[habilidad](habilidades.md)** que aplique, la **ayuda** de un aliado, el **equipo** adecuado, una buena **posición**.
- Te dan **un dado de desventaja**: las malas condiciones, las heridas, un entorno hostil, el equipo inadecuado.

Algunas tareas exigen una habilidad concreta: son las [tiradas con habilidad entrenada](habilidades.md#tiradas-con-habilidad-entrenada), que solo puede intentar quien la tiene.

Cómo se tiran:

- Cada dado de ventaja es **1d6**; si tienes varios, tiras todos y **sumas solo el más alto**. Cada dado de desventaja es **1d6**; tiras todos y **restas solo el más alto**.
- **Se cancelan uno a uno**: un dado de ventaja y uno de desventaja dejan la tirada normal; dos de ventaja y uno de desventaja dejan un dado de ventaja.
- **Se acumulan** las fuentes: habilidad + ayuda + herramienta pueden darte dos o tres dados de ventaja. No hay tope; el máximo que suma un dado es **+6** (y el máximo que resta, **−6**).
- **Solo un aliado** puede ayudar en la misma tirada. En combate, ayudar consume tu acción.
- Los dados de ventaja no cambian el d20: lo tiras igual y sumas o restas el d6 que corresponda. **No tiran un segundo d20**, así que no aumentan la probabilidad de sacar un 20 natural ni un 1 natural.

**Ejemplo.** Ana salta una grieta: bono total +3, DC 15. Tira 13: 16, lo consigue. Si además tiene la habilidad **Atletismo**, suma un dado de ventaja: tira 1d6, saca 4 y canta 20. Si tuviera un dado de desventaja (por ejemplo, barro hasta las rodillas), restaría el 1d6.

### Probabilidades

Probabilidad de éxito con un solo d20, contando ya que un **20 natural siempre acierta** y un **1 natural siempre falla**, según tu bono total (modificador + ½ nivel):

| Bono total | DC 10 | DC 15 | DC 20 | DC 25 |
|---|---|---|---|---|
| +0 | 55 % | 30 % | 5 % | 5 % |
| +2 | 65 % | 40 % | 15 % | 5 % |
| +5 | 80 % | 55 % | 30 % | 5 % |
| +7 | 90 % | 65 % | 40 % | 15 % |
| +10 | 95 % | 80 % | 55 % | 30 % |

Con dados de ventaja, la probabilidad sube; con dados de desventaja, baja. Ejemplo para un bono total de **+3**:

| Dados netos | DC 10 | DC 15 | DC 20 | DC 25 |
|---|---|---|---|---|
| 2 de desventaja | 48 % | 23 % | 6 % | 5 % |
| 1 de desventaja | 53 % | 27 % | 8 % | 5 % |
| Normal | 70 % | 45 % | 20 % | 5 % |
| 1 de ventaja | 87 % | 63 % | 38 % | 13 % |
| 2 de ventaja | 91 % | 67 % | 42 % | 18 % |
| 3 de ventaja | 93 % | 70 % | 45 % | 20 % |

Un dado de ventaja vale, de media, unos **+3,5** (lo que saca un d6), pero lo que importa es el **más alto** de todos los dados: por eso los dados extra adicionales dan cada vez menos. La ventaja se nota más cuando la tirada está difícil.

## Crítico y pifia

Toda tirada que use **1d20 + modificador** —pruebas, tiradas de salvación, ataques, defensa, proezas, iniciativa, retos y cualquier otra que pida el director— puede salir **crítica** o **pifia**. Se leen en la cara del d20, antes de sumar:

- **20 natural = crítico.** Éxito automático (si la acción era posible) y el efecto se refuerza según el tipo de tirada.
- **1 natural = pifia.** Fallo automático, aunque el total llegue a la DC, y el efecto se complica según el tipo de tirada.

No es crítico sacar un total de 20, sino un **20 natural**; no es pifia un total de 1, sino un **1 natural**. El modificador y los dados de ventaja no cambian esto: un 20 natural siempre es crítico y un 1 natural siempre es pifia. Los dados de ventaja no tiran un segundo d20, así que no aumentan la probabilidad de 20 ni de 1.

| Tirada | 20 natural (crítico) | 1 natural (pifia) |
|---|---|---|
| **Prueba** de atributo o habilidad | Éxito automático + un beneficio extra | Fallo automático + una complicación |
| **Tirada de salvación** | Éxito automático; no recibes daño ni efecto secundario (si el conjuro hace la mitad de daño al salvar, no recibes nada) | Fallo automático; recibes el efecto completo y una complicación (duración máxima, condición añadida, 1d4 de AG extra…) |
| **Ataque** de arma o de conjuro | Acierto; el daño es el máximo del dado + otra tirada de daño, con el modificador en las dos partes. Si el conjuro no hace daño, efecto + un beneficio extra | Fallo + tira en la tabla de pifia de combate |
| **Proeza** | Aciertas: el efecto de la proeza y además el daño normal de un ataque (dado del arma + modificador) | Fallo + tira en la tabla de pifia de combate |
| **Defensa** | Te libras del golpe sin más | El daño fijo del enemigo va directo a PG |
| **Reto** | Acierto + el siguiente tirador gana un dado de ventaja | Fallo + el siguiente tirador gana un dado de desventaja |
| **Iniciativa** | Actúas el primero | Actúas el último |

- Un **beneficio extra** es algo coherente con la escena: más información, terminar antes, pasar inadvertido, conservar el recurso, dejar al rival en desventaja… Lo concede el director.
- Una **complicación** es una de las de [Consecuencias del fallo](#consecuencias-del-fallo).
- Un crítico **no hace posible lo imposible**: si la acción no era posible, no se tira.
- En una **proeza**, un 20 natural aplica el efecto y además el daño normal de un ataque (dado del arma + modificador); un 1 natural falla y tira en la tabla de pifia de combate.
- En una **defensa**, un 20 natural te libra del golpe sin más y un 1 natural hace que el daño fijo del enemigo vaya directo a PG.
- En **iniciativa**, si varios sacan 20, actúan primero entre ellos por total; si varios sacan 1, actúan últimos entre ellos por total.
- **No son pruebas** las tiradas de d20 sin modificador que no resuelven una acción: MOP, polvo de hagstone y las tablas de heridas, cicatrices o caos. No tienen crítico ni pifia. En particular, en MOP un 20 natural no es un crítico: es el peor resultado si está dentro del rango.

## Retos

Un **reto** es una prueba de grupo que se resuelve en varias tiradas. Sirve para dos casos, con la misma mecánica:

- **Reto de colaboración**: cada personaje aporta algo distinto (distraer al guardia, abrir la puerta, buscar la pista…). El director decide qué tira cada uno y a qué DC.
- **Prueba en grupo**: todos tienen que superar el mismo obstáculo (cruzar el pasillo en sigilo, trepar el barranco…). Todos tiran la misma prueba a la misma DC.

### Cómo se juega

- **Objetivo: 3 aciertos antes de N fallos.** Cada tirada que iguala o supera la DC es un acierto; la que no, un fallo. En cuanto se llega a 3 aciertos, el grupo lo logra; al llegar a N fallos, fracasa.
- **Por turnos.** Se tira de uno en uno, en un orden fijado antes de empezar (por ejemplo, el orden de la mesa). En su turno, el jugador describe qué hace; el director dice qué tira y a qué DC; y se resuelve. Nada de tiradas a la vez.
- **Crítico y pifia.** Si en el d20 sale un **20 natural**, es crítico: acierto y el siguiente tirador recibe 1 dado de ventaja. Si sale un **1 natural**, es pifia: fallo y el siguiente tirador recibe 1 dado de desventaja. El dado se gasta en la tirada siguiente; si el siguiente ya tiene dados de desventaja, se cancelan. En un reto, el crítico no cuenta como dos aciertos y la pifia no tira en la tabla de pifia: su efecto es el dado para el siguiente.
- **N lo fija la situación**, y el director lo dice antes de la primera tirada: **2** muy duro, **3** tenso, **4** justo, **5** favorable.
- Los dados de ventaja y de desventaja funcionan como en cualquier prueba: pueden venir de habilidades, ayuda, equipo, etc.
- **Un reto no se repite.** Si el grupo fracasa, la situación cambia y se sigue desde ahí; no se vuelve a tirar lo mismo.

### Probabilidades de un reto

Con bono +3 y DC 15 (tirada normal, 45 %), ya contando la cadena de crítico y pifia:

| Fallos que se toleran (N) | Sin dados | 1 dado de ventaja | 2 dados de ventaja | 1 dado de desventaja |
|---|---|---|---|---|
| 2 · muy duro | 25 % | 51 % | 60 % | 8 % |
| 3 · tenso | 41 % | 71 % | 80 % | 14 % |
| 4 · justo | 56 % | 84 % | 90 % | 23 % |
| 5 · favorable | 68 % | 92 % | 96 % | 31 % |

Un reto de 3 aciertos dura unas **4 tiradas** de media (un asalto y medio con tres jugadores). La cadena de crítico y pifia no cambia los números de forma apreciable: con dados neutros, menos de 1 punto; con dados propios, los baja 1-2 puntos, porque perder un dado por una pifia duele más de lo que suma el dado del crítico.

## Consecuencias del fallo

Un fallo nunca es «no pasa nada»: la escena cambia. El director tiene dos herramientas:

- **Fallo por poco: «lo consigues, pero…».** Si el total se queda a 1-2 de la DC, el director puede ofrecer un éxito con coste. Aceptas una complicación (ver abajo) y la acción sale adelante. Si prefieres un éxito limpio, gasta 1 punto de **[Suerte](suerte.md)** (si el director lo permite; es la misma regla de Suerte de siempre). Un **1 natural** no entra aquí: es pifia y no se convierte; se repite la tirada.
- **Complicación.** El director elige una consecuencia concreta, no un «no»:
  - **Tiempo**: se acaba la luz, alguien llega, se cierra el paso.
  - **Ruido o aviso**: un guardia sospecha, un animal huye, se enciende una alarma.
  - **Recurso**: pierdes una cuerda, una antorcha, una daga, monedas.
  - **Posición**: te quedas lejos, separado, rodeado o a descubierto.
  - **Cuerpo**: una condición, un daño menor, una herida fea.
  - **Tercero**: un PNJ paga el pato o cambia de bando.

En un **reto**, los fallos ya cuentan para N y la escena avanza con cada uno; no hace falta añadir nada más. En una **prueba suelta**, si el fallo no bloquea, el siguiente intento debe ser un enfoque distinto o aprovechar lo ocurrido: no se repite la misma tirada.

## Pruebas contra un PNJ

Cuando compites con un PNJ (un pulso, una mentira contra su intuición, una persecución a pie, colarte sin que te vea), **tiras tú**.

> **d20 + tu bono ≥ DC 10 + el modificador del PNJ** (y su ½ nivel si es un PNJ con nivel)

- Si igualas o superas, ganas la competición.
- **20 natural**: ganas y además tienes un dado de ventaja en tu siguiente tirada.
- **1 natural**: pierdes y tira en la tabla de pifia de [combate](../combate/combate.md#critico-y-pifia).
- El director no tira nunca: pon la DC en voz alta y deja que el jugador la supere o no.
- Si el PNJ tiene bloque de **[Bestiario](../mesa/bestiario.md)**, el modificador que no venga escrito es 0.
