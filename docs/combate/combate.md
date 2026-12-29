# Combate

## Secuencia de un asalto

1. **Iniciativa**: al empezar el combate, cada personaje tira **d20 + DES + PER**. Los monstruos no tiran: cada uno lleva un número fijo de **Ini** en su bloque, y actúa antes que él quien **iguala o supera** ese número. Dentro de cada grupo el orden lo decide el grupo; los bichos actúan todos juntos en su hueco. Un **20 natural** actúa el primero y un **1 natural**, el último.
2. En tu turno puedes **moverte** y hacer **una acción** (atacar, lanzar un conjuro, usar un objeto, una proeza). Además tienes **una reacción** por asalto.
3. El combate termina cuando un bando cae, huye o se rinde.

## Sorpresa

Si un bando prepara una emboscada, antes de la iniciativa se resuelve el **Sigilo**:

- **Si tienden la emboscada los jugadores**: el emboscador tira **Sigilo** contra **DC 10 + el PER del bicho** (un bicho dormido o descuidado: DC 10). Si son varios, es un **[reto](../nucleo/pruebas.md#retos)** con esos mismos números.
- **Si la tienden los bichos**: tiras **Alerta** contra **DC 10 + el DES del bicho** (el bicho no tira).
- Si el Sigilo gana, cada emboscador tiene **una acción gratis con un dado de ventaja** antes de tirar iniciativa. Después, iniciativa normal.
- Si el Sigilo falla, os ven venir: iniciativa normal y sin ventaja.

## Zonas y alcances

La escena es una **flor de hexágonos**: un hexágono central rodeado de seis hexágonos en contacto y, alrededor de todo, un círculo que es el **fuera**. No hay cuadrícula ni pasos.

- **Contacto**: el mismo hexágono.
- **Corto**: un hexágono adyacente.
- **Largo**: cualquier otro hexágono de la flor.
- **Fuera**: el círculo. Quien está fuera queda a largo de todo lo que pase en la flor; se vuelve a la pelea colocándose en el borde con un movimiento.

**Movimiento**: en tu turno te mueves **una zona** — de tu hexágono a uno adyacente, o del borde al círculo y al revés. Levantarte de derribado gasta tu movimiento. Para lo que no llegue en un turno, prueba de Atletismo.

**Alcances**: **toque** y cuerpo a cuerpo son **contacto**. Un arma arrojadiza o un conjuro llega a lo que diga su fila, ya escrita en zonas en **[Equipo](../equipo/equipo.md)** y **[Conjuros](../magia/conjuros.md)**.

### De pasos a zonas

| El texto en pasos | En zonas |
|---|---|
| toque, 1–2 pasos | contacto |
| 3–10 pasos | corto |
| 15–30 pasos (línea, cono) | largo |
| 60–100 pasos | fuera |
| radio de 3 pasos | la zona donde cae |
| radio de 6 pasos | toda la flor |
| empujar 1 paso | una zona |
| Mov 6–12 | una zona por turno |
| Mov 13–15 | dos zonas por turno |

## Atacar

> **d20 + bono de ataque + modificador (FUE cuerpo a cuerpo / DES a distancia) ≥ CA del objetivo**

- El **bono de ataque** sale de la tabla de tu [clase](../clases/clases.md); está escrito en la ficha. No se suma el ½ nivel aparte: ya va incluido.
- La **CA** es ascendente y cada bicho la lleva en su bloque: 10 sin protección, 12–15 con piel dura o armadura.
- Si igualas o superas la CA, **aciertas** y tiras daño: **dado del arma + modificador** (FUE cuerpo a cuerpo; DES si el arma es fina o es a distancia).

### Crítico y pifia

- **20 natural** = crítico: el daño es el **máximo del dado + otra tirada de daño**, con el modificador en las dos partes. Un d8 + 2 son 10 + 1d8 + 2 (16,5 de media).
- **1 natural** = pifia: fallas, no pasa nada más y tu turno se ha ido.
- Esta es la misma regla para **cualquier ataque**, de arma o de conjuro: 20 natural crítico, 1 natural pifia. El resto de tiradas con d20 + modificador también puede criticar o pifiar; sus efectos están en [Pruebas y dificultad](../nucleo/pruebas.md#critico-y-pifia).
- Los bichos **no tiran ataque**: no hay críticos contra ti. Su daño es fijo y va a tu Aguante; lo que te hiere de verdad es la **pifia de defensa** (ver [Daño y heridas](heridas.md)).

## Defenderte

Los monstruos no tiran dados. Cuando uno te ataca, **tiras tú**:

> **d20 + modificador de DES ≥ DC 10 + el ataque del bicho**

- Si igualas o superas, el golpe **no te toca**.
- A esta tirada suman los dados de ventaja que te den el **escudo**, **esquivar**, la **cobertura** o lo que diga la escena; restan los de desventaja.
- **20 natural**: te libras limpio. **1 natural**: **pifia de defensa** — el daño fijo del bicho va **directo a PG**, sin tabla ni tirada de daño.
- Lo que no es un ataque (una trampa, un área, un veneno) no va por aquí: es una prueba contra la DC del peligro.

Tu **CA** es 10 + tu modificador de DES, y sirve para lo que el reglamento mande contra CA. La armadura resta daño (RD).

## Daño y reducción (RD)

El daño se resta de tu **Aguante**. Solo el **sobrante** (cuando el golpe supera el Aguante que te queda) y lo que va directo tocan los **PG**. Al llegar a 0 PG, tiras en la tabla de heridas: **[Daño y heridas](heridas.md)**.

- Los monstruos **no tiran daño**: el número de su bloque es fijo y viene redondeado al alza (la media de un d6 son 4).
- Tu armadura te da **RD en dados**: cuero o gambesón 1d4, cota de malla 1d6, placas 1d8. Cada vez que un golpe te toca, tiras tu RD y restas el resultado al daño: mínimo 0, y también en un crítico. Se suman las RD de todas tus fuentes (armadura y conjuros de piel).

## Acciones en tu turno

| Acción | Qué hace |
|---|---|
| **Atacar** | Ataque cuerpo a cuerpo o a distancia contra un objetivo. Una [proeza](proezas.md) se declara en su lugar. |
| **Lanzar conjuro** | Ver **[Lanzar conjuros](../magia/magia.md)**. |
| **Esquivar** | Tu tirada de defensa tiene un dado de ventaja hasta el inicio de tu siguiente turno. |
| **Ayudar** | Un aliado que pueda verte u oír gana un dado de ventaja en su siguiente tirada. |
| **Preparar** | Eliges una acción y un disparador («cuando cruce la puerta, disparo»); la ejecutas con tu reacción cuando ocurre. |
| **Usar objeto** | Beber un remedio, encender una antorcha, tirar polvo, abrir una puerta… |
| **Huir** | Prueba de DES contra **DC 10 + el ataque del enemigo más cercano**; si la superas, te separas. Si estabas en contacto con alguien, su ataque de oportunidad se resuelve antes. |

**Proezas.** Empujar, derribar, desarmar, aturdir… son **[proezas](proezas.md)**: se declaran en lugar del ataque y se resuelven con una tirada de ataque contra la CA.

## Reacción

Cada personaje tiene **una reacción por asalto**, que vuelve a estar disponible al empezar su turno. Sirve para dos cosas:

- **Ataque de oportunidad**: cuando alguien en contacto contigo se separa (se mueve o huye), le atacas una vez con un ataque normal.
- **Ejecutar la acción preparada**: cuando ocurre el disparador que fijaste. Si no ocurre antes de tu siguiente turno, se pierde.

## Cobertura

- **Media cobertura** (muro bajo, árbol, esquina): un dado de ventaja en tu tirada de defensa contra ataques a distancia.
- **Cobertura total**: no te alcanzan los ataques normales; el director decide si un conjuro de área llega.

## Atacar a distancia

Si tienes un enemigo en contacto contigo, tus ataques a distancia tienen **un dado de desventaja**.

## Condiciones

| Condición | Efecto | Duración |
|---|---|---|
| **Aturdido** | Pierdes tu próxima acción; tu tirada de defensa tiene un dado de desventaja. | Termina el turno que pierdes. |
| **Cegado** | Un dado de desventaja en tus ataques de vista o a distancia; tu tirada de defensa tiene un dado de desventaja. | Hasta que cese la fuente o alguien gaste una acción en lavaros los ojos. |
| **Derribado** | Un dado de desventaja en tus ataques; tu tirada de defensa tiene un dado de desventaja contra ataques cuerpo a cuerpo. | Hasta que te levantes, gastando tu movimiento. |
| **Apresado** | No puedes moverte; un dado de desventaja en ataques y en tiradas de DES. | Hasta que te sueltes (prueba de FUE o DES contra DC 10 + la FUE de quien te agarra, gastando tu acción; reto si te agarran entre varios) o hasta que quien te agarra suelte o caiga. |
| **Asustado** | Un dado de desventaja en tus tiradas mientras veas la fuente del miedo; no puedes acercarte a ella. | Hasta el final de tu próximo turno, o mientras veas la fuente. |
| **Envenenado** | Un dado de desventaja en ataque y pruebas físico-competitivas según el veneno. | Lo que diga el veneno. |
| **Inconsciente** | No actúas, no oyes; tu tirada de defensa tiene un dado de desventaja y los ataques cuerpo a cuerpo que te entran van directos a PG. | Hasta despertar o recibir curación. |

**Repetir una condición no la apila**: si ya la tienes, recibirla otra vez solo reinicia su duración. Dos condiciones distintas sí suman sus dados de desventaja, como cualquier otra fuente.

Son **condiciones leves** las cinco que se quitan con un [respiro](../nucleo/descansos.md): **aturdido, cegado, derribado, apresado y asustado**. **Inconsciente** pide despertar o curación; **envenenado** pide antídoto o lo que diga el veneno; y las heridas de la [tabla de heridas](heridas.md#tabla-de-heridas-d12) tienen su propia vía.

## Maniobras sueltas

Para lo que no es «pego con el arma» y no tiene proeza con nombre (cegar con arena, trabar una puerta, volcar una mesa), el director pide una **prueba** del atributo que encaje contra una DC; si hay un rival activo, la DC es **10 + su modificador** en el atributo que toque.

## Esbirros

Los secuaces sin nombre tienen **1 pg** cada uno y se juegan como una **banda**: *trasgo esbirro ×6*. Se escriben como un bloque normal (ver [Bestiario](../mesa/bestiario.md#como-leer-un-bloque)).

- La banda tiene **una Ini**, **1 pg por esbirro** y **un ataque por asalto** contra un objetivo.
- El jugador tira su defensa contra **DC 10 + el ataque del bloque**. Si falla, recibe el **daño de un esbirro**, una vez (no se multiplica).
- **Cada golpe que acierta** contra la banda mata a un esbirro. Un **área o un conjuro** que pille la zona los mata a todos sin tirada.
- Si la banda tiene **al menos el doble de miembros que personajes en contacto** con ella, la defensa del objetivo lleva **un dado de desventaja**.
- Cuando cae la mitad, el director decide si la banda se rompe (ver [Moral de PNJ](#moral-de-pnj)).

## Ataques en grupo

Cuando dos o más bichos del **mismo bloque** atacan al **mismo objetivo** en el mismo asalto, se resuelve con **una sola tirada de defensa**:

> **d20 + DES ≥ DC 10 + el ataque del bicho + 1 por cada atacante extra (máximo +3)**

- Si fallas, el daño es el **daño fijo de un bicho + 1 por cada atacante extra (máximo +3)**.
- Si esquivas, no te toca ninguno.
- Tres trasgos (ataque +1, daño 4) contra un mismo objetivo: **DC 13** y **6 de daño** si fallas. Cuatro o más: **DC 14** y **7**.
- Bichos que atacan a objetivos distintos hacen cada uno su ataque y cada objetivo tira su defensa.

## Moral de PNJ

Los bichos no luchan hasta morir por sistema: **el director decide** cuándo un grupo huye o se rinde. Señales para decidirlo:

- **Cae su jefe**: el grupo pierde el ánimo.
- **Cae la mitad del grupo**, redondeando hacia arriba: 2 de 3, 2 de 4, 3 de 5.
- Un bicho **que se queda solo** ya no tiene ganas.
- La pelea **no le compensa**: no se paga lo prometido, no es su guerra, es noche cerrada.

Las notas del bloque (**fanático**, **no muerto**, **sin estómago**, **jefe**) mandan sobre estas señales. Quien huye o se rinde sigue en la ficción: se le puede perseguir (ver [Persecución](#defensa-huida-y-persecucion)) y preguntar. Nadie tira dados por esto.

## Montar

- **Montar o desmontar** gasta tu movimiento. Montada, tu **Mov es el de la montura** (ver [Bestiario](../mesa/bestiario.md#monturas-y-aliados)) en campo abierto; en bosque, cuesta o barro el director lo deja en 1 zona.
- **Atacar o lanzar conjuros** desde la montura funciona como a pie.
- Si estás montado y **fallas la defensa** contra un golpe bloqueable, el director puede dirigir el golpe a la **montura** en vez de a ti. La montura también puede ser objetivo declarado: se ataca normal contra su CA.
- **Montura a 0 pg**: cae; el jinete queda **derribado** a pie.
- **Susto** (fuego, ruido, sangre): prueba de VOL contra la DC del susto (10 + lo que dé miedo); si la fallas, la montura corre una zona en la dirección del espanto y no responde hasta tu próximo turno.

## Defensa, huida y persecución

- **Defenderte de un peligro que no viene de tu acción** (trampa, aliento de área) es una **prueba** del atributo adecuado contra la DC del peligro (DES para esquivar, CON para aguantar, VOL para no quebrarte).
- **Huir**: prueba de DES contra **DC 10 + el ataque del enemigo más cercano**; si la superas, te separas del combate. Si estabas en contacto con alguien, resuelve antes su ataque de oportunidad (gasta su reacción).
- **Persecución**: un **[reto](../nucleo/pruebas.md#retos)** de **3 aciertos** antes de N fallos de CON (DES en terreno difícil). **N = 2** si el perseguidor corre más que tú, **3** si vais igual, **4** si es más lento.
- **Monstruos y PNJ**: bloques en el **[Bestiario](../mesa/bestiario.md)** y cómo convertir módulos en **[Convertir módulos](../conversion/conversion.md)**.
