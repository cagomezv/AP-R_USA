---
titulo: "Métodos de Monte Carlo"
curso: "Aprendizaje por refuerzo"
posicion: "Capítulo 05 de 12"
url: https://aaramirez.github.io/aprendizaje-por-refuerzo/05-monte-carlo.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Métodos de Monte Carlo

*Cuando nadie tiene la tabla de probabilidades del mundo, el agente todavía puede aprender: juega episodios completos y promedia lo que le pasó. Este capítulo presenta los métodos de Monte Carlo, con el Blackjack como banco de pruebas, el problema de explorar sin modelo y la forma de aprender de lo que hace otro.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/aprendizaje-por-refuerzo/05-monte-carlo.html.

## Aprender sin modelo: jugar y promediar

Yolanda Pinto revisó los registros de la zona de lavado y le trajo a Noemí Ferrer una mala noticia: el 0,8 de la maqueta es un promedio. A primera hora, con el piso recién lavado, los robots patinan mucho más; a media tarde, casi nada; y un robot cargado patina menos que uno vacío. Ulises Robles puede hacer que el simulador reproduzca todo eso, viaje por viaje, pero no puede escribir la tabla de probabilidades que necesita la programación dinámica del capítulo 4: son demasiados casos y nadie los conoce con exactitud.

Noemí necesita un método que aprenda el valor de cada casilla sin esa tabla, solo con viajes: los del simulador o los que los robots ya hicieron en el piso. Esos métodos existen y el más directo de todos tiene un nombre de casino.

> **Imagínalo así.** Si quieres saber cuánto tardas en llegar al trabajo, no hace falta modelar cada semáforo y cada embotellamiento de la ciudad. Anotas cuánto tardaste cada día durante un mes y sacas el promedio. Cuantos más días anotes, mejor es la estimación. No sabes por qué un día tardaste 50 minutos y otro 30: no hace falta saberlo para conocer el promedio.

Los **métodos de Monte Carlo** (*Monte Carlo methods*) estiman una cantidad promediando muchas muestras al azar. El nombre lo eligieron Stanislaw Ulam, John von Neumann y Nicholas Metropolis en los años cuarenta, por el casino de Mónaco, cuando usaban simulaciones con números aleatorios para calcular lo que no podían resolver con fórmulas. En refuerzo, la muestra es un **episodio completo** y la cantidad que se promedia es el **retorno** $G$ del capítulo 2: la suma descontada de las recompensas desde un estado hasta el final.

La justificación es la **ley de los grandes números** (*law of large numbers*): el promedio de muchas muestras independientes se acerca al valor esperado. Y el valor de un estado, $V_\pi(s)$, es justamente el retorno esperado desde $s$ siguiendo $\pi$. Si el robot pasa muchas veces por C5 siguiendo la misma política y se anota el retorno de cada vez, el promedio de esos retornos converge a $V_\pi(\text{C5})$. Donde la ecuación de Bellman promediaba sobre todos los destinos posibles, pesados con las probabilidades del modelo, Monte Carlo promedia sobre viajes completos que de verdad ocurrieron: el azar de los viajes hace el trabajo de las probabilidades. La ley de los grandes números está en [Probabilidad](https://aaramirez.github.io/mate-probabilidad/temario.html), y el uso de simulaciones para estimar en [Simulación](https://aaramirez.github.io/mate-simulacion/temario.html).

*Diagrama: **De dónde sale cada estimación.** Dos diagramas de respaldo (*backup diagrams*), que muestran qué información usa un método para actualizar el valor de un estado (círculo azul de arriba). Los puntos morados son acciones y los círculos, estados. A la izquierda, la programación dinámica del capítulo 4: mira todas las acciones y todos los resultados posibles, un solo paso adelante, y por eso necesita el modelo. A la derecha, Monte Carlo: sigue una sola trayectoria, la que de verdad ocurrió, hasta el final del episodio (cuadro verde), suma las recompensas de todo el camino (ámbar) y promedia ese retorno con los de otros episodios.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-por-refuerzo/05-monte-carlo.html#05-diagrama-1))

Para ver la diferencia en un problema donde el modelo existe pero es incómodo, este capítulo usa un juego de cartas: el **Blackjack** (también llamado veintiuno). El jugador quiere sumar con sus cartas lo más cerca posible de 21 sin pasarse; las figuras valen 10 y el as vale 1 u 11, lo que convenga. Juega contra el **crupier** (*dealer*), que muestra una de sus dos cartas. El jugador puede **pedir** carta (*hit*) o **plantarse** (*stick*); si pasa de 21, pierde. Cuando se planta, el crupier juega con una regla fija: pide hasta sumar 17 o más. Gana quien quede más cerca de 21 sin pasarse.

Como en el libro de Sutton y Barto, cada mano es un episodio con recompensa +1 si gana, 0 si empata y −1 si pierde, sin descuento ($\gamma = 1$). Las cartas salen de un mazo infinito (con reposición), así que contar las cartas que ya salieron no sirve. El estado tiene tres partes: la suma del jugador (de 12 a 21; con menos siempre conviene pedir), la carta visible del crupier (del as al 10) y si el jugador tiene un **as utilizable** (*usable ace*), un as que cuenta 11 sin pasarse. Son $10 \times 10 \times 2 = 200$ estados.

Con el modelo, la programación dinámica resolvería el Blackjack. Pero escribir el modelo es un trabajo serio: para saber qué pasa si el jugador se planta con 14 y el crupier muestra un 6, hay que calcular la probabilidad de cada mano final del crupier, que depende de cuántas cartas pide y de cómo cuenta sus ases. En cambio, simular una mano es trivial: repartir cartas al azar y seguir las reglas. Esa es la ventaja de Monte Carlo incluso cuando el modelo existe: le basta un simulador.

## Predicción de Monte Carlo: primera visita y toda visita

El primer problema, como en el capítulo 4, es la predicción: estimar $V_\pi$ para una política fija. La receta es jugar un episodio completo siguiendo $\pi$, calcular el retorno que siguió a cada estado visitado y sumarlo al promedio de ese estado.

El retorno se calcula mejor de atrás hacia adelante, desde el final del episodio, con la relación del capítulo 2:

$$
G_t = R_{t+1} + \gamma\, G_{t+1}
$$

En la última transición, $G$ es solo la última recompensa. En la anterior, la recompensa de ese paso más γ veces el retorno siguiente, y así hasta el principio. Un solo recorrido hacia atrás da el retorno de todos los pasos.

Para promediar no hace falta guardar todos los retornos. Si un estado ya tiene $N$ retornos promediados en $V$ y llega uno nuevo, $G$, el promedio nuevo es:

$$
V(s) \leftarrow V(s) + \frac{1}{N(s)}\,\big[G - V(s)\big]
$$

Es el **promedio incremental** (*incremental mean*) del bandido del capítulo 1, con su patrón de siempre: nueva estimación = vieja + paso × (objetivo − vieja). Aquí el objetivo es el retorno y el paso, $1/N$. La diferencia $G - V(s)$ es el error de la estimación en esa visita.

Queda un detalle. En la maqueta, un robot puede pasar dos veces por la misma casilla en un episodio: sale de C5, patina, vuelve a C5. ¿Qué retorno se promedia? Hay dos respuestas. El **Monte Carlo de primera visita** (*first-visit Monte Carlo*) usa solo el retorno que siguió a la primera visita del episodio. El **Monte Carlo de toda visita** (*every-visit Monte Carlo*) usa los retornos de todas las visitas. Los dos convergen al valor verdadero con suficientes episodios; el de primera visita tiene propiedades estadísticas más simples, porque sus muestras son independientes entre episodios, y es el que se usa en este capítulo.

*Diagrama: **Primera visita y toda visita.** Un episodio de la maqueta que pasa dos veces por la base: sale de C5, va a B5, el robot vuelve a C5 y después sigue por el atajo hasta el muelle. Arriba, las diez casillas en orden de tiempo, con la recompensa de cada paso (ámbar). Debajo de cada casilla, su retorno, calculado de atrás hacia adelante con γ = 0,9: 10 en E1, 8,90 en E2, y así hasta 3,74 en la primera visita a C5. La primera visita le da a C5 un solo retorno, 3,74. Toda visita promedia los dos retornos que siguieron a C5: 3,74 y 4,85.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-por-refuerzo/05-monte-carlo.html#05-diagrama-2))

En el Blackjack la distinción no importa: la suma del jugador solo sube, así que un estado nunca se repite en una mano. El laboratorio siguiente evalúa la política que se planta solo con 20 o 21, la misma que usan Sutton y Barto: es una política mala a propósito, para que el mapa de valor tenga relieve.

> **Laboratorio interactivo: Blackjack: el agente juega miles de manos y el mapa de valor se va llenando**
>
> En el modo «Predicción», pulsa «Jugar 1 mano» varias veces: lee las cartas, los estados que visitó el jugador y el retorno que se suma a cada uno (borde grueso en el mapa). Pulsa «Jugar 1.000 manos» y luego «Entrenar» hasta 500.000. Toca una casilla para ver su valor y cuántas visitas tiene. Después pasa a «Control con arranques exploratorios» y a «Control ε-suave», entrena de nuevo y mira la política aprendida.
>
> Se usa en la página: https://aaramirez.github.io/aprendizaje-por-refuerzo/05-monte-carlo.html#05-lab-1

Con 500.000 manos, el mapa de la izquierda (sin as utilizable) queda casi parejo: rojo en todas las sumas de 12 a 19, porque la política insiste en pedir carta y se pasa muy seguido, y azul en 20 y 21, donde se planta. Con 13 contra un 10 del crupier, el valor es −0,60: perder es mucho más probable que ganar. Con 20 contra un 10, el valor es 0,43. El mapa de la derecha (con as utilizable) es más claro y más irregular: con un as que puede bajar de 11 a 1, pedir carta es menos peligroso, y como esos estados son menos frecuentes, sus promedios tienen más ruido. Esa es otra propiedad de Monte Carlo: cada estado se estima con sus propias visitas, independiente de los demás, y los estados poco visitados quedan con estimaciones inseguras.

Lo mismo se puede hacer en la maqueta del almacén, donde además el valor verdadero se conoce gracias a la programación dinámica, y se puede medir el error.

> **Laboratorio interactivo: Episodios en la cuadrícula: mira cómo la estimación del valor se acerca al valor real con más episodios**
>
> A la izquierda, la estimación de Monte Carlo con el recorrido del último episodio (ámbar); a la derecha, el valor real de la misma política, calculado con el modelo. Pulsa «Un episodio» varias veces, luego «Entrenar» hasta 5.000 y mira bajar la curva del error. Repite con «Toda visita». Después cambia a «La óptima del capítulo 4»: ¿qué casillas se quedan sin estimar? Prueba entonces «En una casilla al azar».
>
> Se usa en la página: https://aaramirez.github.io/aprendizaje-por-refuerzo/05-monte-carlo.html#05-lab-2

Con la política al azar y episodios que salen siempre de la base, el error cuadrático medio frente al valor real baja de 2,08 tras 10 episodios a 0,99 tras 100, 0,21 tras 1.000 y 0,08 tras 5.000. La estimación de la base termina en −2,74, contra un valor real de −2,71. Con toda visita, el error final es algo mayor (0,13): en esta maqueta, con un robot que va y viene, las visitas repetidas de un mismo episodio están muy correlacionadas.

Con la política óptima pasa algo instructivo. El robot sigue casi siempre el rodeo, y hay casillas, como E5 y F5, a las que no llega nunca: tras 5.000 episodios, 2 de las 22 casillas siguen sin una sola visita y el error se queda en 0,68. Monte Carlo no puede estimar lo que no vive. Si cada episodio empieza en una casilla al azar, todas reciben visitas y el error baja a 0,31.

## Control de Monte Carlo con exploración

Predecir no es suficiente: Noemí quiere la mejor política. La idea es la iteración generalizada de política del capítulo 4: evaluar, mejorar, repetir. Pero aparece un obstáculo.

En el capítulo 4, la mejora elegía en cada estado la acción de mayor $q_\pi(s, a)$, y ese $q$ se calculaba con el modelo a partir de $V_\pi$. Sin modelo, conocer $V$ no sirve para decidir: saber que la casilla D4 vale 1,18 no dice qué acción lleva hacia las casillas buenas, porque no se sabe adónde lleva cada acción. Por eso, sin modelo, lo que se estima es directamente $Q_\pi(s, a)$: el retorno promedio después de tomar la acción $a$ en el estado $s$. Se calcula igual que $V$, pero se promedia por cada par de estado y acción. Con $Q$ en la mano, mejorar es fácil: en cada estado, la acción de mayor $Q$.

> **Imagínalo así.** Un turista que llega a una ciudad desconocida sabe qué barrios le gustan, pero no sabe qué bus lleva a cada uno. Saber que el barrio del puerto es lindo no le dice qué bus tomar en la esquina. Lo que le sirve es otra libreta: «en esta parada, el bus 12 me dejó en un lugar lindo; el 40, en uno feo». Esa libreta, con una calificación por parada y por bus, es Q.

El obstáculo es la **exploración**. Si la política es determinista y en un estado siempre toma la misma acción, el agente nunca prueba las otras y nunca sabrá si eran mejores: sus $Q$ se quedan sin datos. Es el dilema de explorar o explotar del capítulo 1, ahora en cada uno de los estados.

La primera solución es teórica pero clara: los **arranques exploratorios** (*exploring starts*). Cada episodio empieza en un estado elegido al azar y con una primera acción elegida al azar; de ahí en adelante sigue la política actual. Así, cada par de estado y acción tiene probabilidad de ser el punto de partida, y con suficientes episodios todos reciben visitas. El algoritmo **Monte Carlo con arranques exploratorios** (*Monte Carlo ES*) alterna: juega un episodio, actualiza los promedios de $Q$ de los pares visitados y, en cada estado visitado, pasa a la acción de mayor $Q$.

En el Blackjack, un arranque exploratorio es fácil: se reparte una mano con una suma, una carta del crupier y un as elegidos al azar, y la primera decisión se toma tirando una moneda. En el laboratorio, con 500.000 manos, la política aprendida sin as utilizable queda así: con 17 o más, plantarse siempre; con 13 a 16, plantarse casi siempre si el crupier muestra de 2 a 6 y pedir si muestra 7 o más o un as; con 12, pedir salvo contra un 4, un 5 o un 6. La idea detrás es razonable: con una carta baja visible, el crupier tiene que pedir y es probable que se pase, así que conviene no arriesgarse. Es muy parecida a la política óptima que publican Sutton y Barto, y a la **estrategia básica** (*basic strategy*) que se enseña en los casinos.

## Políticas ε-suaves

Los arranques exploratorios funcionan en un simulador, pero no en el almacén: no se puede teletransportar un robot real a una casilla al azar con una acción al azar. La alternativa es que la exploración esté dentro de la política misma.

Una **política suave** (*soft policy*) le da probabilidad mayor que cero a todas las acciones en todos los estados. La más usada es la **ε-codiciosa** (*ε-greedy*) del capítulo 1: con probabilidad $1 - \varepsilon$ toma la acción de mayor $Q$, y con probabilidad $\varepsilon$ (épsilon) elige una acción al azar. Pertenece a una familia más general, las **políticas ε-suaves** (*ε-soft policies*), las que dan a cada acción al menos $\varepsilon / |\mathcal{A}|$ de probabilidad, donde $|\mathcal{A}|$ es el número de acciones.

> **Imagínalo así.** Un cliente fiel pide casi siempre su plato favorito, pero una vez de cada diez pide algo al azar de la carta. La mayoría de las noches come bien; de vez en cuando descubre que el plato nuevo era mejor y cambia de favorito. Si nunca pidiera otra cosa, nunca lo sabría.

El **control de Monte Carlo con política ε-suave** (*on-policy first-visit Monte Carlo control*) hace lo mismo que el de arranques exploratorios, con una diferencia: todos los episodios empiezan normalmente y la política que juega es ε-codiciosa respecto de $Q$. La mejora ya no lleva a la política óptima a secas, sino a la mejor de las políticas ε-suaves: la que explora una fracción ε del tiempo y, el resto, elige bien. Es un precio que se paga por seguir explorando.

En el laboratorio del Blackjack, con ε = 0,1, la política aprendida en 500.000 manos se parece mucho a la de los arranques exploratorios: pide carta en 27 de los 100 estados sin as utilizable y se planta, en promedio, desde 14,7. Mueve ε y mira cómo cambia.

### Práctica (en la terminal): Monte Carlo en el Blackjack de Gymnasium

Vas a estimar el valor de la política que se planta con 20 o 21, a aprender una política mejor con control ε-suave y a comparar cuánto gana cada una en 50.000 manos. Usa el entorno `Blackjack-v1` de Gymnasium con `sab=True`, que aplica exactamente las reglas del libro de Sutton y Barto.

1. Entra a la carpeta `refuerzo` y activa el entorno:

```
# Windows
cd $HOME\refuerzo
.venv\Scripts\activate

# macOS y Linux
cd ~/refuerzo
source .venv/bin/activate
```

2. Guarda este programa como `blackjack_mc.py`:

```
"""Monte Carlo en el Blackjack de Gymnasium: predicción de primera visita y control con una política ε-suave."""
import time
from collections import defaultdict
import numpy as np
import gymnasium as gym

env = gym.make("Blackjack-v1", sab=True)   # sab=True: las reglas exactas de Sutton y Barto
rng = np.random.default_rng(42)

def jugar(politica, semilla=None):
    """Juega una mano completa. Devuelve la lista de (estado, acción) y la recompensa final (+1, 0 o −1)."""
    s, _ = env.reset(seed=semilla)
    pasos, fin, r = [], False, 0
    while not fin:
        a = politica(s)
        pasos.append((s, a))
        s, r, termina, trunca, _ = env.step(a)
        fin = termina or trunca
    return pasos, r

# 1) Predicción: el valor de "plantarse solo con 20 o 21". Acciones: 0 plantarse, 1 pedir carta.
fija = lambda s: 0 if s[0] >= 20 else 1
V, N = defaultdict(float), defaultdict(int)
t0 = time.time()
env.reset(seed=42)
for k in range(50_000):
    pasos, G = jugar(fija)                  # sin recompensas intermedias y γ = 1: el retorno es G
    vistos = set()
    for s, _ in pasos:
        if s in vistos:                     # primera visita (en Blackjack un estado no se repite)
            continue
        vistos.add(s)
        N[s] += 1
        V[s] += (G - V[s]) / N[s]           # promedio incremental
print(f"1) Prediccion, 50.000 manos ({time.time() - t0:.0f} s)")
print("   V(20, crupier 10, sin as) =", round(V[(20, 10, 0)], 3))
print("   V(13, crupier 10, sin as) =", round(V[(13, 10, 0)], 3))
print("   V(21, crupier A, con as)  =", round(V[(21, 1, 1)], 3))

# 2) Control: Monte Carlo de primera visita con una política ε-suave (ε = 0,1).
EPS = 0.1
Q = defaultdict(lambda: np.zeros(2))
NQ = defaultdict(lambda: np.zeros(2))

def suave(s):
    if rng.random() < EPS:
        return int(rng.integers(2))
    q = Q[s]
    return int(rng.integers(2)) if q[0] == q[1] else int(np.argmax(q))

t0 = time.time()
for k in range(200_000):
    pasos, G = jugar(suave)
    vistos = set()
    for s, a in pasos:
        if (s, a) in vistos:
            continue
        vistos.add((s, a))
        NQ[s][a] += 1
        Q[s][a] += (G - Q[s][a]) / NQ[s][a]
print(f"2) Control epsilon-suave, 200.000 manos ({time.time() - t0:.0f} s)")

codiciosa = lambda s: int(np.argmax(Q[s])) if s in Q else (0 if s[0] >= 20 else 1)
print("   Politica aprendida sin as utilizable (P = pide carta, . = se planta)")
print("   suma  A 2 3 4 5 6 7 8 9 10")
for suma in range(21, 11, -1):
    fila = " ".join("P" if codiciosa((suma, d, 0)) else "." for d in range(1, 11))
    print(f"   {suma:>4}  {fila}")

def evaluar(politica, n=50_000):
    env.reset(seed=7)
    res = np.array([jugar(politica)[1] for _ in range(n)])
    return (res > 0).mean(), (res == 0).mean(), res.mean()

for nombre, pol in [("plantarse con 20 o 21", fija),
                    ("plantarse con 17 o mas", lambda s: 0 if s[0] >= 17 else 1),
                    ("aprendida (sin explorar)", codiciosa)]:
    g, e, m = evaluar(pol)
    print(f"   {nombre:<26} gana {g:.1%}  empata {e:.1%}  ganancia media por mano {m:+.3f}")
```

3. Córrelo. Juega 350.000 manos en total y tarda unos minutos (en el equipo de prueba, unos seis):

```
# Windows
python blackjack_mc.py

# macOS y Linux
python3 blackjack_mc.py
```

**Qué observar:** la predicción da valores cercanos a los del laboratorio: unos 0,42 para 20 contra un 10 y unos −0,56 para 13 contra un 10. La política aprendida sin as utilizable se planta con 17 o más, pide con 12 a 16 contra un 7, 8, 9, 10 o as, y casi siempre se planta con 13 a 16 contra un 2 a 6; alguna casilla puede salir distinta, porque 200.000 manos todavía dejan ruido en los estados poco frecuentes. Al jugar sin explorar, la política que se planta con 20 o 21 gana el 30,0 % de las manos y pierde en promedio 0,345 fichas por mano; plantarse con 17 o más mejora a −0,077, y la aprendida llega a −0,049, con 43,1 % de manos ganadas. Ni la mejor política le gana a la casa: el Blackjack está diseñado para que el crupier tenga ventaja. Las cifras exactas cambian con otra versión de Gymnasium o numpy.

## *On-policy* y *off-policy*: aprender de lo que hace otro

El control ε-suave tiene una incomodidad: la política que aprende es la misma que explora. Lo que se obtiene es la mejor política que todavía juega al azar una vez de cada diez, no la mejor política a secas. Sería mejor separar los dos papeles: una política que explora y genera los datos, y otra que se evalúa y se mejora.

Los métodos donde la política que actúa es la misma que se aprende se llaman **dentro de política** u ***on-policy***. Los métodos que aprenden una política a partir de datos generados por otra se llaman **fuera de política** u ***off-policy***. En estos, la que genera los datos es la **política de comportamiento** (*behavior policy*), $b$, y la que se quiere evaluar o mejorar es la **política objetivo** (*target policy*), $\pi$.

> **Imagínalo así.** Un aprendiz de cocina quiere saber cómo saldría el menú si lo preparara la chef con sus recetas exactas, pero solo tiene las notas de las noches en que cocinó un ayudante que improvisaba. Las noches en que el ayudante hizo justo lo que habría hecho la chef sirven, y mucho; las noches en que hizo algo que la chef nunca haría no dicen nada sobre ella.

Hay una condición mínima: todo lo que $\pi$ podría hacer, $b$ tiene que hacerlo al menos de vez en cuando. Si en algún estado la política objetivo toma una acción que la de comportamiento nunca toma, los datos no dicen nada sobre esa acción. Se llama **supuesto de cobertura** (*coverage assumption*).

La herramienta para corregir la diferencia entre las dos políticas es el **muestreo de importancia** (*importance sampling*). Cada episodio recibe un peso: el producto, a lo largo de sus decisiones, de la probabilidad de cada acción según $\pi$ dividida por su probabilidad según $b$. Ese peso, la **razón de muestreo de importancia** (*importance sampling ratio*), se escribe $\rho$ (ro):

$$
\rho = \prod_{t} \frac{\pi(A_t \mid S_t)}{b(A_t \mid S_t)}
$$

Un episodio que $\pi$ habría jugado más seguido que $b$ pesa más de 1; uno que $\pi$ nunca jugaría pesa 0. Hay dos formas de promediar. El **muestreo de importancia ordinario** (*ordinary importance sampling*) suma $\rho \cdot G$ de todos los episodios y divide por la cantidad de episodios. El **muestreo de importancia ponderado** (*weighted importance sampling*) divide por la suma de los pesos. El ordinario no tiene sesgo, pero su varianza puede ser enorme; el ponderado tiene un sesgo pequeño que desaparece con más datos y una varianza mucho menor. En la práctica se prefiere el ponderado.

*Diagrama: **Aprender de lo que hace otro.** Arriba, de izquierda a derecha: la política de comportamiento (rosa, la que explora) juega manos pidiendo o plantándose al azar; cada mano recibe un peso ρ; con esos pesos se estima el valor de la política objetivo (morado), que se planta solo con 20 o 21. Abajo, dos manos desde el mismo estado. En la de la izquierda, las tres decisiones al azar coinciden con las de la política objetivo, y cada una aporta un factor 1 / 0,5 = 2: la mano pesa 8. En la de la derecha, la primera decisión ya es distinta (plantarse con 13), así que el peso es 0 y la mano no cuenta.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-por-refuerzo/05-monte-carlo.html#05-diagrama-3))

El laboratorio siguiente repite un experimento clásico de Sutton y Barto. Se evalúa un solo estado del Blackjack (el jugador suma 13 con un as utilizable y el crupier muestra un 2) con la política que se planta con 20 o 21, pero con manos jugadas por una política al azar. El valor verdadero, calculado con cien millones de manos, es −0,277.

> **Laboratorio interactivo: Muestreo de importancia ordinario y ponderado: la misma información, dos promedios**
>
> A la izquierda, la estimación de las dos variantes en una sola corrida de 10.000 manos, con el eje de manos en escala logarítmica. Pulsa «Otra corrida» varias veces y mira cuál salta más al principio. A la derecha, pulsa «Promediar 100 corridas» para ver el error cuadrático medio de cada una.
>
> Se usa en la página: https://aaramirez.github.io/aprendizaje-por-refuerzo/05-monte-carlo.html#05-lab-3

Los números confirman la teoría. Con 10 manos, el error cuadrático medio del ordinario es 1,21 y el del ponderado, 0,51. Con 100 manos, 0,110 y 0,095. Con 10.000, los dos bajan a 0,001. En una corrida suelta, el ordinario puede dar valores imposibles, como −2, porque un solo episodio con peso 4 u 8 domina el promedio; el ponderado siempre queda entre −1 y +1.

Los métodos *off-policy* son más generales que los *on-policy*: estos son el caso particular donde $b = \pi$. Permiten aprender la política codiciosa mientras se explora, aprender de los registros de un sistema anterior o de las demostraciones de una persona. A cambio, convergen más lento y con más varianza. El capítulo 7 presenta Q-learning, un método *off-policy* que no necesita pesos.

## El costo: esperar al final del episodio

Monte Carlo tiene virtudes claras: no necesita modelo, estima cada estado con sus propias visitas (un error en un estado no contamina a otros), puede concentrarse en los estados que importan y no supone que el estado cumpla perfectamente la propiedad de Markov, porque usa retornos reales.

Pero tiene un costo que el título de esta sección anticipa: **solo aprende cuando el episodio termina**. El retorno de un estado no se conoce hasta el final, y hasta entonces no hay nada que promediar.

> **Imagínalo así.** Un estudiante que solo se entera de su nota al final del semestre no sabe, durante el semestre, qué temas lleva bien y cuáles mal. Si el semestre es corto, no importa mucho. Si dura años, o si no termina nunca, esperar la nota final para corregir es un pésimo plan.

En la maqueta, un episodio de la política al azar dura en promedio 37 pasos, y alguno llega al tope de 100. Durante todos esos pasos, el robot no corrige nada. En problemas donde los episodios duran miles de pasos, la espera es enorme. En las **tareas continuas** (*continuing tasks*) del capítulo 2, que no terminan nunca, como mantener un centro de datos frío o administrar el tráfico de una red, Monte Carlo directamente no se puede usar.

Hay un segundo costo, menos visible: la **varianza** (*variance*). El retorno de un episodio suma muchas recompensas, y cada una depende del azar de muchos pasos: un resbalón al principio cambia todo lo que sigue. Por eso los retornos de un mismo estado varían mucho de un episodio a otro, y hacen falta muchos episodios para que el promedio se estabilice.

> **Un caso real.** El Blackjack fue uno de los primeros juegos resueltos con simulación por computadora. En 1956, cuatro ingenieros del ejército de los Estados Unidos (Roger Baldwin, Wilbert Cantey, Herbert Maisel y James McDermott) publicaron una estrategia casi óptima calculada a mano con calculadoras de escritorio durante meses. En 1962, el matemático Edward Thorp publicó «Beat the Dealer», con estrategias refinadas gracias a simulaciones en una computadora IBM 704 que jugaba millones de manos, y además mostró que con un mazo finito, contando las cartas que ya salieron, el jugador puede tener ventaja. La estrategia que aprende el laboratorio con 500.000 manos simuladas es, en lo esencial, la que aquellos pioneros tardaron años en calcular.

> **En la práctica.** **Los registros de los robots.** Noemí tiene un tesoro: los registros de dos años de viajes de los doce robots, con cada casilla, cada orden y cada resbalón. Con Monte Carlo podría estimar el valor de cada casilla sin modelo. Pero se topa con el supuesto de cobertura: los robots siguen rutas programadas a mano, siempre las mismas, así que hay pasillos que ningún robot recorrió jamás y acciones que nunca se tomaron. Para la política actual, los registros sirven; para evaluar una política distinta, no. Le propone a Teodoro dos cosas: que los robots varíen un poco sus rutas en las horas de poco movimiento, para empezar a cubrir los demás caminos, y seguir probando políticas en el simulador de Ulises. Ulises le pregunta si hace falta esperar a que termine cada viaje para aprender. Esa pregunta es el capítulo 6.

## La idea clave

Sin modelo, el valor se estima con muestras: se juegan episodios completos y se promedia el retorno que siguió a cada estado. No hace falta conocer el mundo, basta con vivirlo muchas veces. El promedio puede usar la primera visita a cada estado o todas. Para controlar, se estima Q en vez de V, porque sin modelo V no dice qué acción tomar, y se sigue la iteración generalizada de política. Hace falta explorar: con arranques exploratorios, con políticas ε-suaves o con una política de comportamiento distinta de la política objetivo y muestreo de importancia. El costo de Monte Carlo es esperar al final de cada episodio y tolerar la varianza de los retornos completos.

## Pruébate

### Pruébate

- **¿Qué necesita un método de Monte Carlo en lugar del modelo del entorno?**
  Respuesta: Episodios completos de experiencia, reales o simulados: con eso promedia los retornos que siguieron a cada estado.
- **¿Por qué, sin modelo, conviene estimar Q en vez de V para mejorar la política?**
  Respuesta: Porque para elegir una acción a partir de V hay que saber adónde lleva cada acción, y eso es el modelo; con Q, basta con elegir la acción de mayor valor en cada estado.
- **En un episodio, el robot pasa por C5 en el paso 0 y en el paso 2. ¿Qué retornos usa el Monte Carlo de primera visita para C5 y cuáles el de toda visita?**
  Respuesta: El de primera visita usa solo el retorno desde el paso 0; el de toda visita usa los dos, el del paso 0 y el del paso 2.
- **¿Para qué sirven los arranques exploratorios y por qué no se pueden usar con un robot real?**
  Respuesta: Para que todos los pares de estado y acción tengan probabilidad de ser visitados, empezando cada episodio en un estado y una acción al azar. Con un robot real no se puede empezar en cualquier casilla con cualquier acción a voluntad.
- **Una mano jugada por la política al azar tiene tres decisiones, y las tres coinciden con las de la política objetivo determinista. ¿Cuánto vale su peso de muestreo de importancia?**
  Respuesta: Cada decisión aporta 1 / 0,5 = 2, así que el peso es 2 × 2 × 2 = 8.
- **¿Por qué Monte Carlo no sirve para una tarea continua?**
  Respuesta: Porque solo aprende cuando el episodio termina y calcula el retorno completo; en una tarea que no termina, ese momento nunca llega.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Por qué el error de un promedio de Monte Carlo baja como uno sobre la raíz del número de muestras, y qué significa eso para el costo de ganar un decimal de precisión?
   Pista: busca «Monte Carlo error 1/sqrt(n) standard error».
2. ¿Qué es la búsqueda de árbol de Monte Carlo (MCTS) y cómo la combinó AlphaGo con redes neuronales?
   Pista: busca «Monte Carlo tree search UCT AlphaGo».
3. ¿Por qué el muestreo de importancia ordinario puede tener varianza infinita, aunque su promedio sea correcto?
   Pista: busca el ejemplo 5.5 del libro de Sutton y Barto, «infinite variance».
4. ¿Por qué con un mazo finito el estado de tres partes del Blackjack deja de cumplir la propiedad de Markov?
   Pista: piensa en qué información adicional usa un contador de cartas.
5. ¿Qué son los métodos de reducción de varianza en simulación, como las variables de control o las variables antitéticas?
   Pista: busca «variance reduction control variates antithetic variates».

## Para saber más

### Para saber más

- [Reinforcement Learning: An Introduction, capítulo 5](http://incompleteideas.net/book/the-book-2nd.html) · los métodos de Monte Carlo en el libro de Sutton y Barto (2.ª ed., 2018), con el Blackjack, gratuito, en inglés
- [Blackjack en Gymnasium](https://gymnasium.farama.org/environments/toy_text/blackjack/) · el entorno de la práctica, sus reglas y la opción sab, en inglés
- [Spinning Up: conceptos clave](https://spinningup.openai.com/en/latest/spinningup/rl_intro.html) · políticas, retornos y funciones de valor, en inglés
- [Método de Monte Carlo](https://es.wikipedia.org/wiki/M%C3%A9todo_de_Montecarlo) · la historia y los usos del método fuera del refuerzo, en español
