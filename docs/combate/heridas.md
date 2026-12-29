# Daño y heridas

Cada personaje lleva **dos reservas** distintas: el **Aguante**, que es aliento y suerte, y los **puntos de golpe (PG)**, que es la carne. El daño corriente se come el Aguante; herirse de verdad es otra cosa.

Lo que pasa al llegar a 0 PG es lo que hace a Hagstone un juego de frontera: **a 0 PG no mueres de golpe, caes herido** — pero la herida deja marca.

## Las dos reservas

### Aguante (AG)

Es la reserva grande, la que crece con cada nivel. Representa reflejos, aguante y esa suerte que hace que un hachazo te roce en vez de abrirte.

- **A nivel 1**: dado de aguante máximo de tu clase + tus modificadores de **CON y VOL**.
- **Cada nivel**: suma **+1 dado de aguante** de tu clase, tirado **dos veces** (tiras dos dados y te quedas el mayor), + **CON + VOL**.
- Se recupera gastando **dados de aguante** en un [descanso corto](../nucleo/descansos.md).

### Puntos de golpe (PG)

Es la reserva pequeña y casi fija: tu carne. Poca, y no crece con el nivel.

El **dado de aguante** es el dado de tu clase: con él se calcula el Aguante y se repone en los [descansos cortos](../nucleo/descansos.md). Los **PG iniciales** salen fijos de la tabla de abajo.

| Dado de aguante de la clase | Clases | AG a nivel 1 | PG iniciales |
|---|---|---|---|
| d4 | Mago | 4 + CON + VOL | **6 + CON** |
| d6 | Bardo, Pícaro | 6 + CON + VOL | **7 + CON** |
| d8 | Clérigo, Druida, Explorador | 8 + CON + VOL | **8 + CON** |
| d10 | Caballero, Guerrero | 10 + CON + VOL | **9 + CON** |
| d12 | Bárbaro | 12 + CON + VOL | **10 + CON** |

- Al subir de nivel **no** ganas PG corrientes: quedan los iniciales de tu clase + tu CON. Excepción: **Guerrero, Bárbaro y Caballero** ganan **+1 PG y su modificador de CON** en los niveles **5 y 9**. Por lo demás, tus PG solo cambian si cambia tu CON (por un [rasgo único](../avance/rasgos-unicos.md) o la secuela de una herida). A nivel 12 un personaje tiene entre 5 y 18 PG según clase y CON.
- Se recuperan con un **[descanso largo](../nucleo/descansos.md)** (hasta la mitad de tu máximo), con la acción **Reposo** del [tiempo muerto](../avance/tiempo-muerto.md) (al máximo), con magia o con **remedios** (+1 PG cada uno).
- Las cicatrices y secuelas de la tabla de heridas se tratan con la acción **Reposo** del tiempo muerto o con lo que exija la cicatriz.

> *«CON + VOL» = la suma de tus modificadores de Constitución y de Voluntad.*

## Cómo se aplica el daño

1. **Golpe normal → Aguante.** Si el daño supera el Aguante que te queda, el **sobrante pasa a PG**.
2. **Daño que no puedes esquivar** (trampas, caídas, veneno, fuego sin escapatoria) → directo a PG, a criterio del director.
3. **Pifia de defensa** (1 natural): el daño fijo del enemigo va directo a PG.
4. **Golpes cuerpo a cuerpo contra alguien inconsciente**: van directos a PG.
5. **AG a 0**: no caes. Quedas **sin aliento**; a partir de ahí, cualquier daño va a PG.
6. **PG a 0**: fuera de combate y tirada en la **tabla de heridas**.

## Caer a 0 puntos de golpe

Cuando llegas a 0 PG quedas **fuera de combate** y **gravemente herido**. En vez de morir sin más, tiras en la **tabla de heridas** (d12): el resultado va de «un susto y una cicatriz» a «esto te va a matar si nadie actúa ya».

**A 0 PG quedas fuera de la escena**: los enemigos siguen a por los que quedan en pie. Cuando alguien te estabiliza, despiertas al cabo de **1d6 asaltos** a 1 PG.

**Muerte súbita**: el director puede matar sin pasar por la tabla en ficciones extremas — una decapitación, una caída brutal.

### Tabla de heridas (d12)

| d12 | Herida |
|---|---|
| 1–2 | **Sin sentido**: inconsciente 1d6 asaltos, luego a 1 PG. Sin secuela. |
| 3–5 | **Sangrando**: a 0 PG e inconsciente; pierdes 1 PG por asalto (bajas a −1, −2…) y a −3 mueres. Estabilizar (prueba de Herboristería, DC 12) detiene la pérdida. |
| 6–8 | **Tullido temporal**: inconsciente; al despertar, una extremidad inútil hasta un descanso largo (un dado de desventaja con ese miembro). |
| 9–10 | **Herida grave**: como sangrando, pero estabilizar es DC 15 y queda **cicatriz permanente** (secuela narrativa menor a elegir). |
| 11 | **Al borde**: te mueres en 1d6 asaltos salvo auxilio mágico o un herborista con sus herramientas; si sobrevives, −1 permanente al modificador de un atributo físico (mínimo −2). |
| 12 | **Golpe mortal**: mueres, salvo que gastes **toda** tu Suerte restante (mínimo 1) para quedar «al borde» (fila 11). |

Toda inconsciencia de la tabla dura **1d6 asaltos**: despiertas a 1 PG. Las filas 3–5 y 9–10 empiezan a contar esos asaltos cuando alguien te estabiliza; hasta entonces te desangras.

## Gastar Suerte para no caer

Cuando fallas la **defensa** contra el golpe que te llevaría a 0 PG (porque te rebasa el Aguante), puedes gastar **[Suerte](../nucleo/suerte.md)** para repetir esa tirada de defensa (d20 + DES), como cualquier otra tirada con d20. Si el segundo resultado es peor, te lo comes; si sigue sin llegar, el golpe entra.

La tirada en la tabla de heridas es d12 y **no se repite** con Suerte. Para eso está la fila 12: **golpe mortal**, gastas toda la Suerte que te quede (mínimo 1) y quedas «al borde» (fila 11).

## Estabilizar y curar

- **Estabilizar** a alguien que sangra: prueba contra la DC que marque la herida; detiene la pérdida de PG y lo deja a 1 PG inconsciente. Con **vendajes** (1 gp, 3 usos) puede intentarlo cualquiera en tirada normal; sin vendajes, la tirada es con desventaja. Tener **Herboristería** suma su dado de ventaja, como en cualquier prueba. Un **remedio de boticario** administrado estabiliza sin tirada. Como cualquier prueba, un **20 natural** es crítico y un **1 natural** es pifia, con los efectos de [Pruebas y dificultad](../nucleo/pruebas.md#critico-y-pifia).
- **Recuperar PG**: un [descanso largo](../nucleo/descansos.md) sube los PG hasta la mitad de tu máximo; la acción **Reposo** del [tiempo muerto](../avance/tiempo-muerto.md) los deja al máximo y trata las heridas de la tabla; un **remedio de boticario** devuelve **1 PG**; y la magia cura lo que diga el conjuro. La [magia es escasa](../magia/magia.md) y los remedios cuestan.
- **Recuperar Aguante**: dados de aguante en un descanso corto, un **respiro** de 1d6 o un remedio (2d6).
- Las heridas con **secuela** (filas 9–11) se tratan con la acción **Reposo** del tiempo muerto; quedan como cicatriz, igual que las de la [hagstone](../hagstone/corrupcion.md), y son ganchos de historia.

## Monstruos y PNJ

No llevan doble reserva: sus **pg** son una sola cifra que se resta hasta que caen. Contra ellos tu **crítico** (20 natural) hace **daño máximo + otra tirada de daño**, sin Aguante que vaciar primero. Ellos no tiran ataque, así que no hay críticos contra ti: su daño es fijo y lo que te hiere de verdad es fallar la defensa.
