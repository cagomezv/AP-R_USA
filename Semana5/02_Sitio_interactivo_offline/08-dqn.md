---
titulo: "Aproximación de funciones y DQN"
curso: "Aprendizaje por refuerzo"
posicion: "Capítulo 08 de 12"
url: https://aaramirez.github.io/aprendizaje-por-refuerzo/08-dqn.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Aproximación de funciones y DQN

*Una tabla no puede guardar un valor para cada ángulo de un péndulo ni para cada pantalla de un videojuego. La salida es reemplazarla por una red que estima Q. Este capítulo cuenta por qué esa combinación tiende a descontrolarse y cómo DQN la estabilizó con dos trucos: una memoria de experiencias mezcladas y un objetivo que se mueve despacio.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/aprendizaje-por-refuerzo/08-dqn.html.

## De la tabla a una función: generalizar entre estados parecidos

Ulises Robles llegó a la reunión con una pregunta que la tabla Q no podía contestar. «Los robots de verdad no saben en qué casilla están», dijo. «Saben su posición en centímetros, su velocidad y el ángulo de la carga. Son números continuos. ¿Cuántas filas tiene una tabla para eso?». Ninguna cantidad alcanza: entre 10 y 11 centímetros hay infinitas posiciones.

Para probar antes de tocar un robot, Noemí Ferrer y Ulises eligieron el problema de control más clásico del refuerzo: el **péndulo invertido sobre un carro** (*cart-pole*), que Andrew Barto, Richard Sutton y Charles Anderson usaron en 1983 y que Gymnasium trae como `CartPole-v1`. Un palo está apoyado sobre un carro que se mueve por una pista. En cada paso, el agente empuja el carro a la izquierda o a la derecha. Gana +1 por cada paso que el palo sigue en pie, y el episodio termina si el palo se inclina más de 12° o el carro se sale de la pista (±2,4 metros). El tope es de 500 pasos: 10 segundos de simulación, a 50 pasos por segundo. El estado son cuatro números: la posición del carro $x$, su velocidad $v$, el ángulo del palo θ y su velocidad de giro ω.

Un agente que empuja al azar aguanta 22 pasos de media. La regla «empuja hacia donde cae» llega a 42. La regla «empuja hacia donde cae, contando también hacia dónde gira» llega a 484: el problema tiene solución sencilla, pero el agente no la conoce. Tiene que descubrirla a partir de la recompensa, y sin una tabla.

> **Imagínalo así.** Un tasador de casas no necesita haber visto tu casa para estimar su precio. Le basta con saber los metros cuadrados, el barrio y la antigüedad, porque aprendió que casas parecidas valen parecido. Si tuviera que memorizar el precio de cada casa por su dirección, como una tabla, no podría decir nada de una casa nueva. La aproximación de funciones es convertir al agente en tasador.

La idea es reemplazar la tabla por una **función** con parámetros $\theta$ que, dado un estado, devuelva una estimación de $Q$: se escribe $Q(s, a; \theta)$. A eso se le llama **aproximación de funciones** (*function approximation*). Tiene dos ventajas que la tabla no tiene. Ocupa poco: unos cientos o miles de parámetros en lugar de una celda por estado. Y **generaliza** (*generalizes*): lo que aprende en un estado mueve también la estimación de los estados parecidos, incluso de los que nunca vio.

*Diagrama: **La misma pregunta, tres respuestas.** A la izquierda, la tabla Q de la maqueta: una celda por casilla y acción, con la mejor de cada fila en morado. En el centro, una función lineal: se describe el estado con unos pocos rasgos elegidos a mano (la distancia al premio, a la trampa más cercana) y Q es una suma ponderada de ellos. A la derecha, una red neuronal: entran los cuatro números de CartPole, pasan por dos capas ocultas de 32 neuronas y salen dos valores, uno por acción.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-por-refuerzo/08-dqn.html#08-diagrama-1))

## Aproximación lineal y con redes neuronales

La función más sencilla es una **aproximación lineal** (*linear approximation*). Se describe el estado con un vector de **rasgos** (*features*) $\phi(s)$, como la distancia al premio o si hay una estantería al lado, y se estima

$$
Q(s, a; \theta) = \theta_a \cdot \phi(s)
$$

una suma ponderada de los rasgos, con un vector de pesos $\theta_a$ para cada acción. Aprender es ajustar esos pesos. La regla sale de Q-learning casi sin cambios: se calcula el mismo objetivo, $y = R + \gamma \max_{a'} Q(S', a'; \theta)$, y se mueven los pesos para acercar la estimación a ese objetivo, en la dirección que más reduce el error al cuadrado:

$$
\theta_A \leftarrow \theta_A + \alpha \left[ y - Q(S, A; \theta) \right] \phi(S)
$$

Es un paso de **descenso por gradiente** (*gradient descent*), como en una regresión. Hay una trampa: el objetivo $y$ también depende de $\theta$, pero se lo trata como si fuera un número fijo. Por eso se habla de un método de **semigradiente** (*semi-gradient*). Cuando la tabla corrige una celda, las otras no se enteran; cuando la función lineal corrige sus pesos, cambian a la vez los valores de todos los estados que comparten esos rasgos.

El problema de la aproximación lineal es que **alguien tiene que elegir los rasgos**, y la calidad del agente depende de esa elección. Para CartPole, un buen ingeniero encontraría rasgos útiles; para una pantalla de videojuego de 84 × 84 píxeles, nadie sabe escribirlos a mano. Una **red neuronal** (*neural network*) resuelve eso: aprende sus propios rasgos en las capas ocultas. Para CartPole, una red pequeña alcanza: cuatro entradas, dos capas ocultas de 32 neuronas con activación ReLU y dos salidas, una por acción. Tiene 1.282 parámetros. Que la red dé los dos valores a la vez, en lugar de recibir la acción como entrada, permite elegir la mejor acción con un solo cálculo.

La regla de aprendizaje es la misma de la versión lineal, con el gradiente calculado por **retropropagación** (*backpropagation*): se define la pérdida $(y - Q(S, A; \theta))^2$ y se ajustan todos los pesos de la red para bajarla. Cómo se entrena una red, qué son ReLU, la retropropagación y el optimizador Adam está en [Aprendizaje profundo](https://aaramirez.github.io/aprendizaje-profundo/temario.html). Aquí importa otra cosa: en el aprendizaje supervisado, las respuestas correctas están fijas en un archivo; aquí las fabrica la propia red, y cambian cada vez que ella aprende.

## La tríada mortal: aproximación, *bootstrapping* y *off-policy*

Durante los años noventa se acumularon ejemplos incómodos: Q-learning con una función lineal, en problemas pequeñísimos, podía hacer que los valores crecieran sin límite. Leemon Baird publicó en 1995 un contraejemplo de siete estados en el que los pesos divergen aunque todas las recompensas sean cero. Sutton y Barto le pusieron nombre al patrón: la **tríada mortal** (*deadly triad*). Aparece cuando se juntan tres ingredientes:

1. **Aproximación de funciones**: corregir un estado mueve a otros.
2. ***Bootstrapping***: el objetivo se construye con otra estimación ($R + \gamma \max Q(S', \cdot)$) en lugar de esperar el retorno real, como hace TD desde el capítulo 6.
3. **Aprendizaje *off-policy***: se aprende sobre una política (la codiciosa) con experiencias de otra (la que explora), como hace Q-learning desde el capítulo 7.

> **Imagínalo así.** Imagina que mides la altura de una pared con una regla de goma, y que cada vez que corriges tu estimación la regla se estira un poco en la dirección en que corregiste. Si además mides siempre las mismas zonas de la pared y nunca las que más importan, cada corrección empuja la siguiente en la misma dirección. Con una regla rígida, o midiendo toda la pared por igual, el error se controla; con las tres cosas juntas, se dispara.

Con dos de los tres, las cosas suelen ir bien: Q-learning con tabla es *bootstrapping* y *off-policy*, y converge; TD con una función lineal sobre la política que se sigue también. Con los tres juntos no hay garantía. Q-learning con una red tiene los tres, y además una red neuronal es mucho menos predecible que una función lineal. Hasta 2013, la opinión dominante era que esa combinación no era confiable.

*Diagrama: **La tríada mortal.** Tres círculos que se cruzan: aproximación de funciones (azul), *bootstrapping* (ámbar) y *off-policy* (morado). En cada cruce de dos hay un método que suele funcionar: TD o SARSA con una red, Monte Carlo fuera de la política con una red, Q-learning con tabla. En el centro, donde se juntan los tres, está DQN, que se protege con dos trucos: la memoria de repetición y la red objetivo.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-por-refuerzo/08-dqn.html#08-diagrama-2))

## DQN (2013-2015): Atari a partir de los píxeles

En diciembre de 2013, un equipo de DeepMind encabezado por Volodymyr Mnih publicó «Playing Atari with Deep Reinforcement Learning». Presentaban la **red Q profunda** (*Deep Q-Network*, DQN): Q-learning con una **red convolucional** (*convolutional neural network*), la arquitectura de las redes que reconocen imágenes, que recibía directamente los píxeles de la pantalla y devolvía un valor Q para cada botón del control. La probaron en siete juegos de la consola Atari 2600, a través del **entorno de aprendizaje de arcade** (*Arcade Learning Environment*, ALE), un emulador pensado para investigar. Superó a los métodos anteriores en seis y a un jugador experto en tres.

En febrero de 2015, la versión ampliada salió en la revista *Nature*: «Human-level control through deep reinforcement learning». La misma red, con los mismos hiperparámetros, aprendió 49 juegos distintos, cada uno desde cero y sin más información que los píxeles, la puntuación y el aviso de fin de partida. En 29 de ellos alcanzó al menos el 75 % de la puntuación de un probador de juegos profesional. Cada juego se entrenó con 50 millones de cuadros, el equivalente a unos 38 días de juego continuo.

*Diagrama: **La red de DQN para Atari.** De izquierda a derecha: los cuatro últimos cuadros de la pantalla, reducidos a 84 × 84 píxeles en gris; tres capas de convolución (32 filtros de 8 × 8, 64 de 4 × 4 y 64 de 3 × 3), que encogen la imagen a 7 × 7 mientras extraen rasgos; una capa densa de 512 neuronas; y la salida, con un valor Q por cada acción posible del juego, entre 4 y 18. Abajo, tres detalles: por qué se apilan cuatro cuadros, por qué la red es la misma para todos los juegos y por qué la recompensa se recorta.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-por-refuerzo/08-dqn.html#08-diagrama-3))

Tres decisiones de diseño valen la pena. Se apilan **cuatro cuadros seguidos** porque una sola imagen no dice hacia dónde se mueve la pelota: el estado tiene que incluir el movimiento para ser de Markov, como pedía el capítulo 2. La recompensa se **recorta** a −1, 0 o +1, para que la misma tasa de aprendizaje sirva en juegos que dan 10 puntos y en juegos que dan 1.000. Y el agente decide cada cuatro cuadros y repite la acción en los intermedios, lo que cuadruplica la velocidad del entrenamiento.

Pero la novedad no era la red convolucional, que ya existía. Era que el entrenamiento no se descontrolaba. Lo lograron con dos trucos que atacan la tríada mortal sin quitar ninguno de sus ingredientes.

> **Laboratorio interactivo: El péndulo invertido (CartPole): un DQN aprende a equilibrarlo, con la curva de recompensa**
>
> Pulsa «Entrenar». Durante unos 20 episodios el agente solo junta experiencia empujando al azar; después empieza a aprender. Mira las dos barras debajo del péndulo: son los dos valores Q que da la red para el estado actual, y la morada es la acción que elegiría. Cuando la curva pase de 200, pausa y pulsa «Probar la política» para verla equilibrar sin explorar. Prueba otra semilla: ¿aprende siempre igual de rápido?
>
> Se usa en la página: https://aaramirez.github.io/aprendizaje-por-refuerzo/08-dqn.html#08-lab-1

En el laboratorio, con la semilla de referencia, el agente pasa de unos 20 pasos a más de 195 de media hacia el episodio 125, y sigue entre 200 y 300 hasta el 250. Con otras dos semillas, el cruce de los 195 ocurre en los episodios 118 y 153. No es una curva suave: hay un tramo, antes de despegar, en el que el péndulo dura **menos** que al azar, porque ε ya bajó y la red repite con convicción una acción que todavía cree buena.

## La memoria de repetición de experiencias

El primer problema de entrenar una red con Q-learning puro es el orden de los datos. Las transiciones llegan una detrás de otra, y cien pasos seguidos de un mismo episodio se parecen muchísimo: el péndulo cayendo despacio a la derecha, cien veces. Una red entrenada así se ajusta a lo último que vio y olvida el resto. Los métodos de descenso por gradiente suponen, además, que los ejemplos de cada lote son independientes, y aquí no lo son.

> **Imagínalo así.** Un estudiante que prepara un examen leyendo solo el último capítulo, una y otra vez, se lo sabe de memoria y olvida los anteriores. Uno que escribe cada tema en una ficha, las mete en una caja y cada noche saca un puñado al azar, repasa todo un poco cada vez, y los temas difíciles vuelven aunque los haya estudiado hace semanas.

La **memoria de repetición de experiencias** (*experience replay*), propuesta por Long-Ji Lin en 1992, es esa caja de fichas. Cada transición $(s, a, r, s', \text{fin})$ se guarda en una memoria circular: la de Atari guardaba el último millón; la del laboratorio, las últimas 50.000. Para aprender, no se usa la transición que acaba de pasar, sino un **minilote** (*minibatch*) de 32 transiciones sacadas al azar de toda la memoria. Así se logran tres cosas:

- **Se rompe la correlación**: el minilote mezcla momentos distintos de episodios distintos.
- **Se reutiliza la experiencia**: cada transición sirve en muchas actualizaciones, no en una sola. En un robot real, donde cada experiencia cuesta tiempo y desgaste, eso importa mucho.
- **Se suaviza el cambio**: la distribución de los datos con que aprende la red cambia despacio, porque la memoria guarda experiencias de la política actual y de las anteriores.

Usar experiencias de políticas viejas solo es posible porque Q-learning es *off-policy*: como mostró el capítulo 7, su objetivo no depende de qué política generó la transición. Con SARSA, que es *on-policy*, la memoria no serviría de la misma manera.

## La red objetivo

El segundo problema es más sutil. En Q-learning con tabla, corregir $Q(S, A)$ no cambia $\max Q(S', \cdot)$, salvo que $S'$ y $S$ sean el mismo estado. Con una red, en cambio, corregir la estimación de un estado mueve las de todos los estados parecidos, **incluido el siguiente**. Cada paso de aprendizaje mueve el objetivo hacia el que se está aprendiendo: es perseguir la propia sombra.

> **Imagínalo así.** Un tirador apunta a un blanco montado en un carrito que, cada vez que él dispara, avanza un poco en la dirección del disparo. Corrige la puntería, el blanco se mueve; vuelve a corregir, el blanco se vuelve a mover. La solución es atornillar el blanco durante un rato, apuntar con calma y moverlo solo cada tanto.

La **red objetivo** (*target network*) atornilla el blanco. Es una copia de la red, $Q^-$, que se usa solo para calcular el objetivo:

$$
y = R + \gamma \max_{a'} Q^-(S', a')
$$

La red que aprende, la **red en línea** (*online network*), se corrige en cada paso hacia ese $y$. La red objetivo no aprende: se reemplaza por una copia de la red en línea cada $C$ pasos. En Atari, $C$ era 10.000 actualizaciones; en el laboratorio, 100 pasos. Entre copia y copia, el objetivo queda quieto y el problema se parece a una regresión supervisada común. La pérdida de cada transición es $(Q(S, A; \theta) - y)^2$, y el gradiente solo pasa por la red en línea.

*Diagrama: **Un paso de DQN.** ① La red en línea (verde azulado) elige una acción con ε-codicioso y ② el entorno (gris) devuelve la recompensa y el estado siguiente. ③ La transición se guarda en la memoria de repetición (ámbar). ④ Se saca un minilote de 32 transiciones al azar (rosa). ⑤ Para cada una, la red objetivo da el mejor valor del estado siguiente, se calcula el objetivo y y el error, y el gradiente corrige la red en línea (azul). ⑥ Cada C pasos, la línea punteada: la red objetivo se reemplaza por una copia de la red en línea.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-por-refuerzo/08-dqn.html#08-diagrama-4))

¿Cuánto aporta cada truco? El laboratorio siguiente entrena, con la misma semilla, el DQN completo y una variante sin alguno de los dos. Sin memoria de repetición, aprendiendo de cada transición una vez y en orden, el agente no pasa de unos 40 pasos y termina cayendo en unos 10, peor que al azar. Sin red objetivo, sube a 150 o 290 pasos y después se derrumba hacia 20 a 80: la red persigue su propia cola. Con los dos trucos, sube a 200 o 300 y se queda.

> **Laboratorio interactivo: Apaga la memoria de repetición o la red objetivo y mira cómo se vuelve inestable el aprendizaje**
>
> Empieza como está: tu variante no tiene memoria. Pulsa «Entrenar las dos» y compara la curva morada con la gris punteada, el DQN completo. Después enciende la memoria y apaga la red objetivo, y vuelve a entrenar. Por último, apaga las dos. Prueba también con otra semilla: ¿el derrumbe sin red objetivo llega siempre en el mismo episodio?
>

>
> Se usa en la página: https://aaramirez.github.io/aprendizaje-por-refuerzo/08-dqn.html#08-lab-2

### Práctica (en la terminal): DQN en CartPole con Stable-Baselines3

Vas a entrenar un DQN con **Stable-Baselines3** (SB3), una biblioteca de código abierto con implementaciones probadas de los algoritmos de este curso, usando los hiperparámetros que publica su colección RL Zoo para CartPole. Entra a `refuerzo`, activa el entorno e instala PyTorch en su versión para procesador (unos 200 MB; si ya la instalaste, sáltalo) y Stable-Baselines3:

```
# Windows
cd $HOME\refuerzo
.venv\Scripts\activate
pip install torch --index-url https://download.pytorch.org/whl/cpu
pip install stable-baselines3

# macOS y Linux
cd ~/refuerzo
source .venv/bin/activate
pip install torch --index-url https://download.pytorch.org/whl/cpu
pip install stable-baselines3
```

1. Guarda este programa como `dqn_cartpole.py`:

```
"""DQN en CartPole-v1 con Stable-Baselines3 y los hiperparámetros de RL Zoo."""
import time
import gymnasium as gym
from stable_baselines3 import DQN
from stable_baselines3.common.monitor import Monitor
from stable_baselines3.common.evaluation import evaluate_policy

env = Monitor(gym.make("CartPole-v1"))
modelo = DQN(
    "MlpPolicy", env,
    learning_rate=2.3e-3, batch_size=64, buffer_size=100_000, learning_starts=1000,
    gamma=0.99, target_update_interval=10, train_freq=256, gradient_steps=128,
    exploration_fraction=0.16, exploration_final_eps=0.04,
    policy_kwargs=dict(net_arch=[256, 256]), seed=42, verbose=0,
)
print(modelo.q_net)          # la red: 4 entradas, dos capas de 256, 2 salidas (un Q por accion)

inicio = time.time()
modelo.learn(total_timesteps=50_000)
print(f"\nEntrenamiento: {time.time() - inicio:.0f} s")

largos = env.get_episode_lengths()
print(f"Episodios jugados: {len(largos)}")
for k in range(0, len(largos), max(1, len(largos) // 8)):
    tramo = largos[k:k + 20]
    print(f"  episodios {k + 1:4d}-{k + len(tramo):4d}: duran {sum(tramo) / len(tramo):6.1f} pasos de media")

media, desvio = evaluate_policy(modelo, Monitor(gym.make("CartPole-v1")), n_eval_episodes=20, deterministic=True)
print(f"\nSin explorar, 20 episodios de prueba: {media:.1f} +/- {desvio:.1f} pasos (el tope es 500)")
modelo.save("dqn_cartpole")
```

2. Córrelo (en un portátil, unos minutos; en una máquina ocupada puede tardar bastante más):

```
# Windows
python dqn_cartpole.py

# macOS y Linux
python3 dqn_cartpole.py
```

3. Mira primero la red que imprime, después cómo crece la duración de los episodios y, al final, la prueba sin explorar.

**Qué observar:** en la corrida de prueba, el agente jugó 479 episodios. Durante los primeros 140, mientras ε baja y la memoria se llena, los episodios duran unos 20 pasos, como al azar; después la duración sube a saltos (77, 123, cae a 56, 102, 252) y los últimos superan los 400. La prueba sin explorar da 500 ± 0: los 20 episodios llegan al tope. La curva no es suave ni siquiera con los hiperparámetros afinados por RL Zoo, igual que en el laboratorio. Los hiperparámetros dicen mucho: `buffer_size` es el tamaño de la memoria de repetición, `batch_size` el del minilote, `exploration_fraction` y `exploration_final_eps` describen cómo baja ε, y `train_freq=256` con `gradient_steps=128` significa que el agente juega 256 pasos y después hace 128 correcciones seguidas. Con otra versión de PyTorch o de SB3, los números pueden cambiar.

### Práctica (en la terminal): Abre la red y mira los valores Q

Vas a cargar la red que guardó la práctica anterior (`dqn_cartpole.zip`) y a preguntarle cuánto valen las dos acciones en cinco estados elegidos a mano. Usa la misma carpeta y el mismo entorno.

1. Guarda este programa como `mirar_q.py`:

```
"""Abre la red de DQN entrenada y mira los valores Q que estima en algunos estados de CartPole."""
import torch
from stable_baselines3 import DQN

modelo = DQN.load("dqn_cartpole")
estados = {
    "derecho y quieto": [0.0, 0.0, 0.00, 0.0],
    "cae a la derecha": [0.0, 0.0, 0.10, 0.5],
    "cae a la izquierda": [0.0, 0.0, -0.10, -0.5],
    "cerca del borde derecho": [2.2, 0.5, 0.00, 0.0],
    "a punto de caer": [0.0, 0.0, 0.20, 1.5],
}
print("estado                     Q(izquierda)  Q(derecha)   elige")
for nombre, s in estados.items():
    with torch.no_grad():
        q = modelo.q_net(torch.tensor([s], dtype=torch.float32)).numpy()[0]
    print(f"{nombre:26s} {q[0]:10.1f} {q[1]:11.1f}   {'derecha' if q[1] > q[0] else 'izquierda'}")
print(f"\nReferencia: si aguantara para siempre, Q valdria 1 / (1 - gamma) = {1 / (1 - 0.99):.0f}")
print("Parametros de la red:", sum(p.numel() for p in modelo.q_net.parameters()))
```

2. Córrelo:

```
# Windows
python mirar_q.py

# macOS y Linux
python3 mirar_q.py
```

**Qué observar:** en la corrida de prueba, con el péndulo derecho y quieto los dos valores rondan 100, justo 1 / (1 − γ): la red espera aguantar «para siempre», gane la acción que gane. Si el palo cae a la derecha, Q(derecha) supera a Q(izquierda) (94,2 frente a 91,0). Cerca del borde derecho de la pista, los dos valores se desploman (15,5 y −1,8) y elige ir a la izquierda, para alejarse del borde. Y «a punto de caer» vale casi cero para las dos acciones: la red sabe que ese estado está perdido, aunque su elección ahí sea poco confiable, porque casi nunca lo vio. La red tiene 67.586 parámetros, cincuenta veces más que la del laboratorio. Esa es la diferencia con la tabla: nadie le enseñó a la red el estado «cae a la derecha» con esos números exactos, y aun así tiene una opinión sobre él, porque se parece a otros que sí vio.

## Las mejoras: doble DQN, *dueling* y repetición priorizada

DQN abrió una línea de trabajo, y en los tres años siguientes aparecieron decenas de mejoras. Tres se volvieron estándar:

- **Doble DQN** (*Double DQN*, Hado van Hasselt, Arthur Guez y David Silver, 2015). Es la idea del doble Q-learning del capítulo 7, aprovechando que DQN ya tiene dos redes. La red en línea elige la mejor acción del estado siguiente y la red objetivo dice cuánto vale: $y = R + \gamma\, Q^-(S', \arg\max_{a'} Q(S', a'; \theta))$. Basta con cambiar una línea, y reduce la sobreestimación que DQN tenía en muchos juegos.
- **Arquitectura *dueling*** (*dueling network*, Ziyu Wang y otros, 2016). La red se parte en dos cabezas al final: una estima el valor del estado, $V(s)$, y otra la **ventaja** (*advantage*) de cada acción, $A(s, a)$, cuánto mejor o peor es esa acción que el promedio. Q se arma sumándolas. En muchos estados da casi igual qué hacer (el péndulo está quieto en el centro), y la red aprende el valor de esos estados sin tener que aprender cada acción por separado.
- **Repetición priorizada** (*prioritized experience replay*, Tom Schaul y otros, 2016). En lugar de sacar las transiciones de la memoria con la misma probabilidad, saca más a menudo las que tienen un error TD grande: las que sorprendieron a la red. Para no sesgar el aprendizaje, corrige con pesos de muestreo de importancia.

En 2017, el agente **Rainbow** combinó seis de estas mejoras y mostró que se complementan: superó a cada una por separado en los 57 juegos de Atari. Hoy, la versión de DQN de Stable-Baselines3 es la básica, sin estas mejoras, y otras bibliotecas ofrecen variantes más completas. Para problemas con acciones continuas, como la fuerza de un motor, DQN no sirve directamente: no se puede tomar el máximo sobre infinitas acciones. Ese es uno de los motivos del capítulo 9.

> **Un caso real.** En el video que DeepMind publicó junto al artículo de *Nature*, el agente juega Breakout, el juego en que una paleta hace rebotar una pelota contra una pared de ladrillos. A los 10 minutos de entrenamiento casi no le acierta a la pelota. A los 120 minutos juega como un experto. A los 240 minutos encontró algo que nadie le enseñó: abrir un túnel por un costado de la pared para mandar la pelota por detrás, donde rompe ladrillos sola. El agente no sabía qué es un ladrillo ni una pelota; solo veía píxeles y una puntuación. La estrategia del túnel salió de maximizar la recompensa, y por eso el caso se volvió famoso: muestra que un agente puede descubrir soluciones que su diseñador no previó, para bien y, como verá el capítulo 12, también para mal.

> **En la práctica.** **Las cuentas de Ulises.** Noemí le mostró a Ulises el péndulo del laboratorio y la práctica de SB3. Ulises hizo cuentas: el DQN del laboratorio necesitó unos 20.000 a 40.000 pasos de experiencia, y el de SB3, 50.000. A 50 pasos por segundo, eso es entre 7 y 17 minutos de péndulo; en el simulador son segundos, pero en un robot real serían horas de pruebas, con caídas incluidas. Teodoro sacó su conclusión de siempre: «se entrena en el simulador, y al piso solo sale la red ya entrenada». Yolanda preguntó qué pasa si el piso del simulador no patina igual que el de verdad. Nadie tuvo una respuesta completa, y Noemí la anotó para más adelante: es la brecha entre el simulador y la realidad.

## La idea clave

Cuando los estados son demasiados o son números continuos, la tabla Q se reemplaza por una función con parámetros que generaliza entre estados parecidos: una suma ponderada de rasgos o una red neuronal. Pero aproximación, *bootstrapping* y aprendizaje *off-policy* juntos forman la tríada mortal y pueden descontrolarse. DQN, en 2013 y 2015, lo evitó con dos trucos: la **memoria de repetición**, que guarda las experiencias y entrena con minilotes mezclados al azar, y la **red objetivo**, una copia de la red que fija el objetivo durante varios pasos. Con eso, la misma red aprendió 49 juegos de Atari desde los píxeles. Doble DQN, *dueling* y la repetición priorizada lo mejoraron. Estabilizar el aprendizaje: repetir experiencias mezcladas y perseguir un objetivo que cambia despacio.

## Pruébate

### Pruébate

- **¿Qué gana un agente al reemplazar la tabla Q por una función?**
  Respuesta: Memoria, porque guarda unos pocos parámetros en lugar de una celda por estado (y puede manejar estados continuos), y generalización, porque lo que aprende en un estado mueve también la estimación de los estados parecidos que nunca vio.
- **¿Cuáles son los tres ingredientes de la tríada mortal y cuáles tiene DQN?**
  Respuesta: Aproximación de funciones, *bootstrapping* (construir el objetivo con otra estimación) y aprendizaje *off-policy*. DQN tiene los tres.
- **¿Para qué sirve la memoria de repetición?**
  Respuesta: Para romper la correlación entre transiciones seguidas (cada minilote mezcla momentos distintos), reutilizar cada experiencia muchas veces y suavizar el cambio en los datos con que aprende la red.
- **¿Por qué la memoria de repetición funciona con Q-learning y no igual con SARSA?**
  Respuesta: Porque Q-learning es *off-policy*: su objetivo usa el máximo de la tabla y no depende de qué política generó la transición, así que sirven experiencias de políticas viejas. SARSA necesita la acción que tomaría la política actual.
- **¿Qué problema resuelve la red objetivo?**
  Respuesta: Que el objetivo se mueva con cada corrección: con una red, corregir un estado cambia también la estimación del estado siguiente. La red objetivo es una copia congelada que fija el objetivo durante C pasos.
- **¿En qué se diferencia doble DQN de DQN?**
  Respuesta: En el objetivo: la red en línea elige la mejor acción del estado siguiente y la red objetivo dice cuánto vale, en lugar de que la red objetivo haga las dos cosas. Así se reduce la sobreestimación.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la codificación en mosaicos (*tile coding*) y por qué fue la forma favorita de construir rasgos para la aproximación lineal antes de las redes?
   Pista: busca «tile coding Sutton Barto capítulo 9».
2. ¿Cómo es el contraejemplo de Baird y por qué los pesos divergen aunque todas las recompensas sean cero?
   Pista: busca «Baird's counterexample off-policy divergence».
3. ¿Qué es la actualización suave de la red objetivo (*Polyak averaging*) y en qué se diferencia de copiarla cada C pasos?
   Pista: busca «soft target update tau Polyak».
4. ¿Qué es el aprendizaje Q distribucional (C51) y por qué estimar toda la distribución del retorno, y no solo su media, ayuda?
   Pista: busca «distributional reinforcement learning C51 Bellemare 2017».
5. ¿Por qué DQN fallaba en Montezuma's Revenge y qué propusieron los métodos de exploración por curiosidad?
   Pista: busca «Montezuma's Revenge exploration intrinsic motivation».

## Para saber más

### Para saber más

- [Human-level control through deep reinforcement learning](https://www.nature.com/articles/nature14236) · el artículo de DQN en Nature (2015), en inglés
- [Playing Atari with Deep Reinforcement Learning](https://arxiv.org/abs/1312.5602) · la primera versión de DQN (2013), en inglés
- [Rainbow: Combining Improvements in Deep Reinforcement Learning](https://arxiv.org/abs/1710.02298) · las seis mejoras de DQN combinadas (2017), en inglés
- [DQN en Stable-Baselines3](https://stable-baselines3.readthedocs.io/en/master/modules/dqn.html) · la documentación de la implementación de las prácticas, en inglés
