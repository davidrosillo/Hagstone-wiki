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
- **1 natural** = pifia: fallas y tiras en la tabla de pifia.
- Esta es la misma regla para **cualquier ataque**, de arma o de conjuro: 20 natural crítico, 1 natural pifia. El resto de tiradas con d20 + modificador también puede criticar o pifiar; sus efectos están en [Pruebas y dificultad](../nucleo/pruebas.md#critico-y-pifia).

**Tabla de pifia (d6)**

| d6 | Resultado |
|---|---|
| 1–2 | **Equilibrio**: un dado de desventaja en tu siguiente ataque. |
| 3–4 | **Guardia baja**: tu siguiente tirada de defensa tiene un dado de desventaja. |
| 5–6 | **Mala suerte**: pierdes 1d4 de Aguante (rasguño, barro, empujón) y no pasa nada más. |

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

| Condición | Efecto |
|---|---|
| **Aturdido** | Pierdes tu próxima acción; tu tirada de defensa tiene un dado de desventaja. |
| **Cegado** | Un dado de desventaja en tus ataques de vista o a distancia; tu tirada de defensa tiene un dado de desventaja. |
| **Derribado** | Un dado de desventaja en tus ataques; tu tirada de defensa tiene un dado de desventaja contra ataques cuerpo a cuerpo. Te levantas gastando tu movimiento. |
| **Apresado** | No puedes moverte; un dado de desventaja en ataques y en tiradas de DES. |
| **Asustado** | Un dado de desventaja en tus tiradas mientras veas la fuente del miedo; no puedes acercarte a ella. |
| **Envenenado** | Un dado de desventaja en ataque y pruebas físico-competitivas según el veneno. |
| **Inconsciente** | No actúas, no oyes; tu tirada de defensa tiene un dado de desventaja y los ataques cuerpo a cuerpo que te entran van directos a PG. |

Son **condiciones leves** las cinco que se quitan con un [respiro](../nucleo/descansos.md): **aturdido, cegado, derribado, apresado y asustado**. **Inconsciente** pide despertar o curación; **envenenado** pide antídoto o lo que diga el veneno; y las heridas de la [tabla de heridas](heridas.md#tabla-de-heridas-d12) tienen su propia vía.

Las condiciones duran lo que diga su fuente (un conjuro, un veneno, un asalto) o hasta que alguien gaste una acción en quitarlas (lavar ojos, levantar a un aliado, etc.).

## Maniobras sueltas

Para lo que no es «pego con el arma» y no tiene proeza con nombre (cegar con arena, trabar una puerta, volcar una mesa), el director pide una **prueba** del atributo que encaje contra una DC; si hay un rival activo, la DC es **10 + su modificador** en el atributo que toque.

## Defensa, huida y persecución

- **Defenderte de un peligro que no viene de tu acción** (trampa, aliento de área) es una **prueba** del atributo adecuado contra la DC del peligro (DES para esquivar, CON para aguantar, VOL para no quebrarte).
- **Huir**: prueba de DES contra **DC 10 + el ataque del enemigo más cercano**; si la superas, te separas del combate. Si estabas en contacto con alguien, resuelve antes su ataque de oportunidad (gasta su reacción).
- **Persecución**: un **[reto](../nucleo/pruebas.md#retos)** de **3 aciertos** antes de N fallos de CON (DES en terreno difícil). **N = 2** si el perseguidor corre más que tú, **3** si vais igual, **4** si es más lento.
- **Monstruos y PNJ**: bloques en el **[Bestiario](../mesa/bestiario.md)** y cómo convertir módulos en **[Convertir módulos](../conversion/conversion.md)**.
