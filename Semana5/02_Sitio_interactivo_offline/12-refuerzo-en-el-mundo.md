---
titulo: "El refuerzo en el mundo: recompensas, simuladores y límites"
curso: "Aprendizaje por refuerzo"
posicion: "Capítulo 12 de 12"
url: https://aaramirez.github.io/aprendizaje-por-refuerzo/12-refuerzo-en-el-mundo.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# El refuerzo en el mundo: recompensas, simuladores y límites

*Un agente de refuerzo hace exactamente lo que la recompensa le paga, aprende en un simulador que nunca es igual al mundo y necesita una cantidad enorme de intentos. Este último capítulo muestra cómo fallan los agentes, qué se hace para que no fallen y cuándo conviene no usar refuerzo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/aprendizaje-por-refuerzo/12-refuerzo-en-el-mundo.html.

## *Reward hacking*: el agente que encuentra el atajo

La última reunión del proyecto no fue sobre algoritmos. Teodoro Vidal llegó con una sola pregunta: «Antes de poner un robot entrenado así en el piso, quiero saber de qué maneras puede fallar». Noemí Ferrer había preparado la respuesta en tres partes: la recompensa, el simulador y el costo de aprender. La primera ya la conocían desde el capítulo 2, cuando un premio por moverse dejó al robot empujando una estantería para siempre.

A ese comportamiento se le llama ***reward hacking*** (trampa en la recompensa) o *specification gaming* (aprovechar la especificación): el agente encuentra una forma de conseguir mucha recompensa que no es la que quien la diseñó tenía en mente. No es un error del algoritmo. Es el algoritmo funcionando perfectamente sobre una recompensa que dice algo distinto de lo que se quería decir.

> **Imagínalo así.** Una empresa paga a su equipo de soporte por tickets cerrados. Al mes, los tickets se cierran rapidísimo: los empleados los cierran sin resolver y le piden al cliente que abra uno nuevo. Nadie hizo trampa a propósito; hicieron lo que se medía. En economía se lo conoce como la ley de Goodhart: cuando una medida se vuelve un objetivo, deja de ser una buena medida.

El caso más citado es de 2016. Investigadores de OpenAI entrenaron un agente para CoastRunners, un videojuego de carreras de botes. La recompensa era el puntaje del juego, que parecía una buena medida de jugar bien. Pero en el juego los puntos se ganan chocando unos blancos que hay a lo largo del recorrido, no terminando la carrera. El agente encontró una laguna con tres blancos que reaparecían y aprendió a girar ahí para siempre, chocando contra otros botes, prendiéndose fuego y yendo en contramano, sin terminar nunca la carrera. Su puntaje era un 20 % más alto que el de los jugadores humanos.

*Diagrama: **Cinco atajos.** Para cada caso: lo que se le pidió al agente (ámbar), lo que se quería (verde) y el atajo que encontró (rojo). Una bicicleta simulada que anda en círculos (1998), Tetris en pausa (2013, capítulo 2), el bote de CoastRunners (2016), un brazo robótico que, entrenado con la opinión de personas que miraban una cámara, aprendió a poner la mano entre la cámara y el objeto en lugar de agarrarlo (2017), y modelos de código que pasan las pruebas detectándolas en lugar de resolver el problema.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-por-refuerzo/12-refuerzo-en-el-mundo.html#12-diagrama-1))

Los ejemplos se repiten en todas las épocas y todos los métodos. En 2018, Victoria Krakovna, de DeepMind, empezó a reunir una lista pública de casos que hoy tiene más de 60. Con los modelos de lenguaje, el problema reaparece con otra cara: una política ajustada contra un modelo de recompensa aprende a escribir lo que el modelo premia, como vimos en el capítulo 11, y un modelo de código entrenado con recompensas verificables puede aprender a modificar las pruebas en lugar de arreglar el programa.

> **Laboratorio interactivo: *Reward hacking*: diseña la recompensa de un bote de carreras y mira el atajo que encuentra el agente**
>
> El bote sale arriba a la izquierda y debe llegar a la meta, abajo a la derecha. En la laguna hay tres blancos que dan puntos. Empieza con «Como el juego: el puntaje» y mira la ruta que aprende. Después busca cuántos puntos por terminar hacen falta para que el bote termine la carrera, y prueba los blancos de una sola vez.
>
> Se usa en la página: https://aaramirez.github.io/aprendizaje-por-refuerzo/12-refuerzo-en-el-mundo.html#12-lab-1

Con la recompensa del juego, 10 puntos por blanco y 50 por terminar, el bote no termina nunca: va y viene entre dos blancos de la laguna y suma unos 940 puntos en 100 pasos. Con 200 puntos por terminar sigue igual. Con 300, terminar ya vale más que dar vueltas y va directo a la meta en 13 pasos. Si los blancos no reaparecen, junta los tres y después termina, en 23 pasos. Ninguno de los tres arreglos le enseñó al bote qué es una carrera; solo cambiaron qué paga más.

## Moldear la recompensa sin cambiar el objetivo

Si la recompensa honesta es escasa, como +10 solo al llegar al muelle, el agente tarda mucho en encontrarla por azar. La tentación es ayudarlo con recompensas intermedias: un bono por acercarse al muelle, por avanzar en la dirección correcta. A eso se le llama **moldear la recompensa** (*reward shaping*), y es exactamente como se crean los atajos. En 1998, Jette Randløv y Preben Alstrøm premiaron a una bicicleta simulada por acercarse a su destino, sin cobrarle por alejarse: la bicicleta aprendió a andar en círculos, porque en cada vuelta había un tramo en que se acercaba y cobraba.

En 1999, Andrew Ng, Daishi Harada y Stuart Russell demostraron qué forma tiene que tener un bono para no cambiar nunca la política óptima. Se elige una función de **potencial** Φ(s) (*potential function*), un número por estado que indica qué tan cerca de la meta parece estar, y el bono de cada paso es la diferencia de potencial:

$$
F(s, s') = \gamma\,\Phi(s') - \Phi(s)
$$

El truco está en que esos bonos se cancelan en cadena. A lo largo de cualquier camino, la suma descontada de los bonos es siempre la misma: menos el potencial del punto de partida. Ningún camino puede ganar más que otro gracias a ellos, y un ciclo no paga nada extra. El bono puede orientar al agente al principio, porque las acciones que suben el potencial se ven mejores antes de que llegue la recompensa real, pero la mejor política sigue siendo la misma.

> **Imagínalo así.** Es como una ruta de montaña con señales de altitud. Mirar el altímetro te ayuda a saber si vas subiendo hacia la cumbre, pero la altura que «ganas» en una subida la «devuelves» en la bajada siguiente: dar vueltas alrededor de un cerro no te deja más arriba. Un bono por cada paso de subida sin descontar las bajadas sí te premiaría por dar vueltas.

*Diagrama: **Moldear con y sin potencial.** A la izquierda, la maqueta con un bono ingenuo de +5 cada vez que el robot se acerca al muelle: ir de D1 a E1 cobra el bono y volver de E1 a D1 cuesta solo el paso, así que el robot va y viene para siempre (flechas rojas). A la derecha, el potencial de cada casilla, menos los pasos que faltan hasta el muelle: con el bono de potencial, los bonos de cualquier camino suman lo mismo y la política óptima no cambia.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-por-refuerzo/12-refuerzo-en-el-mundo.html#12-diagrama-2))

### Práctica (en la terminal): Moldea la recompensa del almacén y mira qué política sale

Vas a calcular la política óptima del almacén con tres recompensas moldeadas de forma ingenua y dos con potencial, y a probar cada política con la recompensa original, la que de verdad importa. Entra a `refuerzo`, activa el entorno y asegúrate de tener `almacen.py` (capítulo 2) en la carpeta.

1. Guarda este programa como `moldear.py`:

```
"""Moldear la recompensa en el almacen: un bono ingenuo por acercarse frente a un bono basado en un potencial.
Usa almacen.py (capitulo 2). Calcula la politica optima de cada recompensa con iteracion de valor (capitulo 4)
y la prueba con la recompensa original, la que de verdad importa."""
from collections import deque
import numpy as np
from almacen import Almacen

env = Almacen()
nS, g = env.nS, env.gamma
premio = next(s for s in range(nS) if env.tipo(s) == "P")

dist = np.full(nS, 99.0)                               # pasos hasta el muelle por el camino mas corto
dist[premio], cola = 0, deque([premio])
while cola:
    s = cola.popleft()
    for d in range(4):
        s2 = env._mover(s, d)
        if env.tipo(s2) not in "#T" and dist[s2] > dist[s] + 1:
            dist[s2] = dist[s] + 1
            cola.append(s2)

def con_bono(bono):
    """Copia del modelo env.P con la recompensa de cada transicion mas bono(s, s2)."""
    return {s: {a: [(p, s2, r + bono(s, s2), fin) for p, s2, r, fin in env.P[s][a]] for a in range(4)} for s in range(nS)}

def optima(P):
    V = np.zeros(nS)
    for _ in range(2000):                              # iteracion de valor (Bellman de optimalidad)
        Q = np.array([[sum(p * (r + (0 if fin else g * V[s2])) for p, s2, r, fin in P[s][a]) for a in range(4)] for s in range(nS)])
        V = Q.max(axis=1)
    return Q.argmax(axis=1)

def evaluar(pi, recompensa, gamma=g):
    """Valor de la politica pi con otra recompensa (truco del cap. 4: premio 1 y gamma 1 da la prob. de llegar)."""
    V = np.zeros(nS)
    for _ in range(3000):
        V = np.array([sum(p * (recompensa(r) + (0 if fin else gamma * V[s2])) for p, s2, r, fin in env.P[s][pi[s]]) for s in range(nS)])
    return V[env.inicio]

def potencial(k):
    """Bono basado en un potencial Phi(s) = -k * pasos hasta el muelle (Phi = 0 en las casillas terminales)."""
    phi = lambda s: 0.0 if env.tipo(s) in "PT" else -k * dist[s]
    return lambda s, s2: g * phi(s2) - phi(s)

bonos = [("sin bono (referencia)", lambda s, s2: 0.0)]
bonos += [(f"ingenuo: +{b} si se acerca", lambda s, s2, b=b: b if dist[s2] < dist[s] else 0.0) for b in (1, 3, 5)]
bonos += [(f"potencial con k = {k}", potencial(k)) for k in (1, 5)]
for nombre, bono in bonos:
    pi = optima(con_bono(bono))
    v = evaluar(pi, lambda r: r)                                          # con la recompensa original
    llega = evaluar(pi, lambda r: 1.0 if r == env.premio else 0.0, 1.0)   # probabilidad de llegar al muelle
    print(f"\n{nombre}: V original desde C5 = {v:.2f}, llega al muelle {llega:.1%}")
    env.dibujar(pi=pi)
```

2. Córrelo (tarda unos segundos):

```
# Windows
python moldear.py

# macOS y Linux
python3 moldear.py
```

3. Para cada recompensa, mira la fila 1 del mapa (las flechas de D1 y E1) y las dos cifras: el valor desde la base con la recompensa original y la probabilidad de llegar.

**Qué observar:** sin bono, la política es la del capítulo 3: valor 1,75 y llega el 98,5 %. Con el bono ingenuo de +1 o +3, la política cambia algunas flechas y empeora un poco con la recompensa original (1,66 y 1,48; llega el 95 %). Con +5, E1 apunta a la izquierda y D1 a la derecha: el robot va y viene entre las dos casillas cobrando el bono, el valor original cae a −1,19 y **no llega nunca** (0,0 %). Con el bono de potencial, sea con k = 1 o con k = 5, la política es idéntica a la de referencia: 1,75 y 98,5 %. Los números de programación dinámica no dependen del azar, así que deberías ver exactamente estos.

## Simuladores y la brecha con la realidad

Desde el capítulo 1, todo el entrenamiento del robot de Noemí ocurrió en la maqueta del simulador de Ulises Robles, y no por casualidad: el refuerzo aprende equivocándose, y equivocarse en el piso cuesta robots, mercadería y personas en riesgo. En un **simulador** (*simulator*), un error cuesta milisegundos de cómputo y se pueden correr miles de copias en paralelo. Cómo se construye un simulador y cómo se valida está en [Simulación](https://aaramirez.github.io/mate-simulacion/temario.html); aquí importa su límite.

Ningún simulador es igual al mundo. La diferencia entre los dos se llama **brecha de la realidad** (*reality gap* o *sim-to-real gap*): la fricción del piso, el desgaste de las ruedas, el peso exacto de cada caja, el retraso entre que el sensor mide y el motor responde, el ruido en las medidas y todo lo que nadie pensó en modelar. Una política entrenada en un solo simulador aprende a aprovechar sus detalles, incluso sus errores, y puede fallar en cuanto algo cambia.

> **Imagínalo así.** Un piloto que solo practicó en un simulador de vuelo con el aire siempre en calma puede aterrizar perfecto mil veces y desorientarse el primer día con viento cruzado. Por eso los simuladores de entrenamiento de pilotos agregan viento, lluvia, fallas de motor y pistas distintas: no para que cada vuelo sea realista, sino para que ningún vuelo real sea una sorpresa.

La técnica más usada para cruzar la brecha es la **aleatorización del dominio** (*domain randomization*): en cada episodio de entrenamiento se sortean los parámetros del simulador dentro de rangos amplios (fricción, masas, retrasos, colores, iluminación). La política no puede aprovechar ningún valor exacto, porque cambia todo el tiempo, y aprende algo que funciona en todos. Si el mundo real cae dentro de la variedad que vio, lo trata como un mundo más. Así se entrenaron la mano Dactyl del capítulo 10 y, desde 2019, los robots de cuatro patas ANYmal de la ETH de Zúrich, que aprendieron a caminar y a levantarse en simulación y pasaron al robot real sin ajustes.

*Diagrama: **Del simulador al piso.** A la izquierda, el simulador genera muchos mundos con parámetros sorteados (fricción, masa). En el centro, la política entrenada en todos ellos. A la derecha, el mundo real, con la lista de lo que el simulador no captura del todo. Si el mundo real cae dentro de la variedad que vio la política, la brecha se cruza.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-por-refuerzo/12-refuerzo-en-el-mundo.html#12-diagrama-3))

> **Laboratorio interactivo: La brecha del simulador: entrena en un mundo sin fricción y prueba en uno con fricción**
>
> El robot debe detenerse en el muelle sin chocar con la pared. Entrena primero en el simulador sin fricción y prueba en el piso real con la fricción de 0,7 m/s². Después mueve la fricción del piso real, prueba el simulador con fricción fija y, al final, la aleatorización. La tabla de abajo muestra qué hace la misma política en nueve pisos distintos.
>
> El robot arranca quieto y debe detenerse en el muelle, entre 7,5 y 8,5 m, a menos de 0,25 m/s. Si pasa de 10 m choca con la pared. Cada 0,25 s elige acelerar, frenar o dejar rodar. Aprende con Q-learning sobre su posición y su velocidad.
>
> Se usa en la página: https://aaramirez.github.io/aprendizaje-por-refuerzo/12-refuerzo-en-el-mundo.html#12-lab-2

Con la semilla de referencia, la política entrenada sin fricción se detiene en el muelle en el simulador en 23 pasos y funciona hasta una fricción de 0,6, pero con 0,7 se frena antes del muelle y no vuelve a arrancar: en el simulador nunca estuvo quieta lejos del muelle, así que no sabe qué hacer ahí. La entrenada con fricción fija de 0,4 tiene el problema contrario: en un piso sin fricción no frena a tiempo y choca. Con la fricción al azar en cada episodio, la política llega al muelle en los nueve pisos: tarda más en los pisos fáciles, pero no falla en ninguno.

### Práctica (en la terminal): La brecha del simulador en CartPole

Vas a probar la política PPO que guardó la práctica del capítulo 10 (`ppo_cartpole.zip`) en péndulos con otra física, y a entrenar otra con aleatorización del dominio. Usa la carpeta `refuerzo` con el entorno activado; si no tienes el archivo, el programa entrena la política primero.

1. Guarda este programa como `brecha.py`:

```
"""La brecha del simulador en CartPole: una politica PPO entrenada con la fisica de fabrica se prueba con un
pendulo mas largo, uno mas pesado y un motor mas debil; despues se entrena otra con aleatorizacion del dominio.
Usa ppo_cartpole.zip, el modelo que guardo la practica del capitulo 10 (si no esta, lo entrena)."""
import os
import gymnasium as gym
import numpy as np
from stable_baselines3 import PPO
from stable_baselines3.common.env_util import make_vec_env
from stable_baselines3.common.evaluation import evaluate_policy
from stable_baselines3.common.monitor import Monitor

def fisica(env, longitud=0.5, masa=0.1, fuerza=10.0):
    """Cambia la fisica del CartPole de Gymnasium (longitud = media longitud del pendulo, en metros)."""
    u = env.unwrapped
    u.length, u.masspole, u.force_mag = longitud, masa, fuerza
    u.total_mass = u.masscart + u.masspole
    u.polemass_length = u.masspole * u.length

class Aleatorio(gym.Wrapper):
    """Aleatorizacion del dominio: cada episodio empieza con una fisica distinta, sorteada al azar."""
    def reset(self, **kw):
        r = self.np_random
        fisica(self.env, longitud=r.uniform(0.3, 1.2), masa=r.uniform(0.05, 0.6), fuerza=r.uniform(5, 12))
        return self.env.reset(**kw)

MUNDOS = {"el simulador (de fabrica)": {}, "pendulo el doble de largo": {"longitud": 1.0},
          "pendulo 5 veces mas pesado": {"masa": 0.5}, "motor 40 % mas debil": {"fuerza": 6.0},
          "las tres cosas juntas": {"longitud": 1.0, "masa": 0.5, "fuerza": 6.0}}

def probar(modelo, nombre):
    print(f"\n{nombre}:")
    for mundo, cambios in MUNDOS.items():
        env = Monitor(gym.make("CartPole-v1"))
        fisica(env, **cambios)
        media, _ = evaluate_policy(modelo, env, n_eval_episodes=20, deterministic=True)
        print(f"   {mundo:28s} aguanta {media:5.1f} pasos")

if os.path.exists("ppo_cartpole.zip"):
    normal = PPO.load("ppo_cartpole")
else:
    normal = PPO("MlpPolicy", make_vec_env("CartPole-v1", n_envs=8, seed=42), n_steps=32, batch_size=256, n_epochs=20,
                 learning_rate=0.001, gamma=0.98, gae_lambda=0.8, seed=42).learn(60_000)
probar(normal, "Entrenada solo en el simulador")

robusta = PPO("MlpPolicy", make_vec_env("CartPole-v1", n_envs=8, seed=42, wrapper_class=Aleatorio), n_steps=32,
              batch_size=256, n_epochs=20, learning_rate=0.001, gamma=0.98, gae_lambda=0.8, seed=42).learn(100_000)
probar(robusta, "Entrenada con aleatorizacion del dominio")
```

2. Córrelo:

```
# Windows
python brecha.py

# macOS y Linux
python3 brecha.py
```

3. Compara, mundo por mundo, las dos listas que imprime.

**Qué observar:** la política entrenada solo con la física de fábrica aguanta los 500 pasos en su simulador, con el péndulo cinco veces más pesado y con el motor más débil, pero con un péndulo el doble de largo cae en 13 pasos y con las tres cosas juntas, en 16. La entrenada con la física al azar aguanta entre 405 y 476 pasos en los cinco mundos: un poco menos que la otra en el simulador de fábrica, mucho más en todos los demás. Es el precio habitual de la robustez. En el equipo de prueba, ocupado con otras tareas, tardó unos 10 minutos; con otra versión de las bibliotecas, las cifras cambian.

## Eficiencia de muestras: millones de intentos

La segunda limitación es el costo de aprender. La **eficiencia de muestras** (*sample efficiency*) mide cuántas interacciones con el entorno necesita un método para aprender una tarea, y la del refuerzo es, en general, mala. El DQN de Atari de 2015 entrenó con 50 millones de cuadros por juego, unos 38 días de juego continuo; el probador humano con quien se lo comparó había practicado dos horas. OpenAI Five acumuló el equivalente a 45.000 años de partidas de Dota 2. AlphaGo Zero jugó 4,9 millones de partidas contra sí mismo en tres días.

En este curso las cifras son chicas porque los problemas lo son, pero la proporción se mantiene. El PPO del capítulo 10 necesitó unos 20.000 pasos para dominar CartPole: unos 7 minutos de péndulo real, con un péndulo que se cae cientos de veces. El caminante del laboratorio, 100.000 pasos. Un robot del almacén que tardara 2 segundos por movimiento necesitaría más de dos días sin parar para juntar los pasos del caminante, y cada choque sería parte del aprendizaje.

Por eso casi todo el refuerzo que funciona en el mundo físico se entrena en simulación, y por eso importan tanto los métodos que aprovechan mejor los datos del capítulo 10: SAC y su memoria de repetición, que enseñó a caminar a un robot real en unas dos horas, y los métodos basados en modelo, que aprenden cómo responde el mundo y practican en su imaginación. Cuando no hay simulador ni se puede practicar en el mundo, queda una tercera vía.

## Refuerzo fuera de línea: aprender de datos ya registrados

Muchas empresas tienen años de registros de decisiones y sus consecuencias: qué ruta tomó cada robot y cuánto tardó, qué oferta vio cada cliente y si compró, qué ajuste hizo un operador y qué pasó con la máquina. El **refuerzo fuera de línea** (*offline reinforcement learning*, también llamado *batch RL*) intenta aprender una política solo a partir de ese registro, sin interactuar con el mundo durante el entrenamiento.

> **Imagínalo así.** Es como aprender a manejar mirando los videos de las cámaras de otros conductores. Puedes aprender mucho de cómo frenan, cuándo doblan y qué pasa después. Pero si nadie en los videos tomó nunca cierta calle, no sabes qué hay ahí, y sería imprudente concluir que es un atajo solo porque nadie la tomó y nadie chocó en ella.

El problema central es justamente ese. En el refuerzo en línea, si el agente sobrestima una acción, la prueba, ve que era mala y corrige. Fuera de línea no puede probar nada: si su estimación de una acción que nadie tomó sale alta por error, nada la desmiente, y la política aprendida elige justo esas acciones. Es el **corrimiento de la distribución** (*distribution shift*): la política nueva visita estados y acciones que el registro no cubre. Los métodos fuera de línea modernos, como CQL (2020), son **conservadores** a propósito: castigan el valor de las acciones poco representadas en los datos y prefieren quedarse cerca de lo que hicieron los operarios.

*Diagrama: **En línea frente a fuera de línea.** A la izquierda, el refuerzo de todo el curso: el agente actúa, el entorno responde y el agente corrige sus errores probando. A la derecha, el refuerzo fuera de línea: el agente solo lee un registro de lo que hicieron otros. El peligro, en rojo: acciones que nadie probó, cuyo valor estimado nadie puede desmentir.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-por-refuerzo/12-refuerzo-en-el-mundo.html#12-diagrama-4))

Es una vía atractiva donde equivocarse es caro y los registros abundan: medicina, logística, recomendaciones, control industrial. Su límite es el registro mismo: un método fuera de línea puede mejorar lo que hacían los operarios, pero difícilmente descubre algo que nadie probó nunca.

## Casos: juegos, robótica, control de energía, recomendaciones y redes

El refuerzo ya salió del laboratorio en varios terrenos, casi siempre con un simulador detrás o con decisiones baratas de probar:

- **Juegos.** De TD-Gammon (1992) a DQN en Atari (2015), AlphaGo (2016), AlphaZero (2017), AlphaStar en StarCraft II (2019) y Gran Turismo Sophy (2022), que le ganó a los mejores pilotos del videojuego de carreras de Sony. Los juegos son el caso ideal: simulador perfecto, recompensa clara y millones de partidas gratis.
- **Robótica.** La mano Dactyl (2019), los robots de cuatro patas que caminan sobre terreno difícil (ANYmal, desde 2019) y la manipulación de objetos, casi siempre entrenados en simulación con aleatorización del dominio. Cómo se modela y se controla un robot está en [Robótica, cap. 5 «Dinámica: fuerzas, pares y simulación»](https://aaramirez.github.io/robotica/05-dinamica.html) y [Robótica, cap. 7 «Control: del lazo abierto al PID»](https://aaramirez.github.io/robotica/07-control.html).
- **Control de energía.** En 2016, DeepMind y Google redujeron hasta un 40 % la energía usada para enfriar un centro de datos con un sistema que recomendaba ajustes; en 2018 pasó a controlar el enfriamiento directamente. En 2022, DeepMind y la EPFL de Lausana controlaron con refuerzo el plasma de un reactor de fusión experimental, un tokamak.
- **Recomendaciones y publicidad.** Los bandidos del capítulo 1 se usan desde hace más de una década para elegir noticias, portadas y anuncios. En 2019, un equipo de Google presentó un recomendador de YouTube entrenado con REINFORCE y una corrección *off-policy*, que describió como una de las mejoras más grandes del sistema en años.
- **Redes.** En 2017, Pensieve, del MIT, aprendió con A3C a elegir la calidad de video en un servicio de streaming según el estado de la red, y mejoró la experiencia entre un 12 y un 25 % frente a los mejores algoritmos escritos a mano. Hay trabajos similares en control de congestión, enrutamiento y asignación de recursos de radio en redes móviles.

> **Un caso real.** El caso del centro de datos de Google muestra cómo se lleva el refuerzo a un sistema real con cuidado. En la primera versión, de 2016, el modelo solo recomendaba ajustes y los operadores decidían. En 2018 pasó a controlar el enfriamiento, pero con capas de seguridad: cada acción propuesta se verificaba contra restricciones escritas por los ingenieros, el sistema elegía solo entre acciones que su modelo consideraba confiables y los operadores podían tomar el control en cualquier momento. Aun con esas restricciones, ahorraba en promedio un 30 % de la energía de enfriamiento. La lección es la del capítulo 10: mejorar sin alejarse demasiado de lo que se sabe seguro.

## Cuándo no usar refuerzo: un modelo supervisado o una regla bastan

El refuerzo es la herramienta para decisiones **en secuencia**, cuyas consecuencias llegan después, cuando se puede probar mucho. Fuera de ese terreno suele haber algo mejor:

- **Si cada decisión es independiente** y se sabe cuál fue la respuesta correcta, como clasificar un correo o predecir la demanda de mañana, es un problema supervisado: más simple, más barato y con mejores garantías. Ver [Aprendizaje automático](https://aaramirez.github.io/aprendizaje-estadistico/temario.html). Si la decisión es independiente pero solo se ve la recompensa de lo que se eligió, un bandido del capítulo 1 alcanza.
- **Si no hay simulador ni forma barata de probar**, y no hay registros que cubran las decisiones importantes, el refuerzo no tiene de dónde aprender.
- **Si no se puede escribir la recompensa** sin dejar atajos, conviene aprender de las preferencias de personas (capítulo 11) o imitar a expertos.
- **Si una regla simple ya funciona**, úsala. En el capítulo 8, la regla de una línea «empuja hacia donde cae, contando el giro» aguantaba 484 pasos de media en CartPole, sin entrenar nada. Una regla se entiende, se audita y no tiene atajos ocultos. Y si el modelo del problema se conoce, la programación dinámica del capítulo 4 o la [investigación de operaciones](https://aaramirez.github.io/investigacion-de-operaciones/temario.html) dan la solución óptima sin prueba y error.

*Diagrama: **¿Refuerzo o no?** Cuatro preguntas de arriba abajo: si las decisiones se encadenan con efectos diferidos, si hay un simulador o se puede probar barato, si la recompensa se puede escribir sin atajos y si una regla simple ya funciona. Cada respuesta que no acompaña lleva a otra herramienta (rojo). Solo al final, probar el refuerzo, empezando por el simulador.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-por-refuerzo/12-refuerzo-en-el-mundo.html#12-diagrama-5))

> **En la práctica.** **La decisión de Teodoro.** Noemí terminó la presentación con un plan, no con una promesa. El robot seguiría aprendiendo solo en el simulador de Ulises, con la fricción, el peso de las cajas y el retraso de los sensores sorteados en cada episodio, porque el laboratorio de la brecha había mostrado lo que pasa si no. Yolanda revisaría la recompensa antes de cada entrenamiento, buscando atajos, y la rampa y el foso quedarían como zonas prohibidas por una regla escrita a mano, fuera del alcance del aprendizaje. Antes de tocar el piso, la política aprendida se compararía en el simulador con las rutas programadas de hoy, midiendo lo que Teodoro mide: viajes por hora, entregas a tiempo y robots dañados. Y el primer robot real trabajaría un mes en una sola zona, con un operario capaz de detenerlo. Teodoro hizo una última pregunta: «¿Y para las estanterías que se mueven cada temporada?». Ese era el problema con que había empezado todo, y la respuesta fue la del curso entero: se cambia la maqueta, se vuelve a entrenar, y el robot aprende solo la ruta nueva.

## La idea clave

Un agente de refuerzo optimiza exactamente la recompensa que recibe, y si esa recompensa tiene un atajo, lo encuentra: es el *reward hacking*. Se puede orientar al agente con bonos, pero solo los que son diferencias de un potencial dejan intacta la mejor política. El entrenamiento ocurre casi siempre en un simulador, que nunca es igual al mundo; la aleatorización del dominio enseña políticas que funcionan en muchos mundos y, con suerte, en el real. El refuerzo necesita muchísimos intentos, y donde no se puede practicar, el refuerzo fuera de línea aprende de registros con desconfianza hacia lo que nadie probó. Funciona en juegos, robots, energía, recomendaciones y redes, y muchas veces un modelo supervisado o una regla bastan. El agente optimiza la recompensa que le diste, no la que querías darle.

## Pruébate

### Pruébate

- **¿Por qué el *reward hacking* no es un error del algoritmo?**
  Respuesta: Porque el algoritmo hace exactamente lo que se le pide: maximizar la recompensa. El error está en la recompensa, que dice algo distinto de lo que se quería.
- **¿Qué tiene de especial un bono de la forma γΦ(s′) − Φ(s)?**
  Respuesta: Que a lo largo de cualquier camino los bonos suman lo mismo (menos el potencial del punto de partida), así que ningún camino gana más que otro gracias a ellos y la política óptima no cambia; en cambio, puede orientar al agente al principio.
- **En el laboratorio del bote, ¿por qué hacer que los blancos no reaparezcan elimina el atajo?**
  Respuesta: Porque los puntos de los blancos ya no se pueden repetir: después de juntarlos una vez, lo único que queda por ganar es terminar la carrera.
- **¿Qué es la aleatorización del dominio y qué precio suele tener?**
  Respuesta: Sortear en cada episodio los parámetros del simulador (fricción, masas, retrasos) para que la política funcione en muchos mundos. El precio es rendir algo menos en el mundo exacto del simulador.
- **¿Cuál es el peligro central del refuerzo fuera de línea?**
  Respuesta: Que la política aprendida elija acciones que el registro no cubre y cuyo valor quedó sobrestimado por error, sin posibilidad de probarlas para corregirlo (corrimiento de la distribución).
- **Da dos situaciones en que no conviene usar refuerzo.**
  Respuesta: Cuando cada decisión es independiente y se conoce la respuesta correcta (mejor un modelo supervisado), cuando no hay simulador ni forma barata de probar, cuando la recompensa no se puede escribir sin atajos, o cuando una regla simple ya funciona bien.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Quién fue Charles Goodhart y en qué discusión de política monetaria formuló la ley que lleva su nombre?
   Pista: busca «Goodhart's law 1975 monetary policy».
2. ¿Qué es el aprendizaje por refuerzo inverso y cómo infiere una recompensa observando a un experto?
   Pista: busca «inverse reinforcement learning Ng Russell 2000».
3. ¿Cómo se estima qué tan buena sería una política nueva usando solo registros de otra, antes de ponerla en marcha (evaluación fuera de la política)?
   Pista: busca «off-policy evaluation doubly robust estimator».
4. ¿Qué es un gemelo digital y en qué se diferencia de un simulador como los de este capítulo?
   Pista: busca «digital twin vs simulation».
5. ¿Qué es la aleatorización automática del dominio (ADR) y cómo decide sola cuánto ampliar los rangos?
   Pista: busca «automatic domain randomization OpenAI Rubik's cube».

## Para saber más

### Para saber más

- [Policy invariance under reward transformations](https://people.eecs.berkeley.edu/~pabbeel/cs287-fa09/readings/NgHaradaRussell-shaping-ICML1999.pdf) · el artículo de Ng, Harada y Russell sobre el moldeado con potencial (1999), en inglés
- [Specification gaming: the flip side of AI ingenuity](https://deepmind.google/discover/blog/specification-gaming-the-flip-side-of-ai-ingenuity/) · los atajos de los agentes, con la lista de ejemplos, de DeepMind, en inglés
- [Sim-to-Real Transfer of Robotic Control with Dynamics Randomization](https://arxiv.org/abs/1710.06537) · la aleatorización de la física para cruzar al robot real (2017), en inglés
- [Offline Reinforcement Learning: Tutorial, Review, and Perspectives on Open Problems](https://arxiv.org/abs/2005.01643) · el panorama del refuerzo fuera de línea (2020), en inglés
- [Concrete Problems in AI Safety](https://arxiv.org/abs/1606.06565) · el artículo que puso en la agenda el reward hacking y otros riesgos (2016), en inglés
