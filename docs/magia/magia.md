# Lanzar conjuros

## Quién lanza

**Mago** (arcana, INT), **Clérigo** (divina, VOL), **Druida** (natural, VOL), **Bardo** (menor, CAR) y **Explorador** (menor, VOL). Las listas están en **[Lista de conjuros](conjuros.md)**; cuántos lanzamientos tienes por día y de qué nivel, en la tabla de tu **[clase](../clases/clases.md)**.

Puedes lanzar **cualquier conjuro de tu lista** del nivel para el que tengas lanzamientos disponibles ese día. Gastas un lanzamiento por conjuro.

## Tu número de conjuro

- **DC del conjuro** = 10 + tu bono de prueba del atributo de magia (modificador + ½ nivel).
- **Ataque mágico** = d20 + tu bono de prueba del atributo de magia contra la CA del objetivo.
- **Contra un monstruo** que resiste el conjuro **tiras tú**: d20 + tu bono de prueba del atributo de magia contra **DC 10 + su Salv** (su modificador en el atributo que pida el conjuro: DES si es físico, CON si es aguantar, VOL si es miedo).
- El atributo de magia lo fija tu clase: INT (Mago), VOL (Clérigo, Druida, Explorador), CAR (Bardo). Es el único caso en que una prueba no usa el atributo que pida la escena.

## Cómo se lanza

1. **Declaras** el conjuro, el objetivo o el área y gastas un lanzamiento del nivel correspondiente.
2. **Resuelves**:
   - Si el conjuro **ataca**, tiras ataque mágico contra la CA.
   - Si el objetivo **resiste** y es un personaje, hace una **tirada de salvación** (d20 + su modificador del atributo adecuado, normalmente el que diga el conjuro) contra tu DC del conjuro.
   - Si el objetivo **resiste** y es un monstruo, **tiras tú** contra **10 + su Salv**, como arriba.
   - Si el conjuro no daña ni resiste, se aplica lo que dice su descripción.
3. **Después de lanzar**, tiras por la **[magia oscura y peligrosa (MOP)](mop.md)**. Es obligatorio y no se puede saltar salvo con una hagstone.

## Crítico y pifia

Las tiradas de magia siguen la regla general de [Pruebas y dificultad](../nucleo/pruebas.md#critico-y-pifia):

- **Ataque mágico:** 20 natural = crítico: el daño es el máximo + otra tirada de daño, con el modificador en las dos partes; si el conjuro añade otro efecto al acertar, también se aplica. 1 natural = pifia: falla y tiras en la tabla de pifia de [combate](../combate/combate.md#critico-y-pifia). El lanzamiento se ha hecho igual: gastas el lanzamiento y tiras MOP después.
- **Tirada de salvación del objetivo** (cuando quien lanza es un monstruo y el objetivo eres tú): 20 natural = éxito crítico: no recibes daño ni efecto secundario (si el conjuro hace la mitad de daño al salvar, no recibes nada). 1 natural = pifia: falla automáticamente, recibes el efecto completo y el director añade una complicación (duración máxima, condición añadida, 1d4 de AG extra…).
- **Prueba contra un monstruo** (el bicho resiste, tiras tú): 20 natural = traga entero; si el conjuro hace daño, ese daño es de crítico (máximo + tirada extra) y el efecto se aplica completo. 1 natural = resiste como si hubiera sacado un 20 en su salvación: mitad de daño o nada del efecto.
- **Conjuros sin tirada** (ni ataque ni salvación): se aplican tal cual; no hay crítico ni pifia.
- **MOP:** no es una prueba con modificador; no tiene crítico ni pifia. Un 20 natural en MOP no es un crítico: si está dentro del rango, detona.

## El contador MOP

Cada lanzador lleva su **contador de MOP**: empieza la expedición en «solo detona con un 20» y, con cada conjuro lanzado, el rango peligroso crece en 1 (20 → 19–20 → 18–20…). Al lanzar, tiras un d20: si cae dentro del rango, la magia se tuerce.

Tabla de caos, ejemplos y saturación: **[Magia oscura y peligrosa (MOP)](mop.md)**.

## Limitaciones

- **No hay conjuros de nivele superior a los que da tu tabla de clase.**
- **Toda magia tira MOP**: arcana, divina, natural y menor. La saturación de una veta de [hagstone](../hagstone/mineral.md) afecta a todos los lanzadores.
- **No se puede lanzar en silencio, atado y amordazado, ni con las manos libres ocupadas** en conjuros que requieran gesto o palabra (todos, salvo que el director diga otra cosa).
- **Llevar armadura** no impide lanzar en Hagstone; la limitación es del equipo de cada clase.
- **Un lanzamiento que no has gastado no se guarda**: los conjuros por día se renuevan con el [descanso largo](../nucleo/descansos.md) (y el contador de MOP vuelve a «solo 20»).

## Hagstone y la magia

- **Romper el conjuro**: gastas una hagstone intacta y anulas la tirada de MOP de ese conjuro (la piedra queda polvo). Reglas: **[La piedra](../hagstone/reglas.md)**.
- **Saturación**: dentro de una veta, el contador empieza en 19–20 y un detonar suma +10 en la tabla de caos.
- El **polvo de hagstone** no lanza conjuros: devuelve [Suerte](../nucleo/suerte.md) o repite una tirada, con su propio riesgo.

## Rituales

Solo el **Mago** (desde nivel 5, rasgo *Ojo de sabio*) puede lanzar conjuros de su lista como ritual: 10 minutos, sin gastar lanzamiento y sin tirada de MOP. En la wiki de juego, el director puede permitir a otros lanzadores rituales largos de 1 hora a cambio de algo (círculo, sangre, un objeto raro).
