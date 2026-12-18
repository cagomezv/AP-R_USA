---
titulo: "Procesos de decisión de Markov (MDP)"
curso: "Aprendizaje por refuerzo"
posicion: "Capítulo 02 de 12"
url: https://aaramirez.github.io/aprendizaje-por-refuerzo/02-procesos-de-decision-de-markov.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Procesos de decisión de Markov (MDP)

*Antes de que el robot aprenda nada hay que escribir con precisión qué mundo enfrenta: dónde puede estar, qué puede hacer, qué tan seguido le sale lo que intenta y qué se le paga. Ese lenguaje, el proceso de decisión de Markov, es el que usa todo el curso.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/aprendizaje-por-refuerzo/02-procesos-de-decision-de-markov.html.

## Estados y la propiedad de Markov: el presente resume el pasado

Después de la primera reunión, Noemí se sentó con Yolanda Pinto, la supervisora de piso, a escribir las reglas de la maqueta. Yolanda conoce cada pasillo: «en la zona de lavado el piso queda mojado y los robots patinan de costado; dos de cada diez veces no van adonde querían». Noemí necesitaba convertir frases como esa en algo que una computadora pudiera usar. La herramienta es el **proceso de decisión de Markov** (*Markov decision process*, MDP): una descripción matemática de cualquier problema donde alguien decide paso a paso en un mundo con azar.

Un MDP tiene cinco piezas: estados, acciones, transiciones, recompensas y un factor de descuento. La primera es el **estado** (*state*): la descripción de la situación en un momento dado. En la maqueta, el estado es la casilla donde está el robot. En un juego de ajedrez, la posición de las piezas y a quién le toca. En un termostato, la temperatura actual.

> **Imagínalo así.** Piensa en una partida de ajedrez que encuentras a medio jugar sobre una mesa. No sabes qué jugadas llevaron hasta ahí, y no te hace falta: la posición de las piezas contiene todo lo que necesitas para decidir la próxima jugada. La historia es interesante, pero no cambia qué movimientos son buenos ahora.

Esa es la **propiedad de Markov** (*Markov property*), por el matemático ruso Andréi Márkov: el futuro depende solo del estado presente, no del camino por el que se llegó. En símbolos, la probabilidad de lo que pase después, dado todo el pasado, es la misma que dado solo el estado actual. Un buen estado es un resumen suficiente de la historia.

No todo cumple la propiedad tal como viene. Si el estado de un péndulo fuera solo una foto, no sabrías si se está cayendo o levantando: la misma imagen sale de dos historias distintas. La solución es agregar al estado lo que falta, en este caso las velocidades. Por eso, en Gymnasium, el estado de CartPole son cuatro números: posición y velocidad del carro, y ángulo y velocidad del péndulo.

*Diagrama: **La propiedad de Markov.** A la izquierda, el robot está en E3 y la línea punteada muestra cómo llegó (por C4, D4 y E4). Para el futuro no importa: desde E3, la acción «arriba» tiene siempre las mismas probabilidades. A la derecha, dos péndulos idénticos, inclinados 14 grados: uno se está cayendo (flecha roja) y el otro se está levantando (flecha morada). Una foto sola no es un estado de Markov; con las velocidades, sí.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-por-refuerzo/02-procesos-de-decision-de-markov.html#02-diagrama-1))

Cuando el agente no puede ver todo lo que importa (un robot cuya cámara no ve detrás de las estanterías), el problema es un **MDP parcialmente observable** (*partially observable MDP*, POMDP). Es más difícil, y en la práctica se suele aliviar agregando memoria al agente, por ejemplo recordando las últimas observaciones. En este curso los estados se ven completos. Si cambias las decisiones por puro azar, sin agente, lo que queda es una **cadena de Markov** (*Markov chain*), que se estudia a fondo en [Procesos estocásticos](https://aaramirez.github.io/mate-procesos-estocasticos/temario.html).

## Acciones y transiciones con azar

La segunda pieza son las **acciones** (*actions*): lo que el agente puede hacer en cada estado. El robot tiene cuatro: arriba, derecha, abajo e izquierda, numeradas 0, 1, 2 y 3. En otros problemas las acciones dependen del estado (un caballo de ajedrez no puede saltar fuera del tablero) o son números continuos, como la fuerza de un motor.

La tercera pieza es la que conecta las dos primeras: las **transiciones** (*transitions*). Dicen, para cada estado $s$ y cada acción $a$, con qué probabilidad se llega a cada estado siguiente $s'$. Se escribe $p(s' \mid s, a)$, que se lee «la probabilidad de $s'$ dado $s$ y $a$». El conjunto de esas probabilidades es la **dinámica** (*dynamics*) del entorno; si además incluye las recompensas, se dice que es el **modelo** (*model*) del entorno.

Si cada acción lleva siempre al mismo lugar, el entorno es **determinista** (*deterministic*). La maqueta no lo es: por el piso resbaloso, el robot va adonde quiere con probabilidad 0,8 y patina hacia cada costado con probabilidad 0,1. Nunca patina hacia atrás, y si el movimiento lo lleva contra una estantería o el borde, se queda donde estaba.

*Diagrama: **Una transición con azar.** A la izquierda, el robot en E3 quiere ir hacia arriba (flecha morada); las flechas punteadas marcan adónde puede patinar. A la derecha, la misma transición como un árbol: del estado E3 sale la acción «arriba» y de ella, tres ramas con su probabilidad. Con 0,8 llega a E2 y paga −0,1; con 0,1 patina a F3 y paga −0,1; con 0,1 patina al foso, paga −10 y el episodio termina. Abajo, la recompensa esperada de esa acción: −1,09, casi toda por el riesgo del foso.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-por-refuerzo/02-procesos-de-decision-de-markov.html#02-diagrama-2))

> **Imagínalo así.** Las transiciones son como lanzar un dardo a la diana. Apuntas al centro (eso es la acción) y la mayoría de las veces le das, pero a veces el dardo se desvía. No controlas dónde cae: controlas a qué apuntas. Un buen jugador aprende a apuntar teniendo en cuenta cuánto se desvía.

> **Laboratorio interactivo: Arma una cuadrícula con premios, trampas y un piso resbaloso, y mira las trayectorias posibles**
>
> Elige una herramienta y toca casillas para cambiar la maqueta. Las flechas son el plan del robot (el camino más corto al premio) y los porcentajes, adónde puede terminar su próximo paso. Lanza 100 trayectorias con la probabilidad de patinar en 0 y en 0,2, y compara cuántas llegan. Después pon una estantería que proteja el camino.
>
> Se usa en la página: https://aaramirez.github.io/aprendizaje-por-refuerzo/02-procesos-de-decision-de-markov.html#02-lab-1

Con el piso seco, el mismo plan produce siempre el mismo viaje: los siete pasos del atajo. Con probabilidad 0,2 de patinar, el mismo plan produce viajes distintos, y una parte termina en el foso o la rampa. Esa es la razón por la que, en un MDP, el agente no puede limitarse a planificar una secuencia de movimientos: necesita saber qué hacer **en cada estado**, porque no sabe en cuál va a terminar.

### Práctica (en la terminal): Las transiciones de FrozenLake, leídas del modelo

FrozenLake es el entorno de Gymnasium más parecido a la maqueta: un lago congelado de 4 × 4 con hoyos, donde el agente resbala. Vas a leer sus probabilidades de transición directamente del entorno. Entra a `refuerzo` y activa el entorno, como en el capítulo 1.

1. Guarda este programa como `transiciones.py`:

```
"""Las transiciones con azar de FrozenLake, leídas directamente del modelo del entorno.

FrozenLake: un lago congelado de 4 x 4. S inicio, F hielo, H hoyo, G meta.
Acciones de FrozenLake: 0 izquierda, 1 abajo, 2 derecha, 3 arriba.
Uso: python transiciones.py
"""
import gymnasium as gym
import numpy as np

ACC = ["izquierda", "abajo", "derecha", "arriba"]

env = gym.make("FrozenLake-v1", is_slippery=True)
print("El lago:")
for fila in env.unwrapped.desc:
    print("  " + " ".join(c.decode() for c in fila))
print("Estados:", env.observation_space.n, "· acciones:", env.action_space.n)

# El modelo completo: P[estado][accion] = [(probabilidad, estado siguiente, recompensa, terminado), ...]
P = env.unwrapped.P
print("\nDesde el estado 0 (la S, esquina de arriba a la izquierda):")
for a in range(4):
    print(f"  {ACC[a]:9} ->", [(round(p, 2), s2, r, fin) for p, s2, r, fin in P[0][a]])

# El mismo lago con nuestro piso: 80 % adonde quiere, 10 % a cada costado, y nuestras recompensas
env2 = gym.make("FrozenLake-v1", is_slippery=True, success_rate=0.8, reward_schedule=(10, -10, -0.1))
print("\nCon success_rate=0.8, desde el estado 4 hacia abajo:")
print("  ", [(round(p, 2), s2, r, fin) for p, s2, r, fin in env2.unwrapped.P[4][1]])

# 1.000 episodios con un agente al azar en el lago original
env.action_space.seed(42)
llega = 0
for ep in range(1000):
    s, _ = env.reset(seed=ep)
    terminado = truncado = False
    while not (terminado or truncado):
        s, r, terminado, truncado, _ = env.step(env.action_space.sample())
    llega += r > 0
print(f"\nAl azar en el lago original llega a la meta {llega} de 1000 veces")
```

2. Córrelo:

```
# Windows
python transiciones.py

# macOS y Linux
python3 transiciones.py
```

3. Compara la lista de cada acción con la regla del piso: ¿cuántos destinos tiene y con qué probabilidad?

**Qué observar:** cada acción tiene tres destinos de probabilidad 1/3: el lago original resbala mucho más que la maqueta, y a veces dos destinos coinciden porque el agente choca con el borde (Gymnasium los lista por separado). En la esquina, «izquierda» deja al agente en el estado 0 con probabilidad 2/3. Con `success_rate=0.8` y `reward_schedule`, FrozenLake usa exactamente las reglas de la maqueta: 0,8 al destino, 0,1 a cada lado, −0,1 por paso y −10 en el hoyo (el estado 5). Lo que FrozenLake no tiene son estanterías. Al azar, el agente llega a la meta muy pocas veces (21 de 1.000 con gymnasium 1.4; con otra versión puede variar un poco).

## La recompensa y el retorno

La cuarta pieza es la **recompensa** (*reward*). Después de cada acción, el entorno paga un número $R_{t+1}$, que depende de dónde estaba el agente, qué hizo y adónde llegó. La regla que asigna esos números es la **función de recompensa** (*reward function*). En la maqueta: −0,1 por cada paso, +10 al llegar al muelle (en lugar del −0,1) y −10 al caer en el foso o por la rampa.

El agente no quiere la recompensa del próximo paso: quiere la suma de todas las que vienen. Esa suma se llama **retorno** (*return*) y se escribe $G_t$:

$$
G_t = R_{t+1} + R_{t+2} + R_{t+3} + \dots + R_T
$$

donde $T$ es el último paso del episodio. Con las reglas de la maqueta y sin resbalones, el atajo de 7 pasos tiene un retorno de $6 \times (-0{,}1) + 10 = 9{,}4$; el rodeo de 11 pasos, $10 \times (-0{,}1) + 10 = 9{,}0$; y un camino de 3 pasos que termina en el foso, $2 \times (-0{,}1) - 10 = -10{,}2$.

El retorno resuelve, en el papel, el problema de asignación de crédito del capítulo 1: cada acción se juzga por todo lo que vino después, no por la recompensa inmediata. El primer paso del atajo paga −0,1, pero su retorno es 9,4, porque de él depende el premio.

## El descuento γ: cuánto vale el futuro

La quinta pieza responde una pregunta que la suma simple deja abierta: ¿vale lo mismo un premio ahora que uno dentro de mil pasos? Casi nunca. El **factor de descuento** (*discount factor*) $\gamma$ (la letra griega gamma), un número entre 0 y 1, multiplica cada recompensa futura por $\gamma$ una vez por cada paso de espera:

$$
G_t = R_{t+1} + \gamma R_{t+2} + \gamma^2 R_{t+3} + \dots = \sum_{k=0}^{\infty} \gamma^k R_{t+k+1}
$$

> **Imagínalo así.** Es la lógica del dinero: cien pesos hoy valen más que cien pesos dentro de un año, porque hoy puedes usarlos o invertirlos, y porque quizá dentro de un año no lleguen. Cuanto más incierto o lejano es un pago, menos vale hoy. El descuento hace lo mismo con las recompensas.

Con $\gamma = 0{,}9$, una recompensa que llega dentro de un paso vale el 90 %; dentro de dos, el 81 %; dentro de diez, el 35 %. Con $\gamma = 0$ el agente es miope: solo le importa la próxima recompensa. Con $\gamma$ cerca de 1 es paciente y mira lejos. Una regla práctica: el agente mira, más o menos, $1/(1-\gamma)$ pasos hacia adelante; con $\gamma = 0{,}9$, unos 10; con 0,99, unos 100. Ese número se llama el **horizonte** (*horizon*) efectivo.

El descuento cambia qué camino conviene. Sin resbalones y con $\gamma = 0{,}9$, el retorno descontado del atajo es 4,85 y el del rodeo, 2,84: el premio del atajo llega 4 pasos antes y pesa $0{,}9^6 = 0{,}53$, mientras el del rodeo pesa $0{,}9^{10} = 0{,}35$. El descuento premia llegar antes, aunque los pasos no costaran nada.

*Diagrama: **El descuento, paso a paso.** Cada fila es un valor de γ y cada barra, el peso que recibe la recompensa de ese paso. Con γ = 0,5 las barras caen a casi cero en cuatro o cinco pasos; con 0,9 bajan suave; con 0,99 casi no bajan. Las barras ámbar marcan cuándo llega el premio del atajo (paso 7) y del rodeo (paso 11). A la derecha, el retorno de cada camino sin resbalones: con γ = 0,5 los dos valen casi nada, porque el premio queda demasiado lejos para un agente tan miope.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-por-refuerzo/02-procesos-de-decision-de-markov.html#02-diagrama-3))

Hay una forma de escribir el retorno que el capítulo 3 usa en todas partes. Si sacas la primera recompensa de la suma, lo que queda es $\gamma$ veces el retorno del paso siguiente:

$$
G_t = R_{t+1} + \gamma\, G_{t+1}
$$

El retorno de hoy es la recompensa de hoy más el retorno de mañana, descontado. Esta igualdad, tan simple, es la semilla de la ecuación de Bellman.

> **Laboratorio interactivo: Mueve γ y mira cómo cambia el retorno de cada camino**
>
> Mueve γ de 0 a 1 y mira la tabla: el retorno descontado del atajo, del rodeo y del camino a la trampa. Las barras muestran cuánto pesa cada paso. Después activa el piso resbaloso: la tabla agrega el valor esperado de cada camino cuando el robot puede patinar, y cuántas veces llega. Prueba también una recompensa por paso más cara.
>
> Se usa en la página: https://aaramirez.github.io/aprendizaje-por-refuerzo/02-procesos-de-decision-de-markov.html#02-lab-2

Con el piso resbaloso pasa algo que el retorno de un solo viaje no muestra: el atajo llega al muelle solo el 66 % de las veces, porque pasa junto al foso y la rampa; el rodeo llega el 98,5 %. El valor esperado del atajo baja a 0,30 y el del rodeo queda en 1,75: con azar, el camino largo vale más. Ese «valor esperado de seguir un plan desde una casilla» es exactamente lo que el capítulo 3 llama función de valor.

## Episodios que terminan y tareas que siguen

Algunos problemas se dividen naturalmente en partidas: un viaje del robot, una mano de cartas, un nivel de un juego. Son **tareas episódicas** (*episodic tasks*), y cada partida termina en un **estado terminal** (*terminal state*): el muelle, el foso o la rampa. Desde un estado terminal ya no hay nada más que ganar, así que su retorno es cero, y el siguiente episodio empieza de nuevo desde la base.

Otros problemas no terminan nunca: un controlador que regula el aire acondicionado de un edificio, un sistema que decide precios todos los días. Son **tareas continuas** (*continuing tasks*). Ahí el descuento no es opcional: sin él, una recompensa de +1 por paso sumaría infinito y no habría forma de comparar políticas. (Hay otra manera, maximizar la recompensa promedio por paso, que este curso no usa.)

Hay un tercer caso que confunde a mucha gente. En la práctica se pone un tope a los episodios: en la maqueta, 100 pasos. Si el robot llega al paso 100 dando vueltas, el episodio se corta, pero no porque haya llegado a un estado terminal. Gymnasium distingue los dos finales desde 2022: `terminated` (terminado) significa que se llegó a un estado terminal, y `truncated` (truncado) que se cortó por un límite externo, como el tiempo. La diferencia importa para aprender: el valor de un estado truncado no es cero, porque si el reloj no se hubiera detenido, el robot habría seguido acumulando recompensas.

*Diagrama: **Tres formas de terminar.** Arriba, un episodio que llega a un estado terminal (el muelle o una trampa): Gymnasium devuelve `terminated = True` y desde ahí no hay más retorno. En el medio, un episodio que se corta en el paso 100 (las dos barras ámbar): `truncated = True`, pero el último estado no es terminal y su valor no es cero. Abajo, una tarea que sigue para siempre, como controlar el aire de un edificio, que necesita γ menor que 1 para que el retorno sea un número finito.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-por-refuerzo/02-procesos-de-decision-de-markov.html#02-diagrama-4))

## La cuadrícula del robot: el MDP que recorre el curso

Con las cinco piezas, la maqueta queda escrita por completo. Este es el MDP de referencia del curso: los capítulos siguientes lo resuelven de varias maneras y todas sus cifras salen de estas reglas.

| Pieza | En la maqueta del almacén |
|---|---|
| Estados $\mathcal{S}$ | 22 casillas libres, más el muelle F1 y las trampas D3 y F2. Cada casilla tiene un número $s = \text{fila} \times 6 + \text{columna}$, contando desde 0: A1 = 0, F1 = 5, C5 = 26 |
| Acciones $\mathcal{A}$ | 0 arriba, 1 derecha, 2 abajo, 3 izquierda, en todas las casillas |
| Transiciones $p(s' \mid s, a)$ | 0,8 adonde quiere, 0,1 a cada costado; contra una estantería o el borde, se queda |
| Recompensas | −0,1 por paso; +10 al llegar a F1 y −10 al caer en D3 o F2, que terminan el episodio |
| Descuento $\gamma$ | 0,9, con un tope de 100 pasos por episodio |

*Diagrama: **La cuadrícula como MDP.** Arriba, las cinco piezas con sus valores en la maqueta: estados, acciones, transiciones, recompensas y descuento. Abajo, cómo se ve una fila del modelo en código, con el mismo formato que FrozenLake: desde C5 (el estado 26) con la acción «arriba», el robot llega a C4 (20) con probabilidad 0,8, choca con la estantería D5 y se queda en C5 con 0,1, o patina a B5 (25) con 0,1. Los tres caminos pagan −0,1.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-por-refuerzo/02-procesos-de-decision-de-markov.html#02-diagrama-5))

Antes de enseñarle nada al robot, Noemí midió el punto de partida: un robot que elige cada movimiento al azar. En 10.000 episodios simulados, llega al muelle solo el 5,8 % de las veces, cae en una trampa el 84,8 % y el 9,4 % restante sigue dando vueltas cuando se cumplen los 100 pasos. El retorno descontado medio es −2,73. Cualquier política que se aprenda en el curso se compara con esa línea de base.

### Práctica (en la terminal): La maqueta del almacén en Python

Vas a guardar la maqueta como un entorno con la misma interfaz de Gymnasium, `almacen.py`, que usan las prácticas de los capítulos siguientes, y a medir la línea de base: 10.000 paseos al azar. Entra a `refuerzo` y activa el entorno.

1. Guarda este programa como `almacen.py` (es un módulo: no se corre solo, lo usan los demás):

```
"""La cuadrícula del almacén: el MDP de referencia del curso «Aprendizaje por refuerzo».

Un robot de reparto en una maqueta de 6 x 5 casillas. Se usa como un entorno de Gymnasium:
    from almacen import Almacen
    env = Almacen()                  # resbalar=0.2, paso=-0.1, premio=10, trampa=-10, gamma=0.9
    s, info = env.reset(seed=42)
    s, r, terminado, truncado, info = env.step(0)
y, como FrozenLake, expone el modelo completo en env.P[s][a] = [(prob, s2, r, terminado), ...].

Mapa (fila 1 arriba, columnas A-F): S inicio, P premio, T trampa, # estantería, . piso.
Acciones: 0 arriba, 1 derecha, 2 abajo, 3 izquierda. Estado: s = fila * 6 + columna (desde 0).
Con probabilidad 1 - resbalar va adonde quiere; con resbalar/2 patina a cada costado (nunca hacia atrás).
Contra una pared o el borde, se queda donde está (y paga el paso).
"""
import numpy as np

MAPA = [".....P",
        ".###.T",
        "...T..",
        ".#....",
        "..S#.."]
ACCIONES = ["arriba", "derecha", "abajo", "izquierda"]
FLECHAS = "^>v<"   # en ASCII: la consola de Windows no siempre muestra flechas
DF = [-1, 0, 1, 0]
DC = [0, 1, 0, -1]

class Almacen:
    def __init__(self, mapa=MAPA, resbalar=0.2, paso=-0.1, premio=10.0, trampa=-10.0, gamma=0.9, max_pasos=100):
        self.mapa = [list(f) for f in mapa]
        self.filas, self.cols = len(mapa), len(mapa[0])
        self.nS, self.nA = self.filas * self.cols, 4
        self.gamma, self.max_pasos = gamma, max_pasos
        self.resbalar, self.paso, self.premio, self.trampa = resbalar, paso, premio, trampa
        self.inicio = next(f * self.cols + c for f in range(self.filas) for c in range(self.cols) if mapa[f][c] == "S")
        self.P = self._modelo()
        self.rng = np.random.default_rng()
        self.s, self.t = self.inicio, 0

    def tipo(self, s):
        return self.mapa[s // self.cols][s % self.cols]

    def nombre(self, s):
        return "ABCDEFGHIJKL"[s % self.cols] + str(s // self.cols + 1)

    def libres(self):
        return [s for s in range(self.nS) if self.tipo(s) not in "#PT"]

    def _mover(self, s, d):
        f, c = s // self.cols + DF[d], s % self.cols + DC[d]
        if not (0 <= f < self.filas and 0 <= c < self.cols) or self.mapa[f][c] == "#":
            return s
        return f * self.cols + c

    def _modelo(self):
        P = {}
        for s in range(self.nS):
            P[s] = {}
            for a in range(4):
                if self.tipo(s) in "#PT":
                    P[s][a] = [(1.0, s, 0.0, True)]
                    continue
                q, salida = self.resbalar, {}
                for d, p in [(a, 1 - q), ((a + 1) % 4, q / 2), ((a + 3) % 4, q / 2)]:
                    if p <= 0:
                        continue
                    s2 = self._mover(s, d)
                    t = self.tipo(s2)
                    r = self.premio if t == "P" else self.trampa if t == "T" else self.paso
                    clave = (s2, r, t in "PT")
                    salida[clave] = salida.get(clave, 0.0) + p
                P[s][a] = [(p, s2, r, fin) for (s2, r, fin), p in salida.items()]
        return P

    def reset(self, seed=None):
        if seed is not None:
            self.rng = np.random.default_rng(seed)
        self.s, self.t = self.inicio, 0
        return self.s, {}

    def step(self, a):
        opciones = self.P[self.s][a]
        k = self.rng.choice(len(opciones), p=[o[0] for o in opciones])
        _, s2, r, fin = opciones[k]
        self.s, self.t = s2, self.t + 1
        return s2, r, fin, (not fin and self.t >= self.max_pasos), {}

    def dibujar(self, V=None, pi=None):
        """Imprime la cuadrícula con los valores V o las flechas de una política determinista pi[s]."""
        for f in range(self.filas):
            celdas = []
            for c in range(self.cols):
                s, t = f * self.cols + c, self.mapa[f][c]
                if t in "#PT":
                    celdas.append({"#": "  ###", "P": "PREMI", "T": "TRAMP"}[t])
                elif V is not None:
                    celdas.append(f"{V[s]:5.2f}")
                elif pi is not None:
                    celdas.append(f"  {FLECHAS[pi[s]]}  ")
                else:
                    celdas.append("  S  " if t == "S" else "  .  ")
            print(f"{f + 1}  " + " ".join(celdas))
        print("     " + "     ".join("ABCDEF"[:self.cols]))
```

2. Guarda este otro como `paseo.py`:

```
"""Paseos al azar por la cuadrícula del almacén: cómo terminan y cuánto vale el retorno.

Usa almacen.py (debe estar en la misma carpeta). Uso: python paseo.py
"""
import numpy as np
from almacen import Almacen

env = Almacen()                                # resbalar 0,2 · paso -0,1 · premio 10 · trampa -10
print("La maqueta:")
env.dibujar()
print("Desde C5 hacia arriba:", [(round(p, 2), env.nombre(s2), r, fin) for p, s2, r, fin in env.P[env.inicio][0]])

rng = np.random.default_rng(42)
env.reset(seed=42)
finales = {"premio": 0, "trampa": 0, "tope": 0}
G_total, Gd_total, pasos_total = 0.0, 0.0, 0
for ep in range(10_000):
    s, _ = env.reset()
    G, Gd, descuento = 0.0, 0.0, 1.0
    while True:
        s, r, terminado, truncado, _ = env.step(int(rng.integers(4)))   # una acción al azar
        G += r                          # retorno sin descontar
        Gd += descuento * r             # retorno descontado: r1 + g*r2 + g^2*r3 + ...
        descuento *= env.gamma
        pasos_total += 1
        if terminado:
            finales["premio" if r > 0 else "trampa"] += 1
            break
        if truncado:
            finales["tope"] += 1
            break
    G_total += G
    Gd_total += Gd

print("\n10.000 episodios al azar:", finales)
print(f"Pasos por episodio: {pasos_total / 10_000:.1f}")
print(f"Retorno medio sin descontar: {G_total / 10_000:.2f}")
print(f"Retorno medio descontado (gamma = {env.gamma}): {Gd_total / 10_000:.2f}")
```

3. Corre `paseo.py`:

```
# Windows
python paseo.py

# macOS y Linux
python3 paseo.py
```

**Qué observar:** primero aparece la maqueta y la fila del modelo de la figura 5: desde C5 hacia arriba, 0,8 a C4, 0,1 se queda en C5 (choca con la estantería D5) y 0,1 a B5. Después, la línea de base: unos 566 episodios de 10.000 llegan al premio (5,7 %), unos 8.567 caen en una trampa y unos 867 se cortan en el paso 100, con unos 37 pasos por episodio. El retorno sin descontar es muy negativo (−11,6) y el descontado, −2,72: con γ = 0,9 las trampas lejanas pesan menos. Las cifras se parecen a las del texto, pero no son idénticas, porque numpy usa otro generador de azar que los laboratorios. Guarda `almacen.py`: lo vas a importar en los capítulos 3 a 7.

## Diseñar la recompensa: lo que pides es lo que obtienes

De las cinco piezas, la recompensa es la única que se elige libremente, y es la más peligrosa. El agente va a optimizar exactamente lo que se le pague, sin sentido común. Si la recompensa no dice lo que realmente se quiere, el agente encuentra la diferencia.

> **Imagínalo así.** Es como pagarle a un programador por línea de código escrita: obtendrás mucho código, no necesariamente buen software. O pagarle a un vendedor solo por ventas cerradas: venderá aunque el cliente devuelva el producto al mes. Las personas tienen sentido común y vergüenza; un agente de refuerzo, no.

Teodoro quería un robot rápido, así que propuso cobrar −1 por paso en lugar de −0,1. Noemí probó las dos versiones con un planificador que calcula la mejor política para cada recompensa (el capítulo 4 explica cómo funciona). Estos son los resultados, con el piso resbaloso:

| Recompensa | Qué hace la mejor política | Llega al muelle |
|---|---|---|
| Referencia: −0,1 por paso | toma el rodeo de 11 pasos | 98,5 % |
| Prisa: −1 por paso | toma el atajo de 7 pasos, junto al foso | 74,1 % |
| Pasos gratis: 0 por paso | toma el rodeo | 98,5 % |
| Premio por moverse: +1 por paso | no termina nunca: empuja una estantería para siempre | solo por accidente, al patinar |
| Sin costo y sin descuento (γ = 1) | le da lo mismo cuándo llegar: tampoco termina | solo por accidente, al patinar |

Con prisa, el robot acepta el riesgo: uno de cada cuatro viajes termina en una trampa. Pagar +1 por paso parecía una forma de animarlo a moverse, pero el robot aprende que terminar el episodio es dejar de cobrar, y se queda empujando una estantería, cobrando sin llegar nunca (solo llega si patina por accidente). Y sin costo ni descuento no hay ninguna urgencia: llegar hoy o dentro de mil pasos vale lo mismo.

La lección general es que la recompensa debe decir **qué** se quiere, no **cómo** lograrlo. Pagar por submetas que parecen útiles (por ejemplo, por acercarse al muelle) puede crear atajos imprevistos; el capítulo 12 trata cómo moldear la recompensa sin cambiar el objetivo y cómo los agentes encuentran trampas en recompensas mal diseñadas.

> **Laboratorio interactivo: Diseña la recompensa y mira qué política obtienes**
>
> Elige una recompensa de ejemplo o mueve los controles. El mapa muestra el valor de cada casilla y la mejor política para esa recompensa (calculada al instante; el capítulo 4 explica cómo); la línea ámbar es el camino más probable desde la base. Busca la recompensa por paso a partir de la cual el robot deja el rodeo y toma el atajo, y la que lo hace tirarse a la trampa.
>
> Se usa en la página: https://aaramirez.github.io/aprendizaje-por-refuerzo/02-procesos-de-decision-de-markov.html#02-lab-3

> **Un caso real.** En 2013, el investigador Tom Murphy VII presentó un programa que aprendía a jugar videojuegos clásicos de la consola NES con un objetivo simple: hacer que subieran los números de la memoria del juego que suelen indicar progreso, como el puntaje. En algunos juegos funcionó sorprendentemente bien. En Tetris, cuando las piezas se acumulaban y la derrota era inevitable, el programa descubrió una salida: pausar el juego para siempre. Mientras el juego está en pausa no se pierde, así que, con esa recompensa, pausar era la mejor jugada posible. Es el mismo error que pagarle al robot por moverse: la recompensa premiaba no perder, no ganar.

> **En la práctica.** **La reunión de la recompensa.** Noemí le mostró a Teodoro el laboratorio con su propuesta de −1 por paso. Teodoro vio el número que le importa: uno de cada cuatro viajes termina con el robot dañado. Yolanda agregó lo que cuesta eso en el piso real: un robot caído por la rampa son horas de reparación y un muelle detenido. Decidieron quedarse con −0,1 por paso: el robot tarda unos 14 pasos en promedio en lugar de 9, pero llega el 98,5 % de las veces. Teodoro pidió otra cosa: «quiero ver, casilla por casilla, qué tan buena es cada posición para el robot». Ese mapa es la función de valor, el tema del capítulo 3.

## La idea clave

Todo problema de refuerzo se describe con cinco piezas: los **estados** (la situación, que debe resumir todo lo que importa del pasado), las **acciones**, las **transiciones** (con qué probabilidad cada acción lleva a cada estado), las **recompensas** y el **descuento** γ, que dice cuánto vale el futuro. El agente no maximiza la recompensa inmediata, sino el **retorno**: la suma descontada de todas las recompensas que vienen, que cumple $G_t = R_{t+1} + \gamma G_{t+1}$. Con azar en las transiciones, el agente necesita una regla para cada estado y no un plan fijo. Y la recompensa, la única pieza que se elige libremente, define lo que el agente aprende: obtiene lo que se le pide, no lo que se quería pedir.

## Pruébate

### Pruébate

- **¿Por qué una foto de CartPole no es un estado de Markov y cómo se arregla?**
  Respuesta: Porque la misma foto puede venir de un péndulo que se cae o de uno que se levanta: falta la velocidad. Agregando la velocidad del carro y la velocidad angular del péndulo, el estado resume todo lo que importa.
- **El robot está en E3 y elige «arriba». ¿Qué puede pasar y con qué probabilidad?**
  Respuesta: Con 0,8 llega a E2 (−0,1), con 0,1 patina a F3 (−0,1) y con 0,1 patina al foso D3 (−10, fin del episodio).
- **Calcula el retorno sin descuento y con γ = 0,5 de un camino que paga −0,1, −0,1 y +10.**
  Respuesta: Sin descuento: −0,1 − 0,1 + 10 = 9,8. Con γ = 0,5: −0,1 + 0,5·(−0,1) + 0,25·10 = −0,1 − 0,05 + 2,5 = 2,35.
- **¿Qué diferencia hay entre `terminated` y `truncated` en Gymnasium, y por qué importa?**
  Respuesta: `terminated` indica que se llegó a un estado terminal, cuyo valor es cero; `truncated`, que el episodio se cortó por un límite externo, como un tope de pasos. Un estado truncado no es terminal: si el agente hubiera seguido, habría acumulado más recompensas, así que su valor no es cero.
- **¿Por qué pagar +1 por cada paso hace que el robot nunca llegue al muelle?**
  Respuesta: Porque terminar el episodio significa dejar de cobrar: con γ = 0,9, moverse para siempre vale 10, lo mismo que el premio, y el robot no gana nada por llegar. Aprende a moverse sin terminar.
- **¿Qué hace un agente con γ = 0?**
  Respuesta: Solo le importa la recompensa del próximo paso: es completamente miope. En la maqueta evita las acciones que pueden hacerlo caer en una trampa en ese mismo paso y entra al muelle si lo tiene al lado, pero lejos del premio no tiene ningún motivo para acercarse.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué estudió Andréi Márkov en 1913 con las letras del poema «Eugenio Oneguin» y por qué fue el origen de las cadenas que llevan su nombre?
   Pista: busca «Markov Eugene Onegin 1913 vowels consonants».
2. ¿Qué es el «estado de creencia» de un POMDP y por qué convierte un problema parcialmente observable en uno de Markov?
   Pista: busca «belief state POMDP».
3. ¿Cómo funciona el criterio de recompensa promedio para tareas continuas y en qué se diferencia del retorno descontado?
   Pista: busca «average reward reinforcement learning differential value».
4. ¿Qué tienen de particular los entornos Taxi y Blackjack de Gymnasium frente a FrozenLake?
   Pista: mira la sección «Toy Text» de la documentación de Gymnasium.
5. ¿Qué relación hay entre el factor de descuento γ y una tasa de interés en finanzas?
   Pista: busca «factor de descuento valor presente tasa de interés».

## Para saber más

### Para saber más

- [Reinforcement Learning: An Introduction](http://incompleteideas.net/book/the-book-2nd.html) · Sutton y Barto, capítulo 3: los MDP finitos, en inglés
- [FrozenLake](https://gymnasium.farama.org/environments/toy_text/frozen_lake/) · la documentación del entorno, con sus parámetros is_slippery, success_rate y reward_schedule, en inglés
- [Terminated y truncated en Gymnasium](https://farama.org/Gymnasium-Terminated-Truncated-Step-API) · por qué se separaron los dos finales de un episodio, en inglés
- [Specification gaming](https://deepmind.google/discover/blog/specification-gaming-the-flip-side-of-ai-ingenuity/) · DeepMind sobre agentes que cumplen la letra de la recompensa y no su intención, en inglés
