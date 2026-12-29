# Convertir módulos

Hagstone puede correr módulos de otros juegos **sin reescribirlos**: traen casi todo lo que hace falta en los bloques de monstruo y solo hay que **traducir unos pocos campos**.

## Tabla de conversión rápida

| Campo del módulo | En Hagstone |
|---|---|
| **CA ascendente** [entre corchetes] | **CA tal cual**. Es la misma escala. Si solo da CA descendente, CA Hagstone ≈ 19 − (CA descendente). |
| **Dados de Golpe (HD)** | **Puntos de golpe**: d8 por HD (media 4–5 por dado, o tirada). Un monstruo de 3 HD ≈ 14 pg. |
| **THAC0 / ataque [+X]** | **Ataque = +X** (el bono que el módulo suele traer entre corchetes). Cuando el bicho ataca, el jugador tira **d20 + DES contra DC 10 + ese ataque**. Si solo hay THAC0: ataque ≈ 20 − THAC0. |
| **Daño en dados** | **Daño fijo**: la media redondeada al alza (d4 → 3, d6 → 4, d8 → 5, d10 → 6, 2d6 → 7). No se tira. |
| **Movimiento en pasos** | **Zonas por turno**: 6–12 pasos = 1 zona; 13–15 = 2 zonas. Los alcances, en la tabla de [Combate](../combate/combate.md#zonas-y-alcances). |
| **Tiradas de salvación** (Sv D14, W15…) | El bicho **no tira nunca**: si resiste un conjuro, tira el lanzador contra **DC 10 + su modificador** en el atributo que pida el conjuro (sin atributos, +0). Bicho duro: +2. |
| **Atributos** (DES, PER…) | Si el módulo no los trae, ponlos a ojo: 0 lo normal, +1/+2 para lo ágil o lo despierto. **Ini = 10 + DES + PER**. Lo que no escribas, 0. |

## Pruebas «X-en-6» → DC

Los módulos expresan muchas probabilidades como «X-en-6» (forzar puertas, oír ruidos, una trampa que salta). Conviértelas a DC buscando la probabilidad equivalente con un d20 a pelo (bono 0):

| Original | Probabilidad | DC en Hagstone |
|---|---|---|
| 1-en-6 | ~17 % | DC 18 |
| 2-en-6 | ~33 % | DC 15 |
| 3-en-6 | ~50 % | DC 12 |
| 4-en-6 | ~67 % | DC 8 |
| 5-en-6 | ~83 % | DC 5 |

(Son las DC «a pelo»; recuerda que los personajes suman su bono, así que de hecho les saldrá mejor. Está bien: representan a aventureros competentes.)

## Habilidades especiales y tesoro

- **Habilidad especial potente** de un monstruo (paraliza, drena, petrifica) → dala cuando su ataque te toca (tiras tu defensa) o pídele al objetivo una **tirada de salvación** (d20 + modificador del atributo adecuado vs la DC del monstruo). Si el original la ata a un número bajo, modela como que salta cuando el jugador **pifia la defensa** (un 1 natural).
- **Experiencia (XP)**: **ignórala**. En Hagstone [no se sube con XP](../avance/avance.md).
- **Tesoro**: solo cuenta su **valor en oro y objetos**; el oro no da niveles. Convierte cualquier objeto mágico raro a algo del tono (muchas veces, una [hagstone](../hagstone/mineral.md)).

## Hordas y grupos grandes

Los módulos tiran «1d8 bandidos» o «2d6 trasgos». Con un grupo de **3 o 4 jugadores** eso puede machacar. Dos soluciones:

1. **Recortar el número** al **65–75 %** del original (redondeando a la baja): «2d6 orcos» → un grupo de 3–4.
2. **Esbirros**: los secuaces sin nombre van con las [reglas de esbirros](../combate/combate.md#esbirros) — **1 pg** cada uno, en banda, con un ataque por asalto. Útil para que una horda dé sensación de horda sin alargar el combate.

## Ajuste para grupo pequeño

Con grupos pequeños (3–4 PJ), por defecto:

- Enemigos al **65–75 %** del recuento del módulo.
- Un **PNJ aliado o mercenario** (~5 gp/día) disponible en el lugar seguro para los sitios duros, que los jugadores pueden contratar.
- Los módulos asumen 4–8 PJ; no los corras «a pelo» con 3 o será una carnicería.

## Flujo de trabajo del director

1. Abre el bloque del monstruo: copia la CA, saca los pg de los HD, pon el ataque de los corchetes, el daño como cifra fija, DES y PER a ojo e **Ini = 10 + DES + PER**.
2. Las «X-en-6» del texto → DC con la tabla.
3. Recorta números de enemigos a grupo de 3.
4. Ignora XP; convierte tesoros raros al tono (hagstones, favores, cicatrices útiles).
5. Lo demás del módulo (mapas, PNJ, ganchos, facciones) **se usa tal cual**.
