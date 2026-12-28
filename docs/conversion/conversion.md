# Convertir módulos OSR

Hagstone está hecho para correr módulos de la familia OSR / B-X (Old-School Essentials, B/X, Basic Fantasy) **sin reescribirlos**. La campaña usa *El Wyrm Negro de Brandonsford*, y la conversión vale igual para *The Evils of Illmire*, *Nightmare Over Ragged Hollow* y similares.

La idea: los bloques de monstruo OSR traen casi todo lo que necesitas; solo hay que **traducir cuatro campos**.

## Tabla de conversión rápida

| Campo del módulo OSR | En Hagstone |
|---|---|
| **CA ascendente** [entre corchetes] | **CA tal cual**. Es la misma escala. Si solo da CA descendente, CA Hagstone ≈ 19 − (CA descendente). |
| **Dados de Golpe (HD)** | **Puntos de golpe**: d8 por HD (media 4–5 por dado, o tirada). Un monstruo de 3 HD ≈ 14 pg. |
| **THAC0 / ataque [+X]** | **Bono de ataque = +X** (el bono que OSE ya pone entre corchetes). Si solo hay THAC0: bono ≈ 20 − THAC0. |
| **Tiradas de salvación** (Sv D14, W15…) | **d20 + 0 vs DC 15** por defecto. Jefe: +2 al dado o DC 12. Resistencia fácil del original: DC 12. |

## Pruebas «X-en-6» → DC

Los módulos OSR expresan muchas probabilidades como «X-en-6» (forzar puertas, oír ruidos, una trampa que salta). Conviértelas a DC buscando la probabilidad equivalente con un d20 a pelo (bono 0):

| Original | Probabilidad | DC en Hagstone |
|---|---|---|
| 1-en-6 | ~17 % | DC 18 |
| 2-en-6 | ~33 % | DC 15 |
| 3-en-6 | ~50 % | DC 12 |
| 4-en-6 | ~67 % | DC 8 |
| 5-en-6 | ~83 % | DC 5 |

(Son las DC «a pelo»; recuerda que los personajes suman su bono, así que de hecho les saldrá mejor. Está bien: representan a aventureros competentes.)

## Habilidades especiales y tesoro

- **Habilidad especial potente** de un monstruo (paraliza, drena, petrifica) → dala en un **ataque con éxito** o pídele al objetivo un **tirada de resistencia** (d20 + modificador del atributo adecuado vs DC del monstruo). Si el original la ata a un número bajo, modela como «ocurre con un 18–20 natural del monstruo».
- **Experiencia (XP)**: **ignórala**. En Hagstone [no se sube con XP](../avance/avance.md).
- **Tesoro**: solo cuenta su **valor en oro y objetos**; el oro no da niveles. Convierte cualquier objeto mágico raro a algo del tono (muchas veces, una [hagstone](../hagstone/mineral.md)).

## Hordas y grupos grandes

Los módulos tiran «1d8 bandidos» o «2d6 kobolds». Con un grupo de **3 jugadores** eso machaca. Dos soluciones:

1. **Recortar el número** al **65–75 %** del original (redondeando a la baja): «2d6 orcos» → un grupo de 3–4.
2. **Regla de esbirros**: los secuaces sin nombre tienen **1 pg** y caen con cualquier golpe que acierte; atacan en grupo. Útil para que una horda dé sensación de horda sin alargar el combate.

## Ajuste para grupo pequeño (3 + 1 ocasional)

La campaña es de **3 jugadores fijos** y uno que viene a veces. Por defecto:

- Enemigos al **65–75 %** del recuento del módulo.
- Un **PNJ aliado o mercenario** (~5 gp/día) disponible en el hub para los sitios duros, que los jugadores pueden contratar.
- Los módulos OSR asumen 4–8 PJ; no los corras «a pelo» con 3 o será una carnicería.

## Flujo de trabajo del director

1. Abre el bloque del monstruo: copia CA, saca pg de los HD, pon el bono de ataque de los corchetes.
2. Las «X-en-6» del texto → DC con la tabla.
3. Recorta números de enemigos a grupo de 3.
4. Ignora XP; convierte tesoros raros al tono (hagstones, favores, cicatrices útiles).
5. Lo demás del módulo (mapas, PNJ, ganchos, facciones) **se usa tal cual**.
