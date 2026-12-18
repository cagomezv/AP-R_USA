---
titulo: "Gradiente de política y actor-crítico"
curso: "Aprendizaje por refuerzo"
posicion: "Capítulo 09 de 12"
url: https://aaramirez.github.io/aprendizaje-por-refuerzo/09-gradiente-de-politica.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Gradiente de política y actor-crítico

*DQN aprende cuánto vale cada acción y después elige la mejor. Hay otro camino: aprender directamente la política, una red que devuelve probabilidades, y empujarla hacia lo que salió bien. Este capítulo arma REINFORCE, muestra por qué su señal es tan ruidosa y cómo una segunda red, el crítico, la vuelve confiable.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/aprendizaje-por-refuerzo/09-gradiente-de-politica.html.

## Por qué optimizar la política: acciones continuas y políticas al azar

Yolanda Pinto trajo un dato del piso que cambiaba las reglas. «Los robots nuevos no tienen cuatro botones», dijo. «Al motor de cada rueda se le manda una velocidad: cualquier número entre menos uno y uno. Y para girar, las dos ruedas a velocidades distintas». Noemí Ferrer hizo la cuenta enseguida. DQN elige la acción con $\max_a Q(s, a)$: con dos acciones, compara dos números; con una velocidad continua por rueda, tendría que encontrar el máximo entre infinitas combinaciones en cada paso. Se puede cortar cada velocidad en tramos, pero con dos ruedas y veinte tramos ya son 400 acciones, y con un brazo de seis articulaciones serían 20⁶, 64 millones.

Todos los métodos del curso hasta aquí son **basados en valores** (*value-based*): aprenden $V$ o $Q$ y la política sale de ellos, eligiendo la acción de mayor valor. Este capítulo presenta la otra gran familia, los métodos **basados en la política** (*policy-based*): aprenden la política directamente, como una función con parámetros, sin que haga falta una tabla de valores para decidir.

> **Imagínalo así.** Hay dos maneras de aprender a lanzar dardos. Una es armar una tabla mental de cuántos puntos da cada combinación de ángulo y fuerza y, en cada tiro, buscar la mejor: funciona con pocas combinaciones, pero hay infinitas. La otra es tirar, ver dónde cayó y corregir el gesto un poco hacia lo que funcionó, sin calcular nunca cuántos puntos valía cada gesto posible. El gradiente de política es la segunda.

Hay tres razones para preferir la política:

1. **Acciones continuas.** Una política puede devolver directamente los parámetros de la acción: la media y el ancho de una campana de la que se sortea la velocidad del motor. No hace falta buscar ningún máximo.
2. **Políticas al azar a propósito.** En piedra, papel o tijera, la mejor política es jugar al azar, un tercio cada una: cualquier política determinista pierde contra un rival que la descubre. Lo mismo pasa cuando el agente no ve todo el estado: si dos pasillos del almacén se ven iguales desde los sensores y en uno conviene doblar a la izquierda y en el otro a la derecha, sortear puede ser lo mejor que se puede hacer. Una política basada en valores, codiciosa, siempre elige lo mismo; una política con probabilidades puede quedarse al azar si eso conviene.
3. **A veces la política es más simple que los valores.** En CartPole, la regla «empuja hacia donde cae, contando el giro» cabe en una línea y aguanta 484 pasos de media; los valores Q de cada estado son una función mucho más complicada.

Y una cuarta, más práctica: cambiar un poco los parámetros de una política la cambia un poco. En DQN, una corrección pequeña de Q puede invertir el orden de dos acciones y cambiar de golpe lo que hace el agente.

*Diagrama: **Decidir con valores o con la política.** A la izquierda, un método basado en valores: la red da Q(s, ←) = 48,2 y Q(s, →) = 52,7, y el agente empuja a la derecha siempre que vea ese estado. En el centro, un método basado en la política: la red da probabilidades, 0,30 y 0,70, y el agente sortea; explora solo, sin ε. A la derecha, lo que solo la política permite: con una acción continua, como la fuerza de un motor, la red da la media μ(s) y el ancho de una campana, y la acción se sortea de ella.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-por-refuerzo/09-gradiente-de-politica.html#09-diagrama-1))

## La política como red que devuelve probabilidades

Para CartPole, la política es una red casi igual a la de DQN: cuatro entradas (posición, velocidad, ángulo y giro), una capa oculta de 32 neuronas y dos salidas. La diferencia está al final. Las dos salidas no son valores, sino **preferencias** (*logits*): números sin escala que la función **softmax** (*softmax*) convierte en probabilidades que suman 1. Si las preferencias son 0,4 y 1,25, las probabilidades quedan en 0,30 y 0,70. Se escribe $\pi(a \mid s; \theta)$: la probabilidad de la acción $a$ en el estado $s$, con los parámetros $\theta$ de la red.

Para actuar, el agente **sortea** la acción con esas probabilidades. Al principio, con pesos chicos al azar, las dos probabilidades rondan 0,5 y el agente es una moneda al aire: explora sin que nadie le diga ε. A medida que aprende, las probabilidades se inclinan hacia la acción que funciona. Y nada obliga a que lleguen a 0 o 1: si conviene seguir sorteando, la política puede quedarse en el medio.

Para acciones continuas, la red devuelve la **media** μ(s) y la **desviación estándar** σ(s) de una **distribución normal** (*Gaussian*), y la acción se sortea de ella: una velocidad de motor cerca de μ, con un margen de σ. Al aprender, μ se mueve hacia las velocidades que funcionaron y σ se achica a medida que el agente gana confianza.

## El teorema del gradiente de política

Aprender la política es ajustar $\theta$ para que el **retorno esperado** sea lo más alto posible. Se escribe $J(\theta)$: el retorno medio de los episodios que juega la política con esos parámetros. La idea es la de siempre en el aprendizaje automático: calcular el gradiente $\nabla J(\theta)$, la dirección en que hay que mover los parámetros para que $J$ suba, y dar un paso en esa dirección. Es **ascenso por gradiente** (*gradient ascent*): se sube, porque se busca un máximo.

El problema parece imposible. $J$ depende de qué estados visita el agente, y eso depende de la física del entorno: del péndulo, del piso resbaloso. Para derivar $J$ habría que derivar la física, que el agente no conoce. El **teorema del gradiente de política** (*policy gradient theorem*), publicado por Richard Sutton, David McAllester, Satinder Singh y Yishay Mansour en 1999, dice que no hace falta:

$$
\nabla J(\theta) = \mathbb{E}\left[ \sum_t G_t \, \nabla \log \pi(A_t \mid S_t; \theta) \right]
$$

Se lee así. Para cada paso de un episodio, $\nabla \log \pi(A_t \mid S_t; \theta)$ es la dirección en la que hay que mover los parámetros para que la acción que se tomó, $A_t$, se vuelva más probable en ese estado. Esa dirección se multiplica por $G_t$, el retorno que vino después: si fue alto, se empuja mucho; si fue bajo, poco. Y la esperanza $\mathbb{E}$ dice que el promedio de muchos episodios da el gradiente verdadero. En la fórmula no aparece la física del entorno: solo aparecen las probabilidades de la propia política, que el agente sí sabe derivar.

> **Imagínalo así.** Un cocinero ajusta una receta con lo que dicen los comensales. No sabe química de alimentos; solo sabe qué cambió en cada plato y qué nota le pusieron. Si un plato con más sal recibió una buena nota, la próxima vez agrega sal con más frecuencia. Promediando muchas cenas, sus ajustes apuntan hacia donde mejora la nota, aunque nunca entienda por qué la sal funciona.

¿Por qué el logaritmo? Porque $\nabla \log \pi = \nabla \pi / \pi$: el empuje se divide por la probabilidad que ya tenía la acción. Las acciones frecuentes aparecen muchas veces en los episodios y recibirían muchos empujones solo por ser frecuentes; dividir por su probabilidad compensa esa ventaja. Así, el promedio premia las acciones por lo buenas que son, no por lo seguido que se eligen. Para una salida softmax, la cuenta queda muy simple: el gradiente respecto de las preferencias es «uno en la acción tomada, menos las probabilidades». Es la misma cuenta que la entropía cruzada de un clasificador, con una diferencia: aquí la «etiqueta» es la acción que el agente eligió y cada ejemplo pesa según su retorno.

## REINFORCE: más probabilidad a lo que salió bien

El algoritmo más directo que sale del teorema se llama **REINFORCE**, publicado por Ronald Williams en 1992. Reemplaza la esperanza por un solo episodio, como hacía Monte Carlo en el capítulo 5:

1. **Juega** un episodio completo con la política actual, sorteando cada acción.
2. **Puntúa** cada paso con el retorno desde ahí: $G_t = R_{t+1} + \gamma G_{t+1}$, calculado de atrás hacia adelante.
3. **Empuja** los parámetros: $\theta \leftarrow \theta + \alpha \sum_t G_t \, \nabla \log \pi(A_t \mid S_t; \theta)$.
4. **Descarta** el episodio y vuelve a empezar.

La versión del libro de Sutton y Barto multiplica cada término por un factor $\gamma^t$ extra; casi todas las implementaciones lo omiten, y esta también.

*Diagrama: **REINFORCE, un episodio por vez.** Arriba, los cuatro pasos: jugar un episodio entero sorteando acciones (rosa), calcular el retorno desde cada paso (ámbar), subir la probabilidad de cada acción en proporción a su retorno (morado) y descartar el episodio, porque ya es de una política vieja (azul). Abajo, los retornos de un episodio de CartPole de 30 pasos con γ = 0,99: el primer paso recibe 26,0 y el último, 1.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-por-refuerzo/09-gradiente-de-politica.html#09-diagrama-2))

El ejemplo de abajo en el diagrama muestra el defecto de REINFORCE. En CartPole, cada paso vale +1, así que todos los retornos son positivos: **todas** las acciones de todos los episodios se vuelven más probables. Las de los episodios largos suben más que las de los cortos, y por eso, en promedio, el agente mejora. Pero cada episodio es una sola muestra muy ruidosa: un episodio largo pudo serlo por suerte, a pesar de una mala acción en el paso 3, y esa mala acción recibe un premio igual. Hacen falta muchos episodios para que el ruido se cancele.

El paso 4 también importa. La fórmula pide episodios jugados **con la política actual**: REINFORCE es *on-policy*. En cuanto los parámetros cambian, los episodios viejos ya no sirven, y no hay memoria de repetición como en DQN. Cada experiencia se usa una vez.

> **Laboratorio interactivo: REINFORCE en CartPole: las probabilidades de cada acción cambian episodio a episodio**
>
> El mapa de la izquierda muestra la probabilidad de empujar a la derecha para cada ángulo (horizontal) y cada velocidad de giro (vertical) del péndulo; los puntos ámbar son los estados del último episodio. Pulsa «Un episodio» unas cuantas veces y mira cómo el mapa se parte en dos colores. Después pulsa «Entrenar» y sigue la curva: ¿se queda arriba cuando llega a 500? Cambia de semilla y compara.
>
> Se usa en la página: https://aaramirez.github.io/aprendizaje-por-refuerzo/09-gradiente-de-politica.html#09-lab-1

En el laboratorio, con la semilla de referencia, REINFORCE pasa de 195 pasos de media hacia el episodio 71 y toca los 500 hacia el 176. Pero no se queda: hacia el episodio 250 vuelve a caer por debajo de 150 y pasa el resto del entrenamiento, hasta el episodio 600, subiendo y bajando entre 100 y 250. (Los detalles pueden cambiar un poco de un navegador a otro: con tanto ruido, una diferencia mínima en los decimales cambia la historia.) Ese ir y venir es la varianza de REINFORCE a la vista.

### Práctica (en la terminal): REINFORCE a mano con PyTorch

Vas a programar REINFORCE en unas 40 líneas con PyTorch, que calcula $\nabla \log \pi$ solo, y entrenarlo 500 episodios en `CartPole-v1`. Usa la carpeta `refuerzo` con el entorno activado y PyTorch instalado (capítulo 8).

1. Guarda este programa como `reinforce.py`:

```
"""REINFORCE a mano con PyTorch en CartPole-v1, con o sin linea base (una red que estima V(s))."""
import sys
import time
import gymnasium as gym
import torch
import torch.nn as nn

LINEA_BASE = "--base" in sys.argv
torch.manual_seed(42)
env = gym.make("CartPole-v1")
politica = nn.Sequential(nn.Linear(4, 32), nn.Tanh(), nn.Linear(32, 2))   # devuelve dos puntajes
valor = nn.Sequential(nn.Linear(4, 32), nn.Tanh(), nn.Linear(32, 1))      # el critico: estima V(s)
opt_pi = torch.optim.Adam(politica.parameters(), lr=0.01)
opt_v = torch.optim.Adam(valor.parameters(), lr=0.01)
gamma, largos, inicio = 0.99, [], time.time()

for episodio in range(1, 501):
    s, _ = env.reset(seed=episodio)
    estados, logp, recompensas = [], [], []
    while True:                                   # 1) juega un episodio completo con la politica
        x = torch.tensor(s, dtype=torch.float32)
        dist = torch.distributions.Categorical(logits=politica(x))
        a = dist.sample()
        s, r, terminado, truncado, _ = env.step(a.item())
        estados.append(x); logp.append(dist.log_prob(a)); recompensas.append(r)
        if terminado or truncado:
            break
    G, acc = [], 0.0                              # 2) el retorno desde cada paso: G_t = r + gamma * G_t+1
    for r in reversed(recompensas):
        acc = r + gamma * acc
        G.insert(0, acc)
    G = torch.tensor(G) / 100                     # escala fija para que los numeros sean chicos
    if LINEA_BASE:
        V = valor(torch.stack(estados)).squeeze(1)
        ventaja = G - V.detach()                  # 3) cuanto mejor de lo esperado salio cada accion
        opt_v.zero_grad(); ((V - G) ** 2).mean().backward(); opt_v.step()
    else:
        ventaja = G
    perdida = -(torch.stack(logp) * ventaja).mean()   # 4) sube log pi(a|s) en proporcion a la ventaja
    opt_pi.zero_grad(); perdida.backward(); opt_pi.step()
    largos.append(len(recompensas))
    if episodio % 50 == 0:
        print(f"Episodio {episodio:3d}: los ultimos 50 duran {sum(largos[-50:]) / 50:6.1f} pasos de media")

print(f"\n{'Con' if LINEA_BASE else 'Sin'} linea base: {time.time() - inicio:.0f} s; "
      f"episodios que llegaron al tope de 500: {sum(l == 500 for l in largos)}")
```

2. Córrelo primero sin línea base (tarda uno o dos minutos):

```
# Windows
python reinforce.py

# macOS y Linux
python3 reinforce.py
```

3. Fíjate en la línea de la pérdida: el signo menos convierte el ascenso por gradiente en el descenso que hacen los optimizadores de PyTorch.

**Qué observar:** con esta semilla, la política sin línea base sube a unos 50 pasos hacia el episodio 100 y después se derrumba: desde el episodio 200 dura unos 9 pasos, menos que al azar, y ningún episodio llega al tope. Como todas las recompensas son positivas, cada episodio empuja hacia arriba todas sus acciones; cuando la política se inclina por casualidad hacia un lado, lo repite, lo refuerza y termina empujando siempre igual. Es la varianza de REINFORCE en su forma más extrema: con otra semilla puede aprender bastante, como en el laboratorio. El programa ya trae la línea base: la vas a usar en la práctica de la sección siguiente. Con otra versión de PyTorch, los números cambian, pero no la forma.

## La línea base y la ventaja: reducir la varianza

El remedio para el ruido de REINFORCE es comparar. En lugar de empujar cada acción en proporción a su retorno, se la empuja en proporción a **cuánto mejor fue el retorno de lo que se esperaba**:

$$
\theta \leftarrow \theta + \alpha \sum_t \left[ G_t - b(S_t) \right] \nabla \log \pi(A_t \mid S_t; \theta)
$$

El número $b(S_t)$ es una **línea base** (*baseline*). Puede ser cualquier cosa que no dependa de la acción, y se puede demostrar que restarla no cambia la dirección del gradiente en promedio: solo reduce cuánto varía de un episodio a otro. Con una buena línea base, una acción que llevó a un retorno de 40 en un estado donde se esperaban 60 se vuelve **menos** probable, aunque 40 sea un número positivo.

> **Imagínalo así.** Un jefe de ventas reparte bonos. Si paga por las ventas totales, el vendedor de la zona más rica cobra siempre más, aunque haga su trabajo peor que los demás. Si paga por cuánto vendió cada uno por encima de lo esperable en su zona, premia el esfuerzo y no la suerte de la zona. Restar la línea base es pagar por el desempeño relativo.

La línea base más natural es el valor del estado, $V(S_t)$: el retorno que se espera desde ahí. Entonces el peso de cada acción es $G_t - V(S_t)$, una estimación de la **ventaja** (*advantage*) que ya apareció con la arquitectura *dueling* del capítulo 8: $A(s, a) = Q(s, a) - V(s)$, cuánto mejor es esa acción que el promedio de la política en ese estado. Como nadie conoce $V$, se aprende con una segunda red, que se ajusta para predecir $G_t$ con el error al cuadrado, como una regresión.

El efecto es grande. En el laboratorio siguiente, con cuatro semillas y 300 episodios, el promedio de los cuatro agentes con la red de valor como línea base pasa de 300 pasos antes del episodio 100; el de los cuatro sin línea base no llega a 200 hasta pasado el episodio 200, y cada agente sube y baja por su cuenta. En experimentos más largos, de 1.000 episodios y 8 semillas, la versión sin línea base promedia 291 pasos en los últimos 100 episodios, con agentes que suben y bajan; la versión con línea base, 498.

> **Laboratorio interactivo: Con y sin línea base: el mismo agente, la varianza de la curva de aprendizaje a la vista**
>
> Pulsa «Entrenar los ocho agentes». A la izquierda, cuatro agentes REINFORCE sin línea base; a la derecha, los mismos cuatro, con las mismas semillas, restando V(s). Compara cuánto se separan las líneas finas entre sí, cuánto saltan y qué tan pronto sube la línea gruesa. La lectura de abajo cuenta, además, cuántos de los últimos episodios llegaron al tope de 500.
>
> Cuatro agentes REINFORCE sin línea base y cuatro con línea base, con las mismas cuatro semillas. Cada línea fina es un agente; la gruesa, el promedio de los cuatro.
>
> Se usa en la página: https://aaramirez.github.io/aprendizaje-por-refuerzo/09-gradiente-de-politica.html#09-lab-2

### Práctica (en la terminal): REINFORCE con línea base

Vas a correr el mismo programa de la práctica anterior con la línea base encendida y comparar. Tarda bastante más, varios minutos, porque ahora los episodios duran hasta 500 pasos.

```
# Windows
python reinforce.py --base

# macOS y Linux
python3 reinforce.py --base
```

1. Compara la columna de la duración media, tramo por tramo, con la corrida sin línea base.
2. Compara la última línea: cuántos episodios llegaron al tope de 500.

**Qué observar:** con la misma semilla, la versión con línea base pasa de 42 pasos de media en los primeros 50 episodios a 260 hacia el episodio 100, a 496 hacia el 200, y desde el 450 dura siempre 500: 356 de los 500 episodios llegan al tope, frente a ninguno sin línea base. La red `valor` es la línea base: aprende a predecir el retorno desde cada estado, y `ventaja = G - V.detach()` es la ventaja. El `detach()` evita que el gradiente de la política se meta en la red de valor: cada red aprende con su propia pérdida.

## Actor-crítico: una red que actúa y otra que evalúa

La línea base resolvió la mitad del problema. Queda la otra mitad: REINFORCE sigue esperando el **final** del episodio para saber $G_t$, igual que Monte Carlo, y $G_t$ sigue siendo una sola muestra ruidosa de todo lo que pasó después. El capítulo 6 ya mostró la salida: en lugar del retorno completo, usar la recompensa inmediata más el valor estimado del estado siguiente. Con eso, la ventaja se estima con el **error TD**:

$$
\delta = R + \gamma V(S') - V(S)
$$

Si $\delta$ es positivo, la acción salió mejor de lo que el crítico esperaba; si es negativo, peor. Esa es la arquitectura **actor-crítico** (*actor-critic*). El **actor** (*actor*) es la red de la política: elige las acciones y sube o baja sus probabilidades según el signo y el tamaño de δ. El **crítico** (*critic*) es la red de valor: estima $V(s)$ y aprende con el mismo error δ, como TD(0). Ya no hay que esperar al final del episodio: se puede aprender en cada paso.

*Diagrama: **Actor-crítico.** Arriba, el entorno (gris). Abajo a la izquierda, el actor (morado): la red de la política, que elige la acción. Abajo a la derecha, el crítico (azul): la red de valor. El entorno devuelve la recompensa y el estado siguiente (ámbar), el crítico calcula el error TD δ, y δ hace dos cosas: le dice al actor si la acción salió mejor o peor de lo esperado y corrige la estimación del propio crítico (línea punteada).* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-por-refuerzo/09-gradiente-de-politica.html#09-diagrama-3))

A cambio de menos ruido, el crítico agrega **sesgo** (*bias*): si $V$ está mal estimado, δ también. Es el mismo trato entre sesgo y varianza que separaba Monte Carlo de TD en el capítulo 6, y se puede ajustar igual, mirando más de un paso adelante: con $n$ pasos de recompensas reales antes de usar $V$, hay menos sesgo y algo más de ruido.

La idea es vieja. El artículo de Barto, Sutton y Anderson de 1983, el mismo que presentó el péndulo sobre el carro, lo resolvía con dos elementos que aprendían juntos: uno que elegía la fuerza y otro que, a partir de la señal de fracaso, aprendía a predecir cuándo el péndulo iba a caer. Era un actor-crítico, treinta años antes de las redes profundas.

## A2C y A3C

En 2016, el mismo grupo de DeepMind que había creado DQN publicó «Asynchronous Methods for Deep Reinforcement Learning», con un algoritmo llamado **A3C** (*Asynchronous Advantage Actor-Critic*, actor-crítico de ventaja asíncrono). En lugar de una memoria de repetición para romper la correlación entre experiencias, lanza **varios agentes en paralelo**, cada uno con su propia copia del entorno. Cada uno juega unos pocos pasos, calcula su gradiente con la ventaja de $n$ pasos y lo manda a una red compartida, **cuando termina**, sin esperar a los demás. Como cada copia está en un momento distinto de su partida, el conjunto de gradientes mezcla situaciones distintas, que es lo mismo que lograba la memoria de DQN. A3C superó a los mejores métodos de entonces en Atari, DQN incluido, entrenando la mitad del tiempo en un solo procesador de varios núcleos, sin GPU.

Poco después, investigadores de OpenAI mostraron que la parte asíncrona no era la importante. La versión **sincrónica**, **A2C** (*Advantage Actor-Critic*), avanza todos los entornos al mismo ritmo, junta sus pasos en un solo lote y hace una sola actualización. Rinde igual o mejor y aprovecha mejor una GPU, porque procesa todo el lote de una vez. Es la versión que traen hoy las bibliotecas, Stable-Baselines3 incluida.

*Diagrama: **A3C frente a A2C.** A la izquierda, A3C: cuatro trabajadores, cada uno con su entorno en un paso distinto, mandan sus gradientes a la red compartida a destiempo (flechas azules por separado). A la derecha, A2C: los cuatro entornos avanzan juntos, en el mismo paso, y sus experiencias forman un solo lote para una sola actualización. Abajo, la idea común: varias copias del entorno dan experiencias variadas, como la memoria de repetición de DQN.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-por-refuerzo/09-gradiente-de-politica.html#09-diagrama-4))

Los dos agregan a la pérdida un **bono de entropía** (*entropy bonus*): un pequeño premio por mantener las probabilidades repartidas, que evita que la política se vuelva segura de una acción antes de tiempo y deje de explorar. Es el equivalente del ε de DQN para una política que sortea.

### Práctica (en la terminal): A2C con ocho copias de CartPole

Vas a entrenar A2C con Stable-Baselines3, con ocho copias del entorno en paralelo, y a medir la política cada 40.000 pasos. Usa la carpeta `refuerzo` con el entorno activado.

1. Guarda este programa como `a2c_cartpole.py`:

```
"""A2C (actor-critico) en CartPole-v1 con Stable-Baselines3: 8 copias del entorno en paralelo."""
import time
import gymnasium as gym
from stable_baselines3 import A2C
from stable_baselines3.common.env_util import make_vec_env
from stable_baselines3.common.evaluation import evaluate_policy

envs = make_vec_env("CartPole-v1", n_envs=8, seed=42)
modelo = A2C("MlpPolicy", envs, ent_coef=0.0, seed=42, verbose=0)
print(modelo.policy)        # dos cabezas sobre la misma entrada: action_net (actor) y value_net (critico)

inicio = time.time()
for tramo in range(1, 6):
    modelo.learn(total_timesteps=40_000, reset_num_timesteps=False)
    media, _ = evaluate_policy(modelo, gym.make("CartPole-v1"), n_eval_episodes=10, deterministic=True)
    print(f"{tramo * 40_000:7,d} pasos ({time.time() - inicio:4.0f} s): la politica aguanta {media:5.1f} pasos sin explorar")
```

2. Córrelo (unos minutos):

```
# Windows
python a2c_cartpole.py

# macOS y Linux
python3 a2c_cartpole.py
```

3. En la red que imprime, busca `action_net` y `value_net`: el actor y el crítico.

**Qué observar:** en la corrida de prueba, a los 40.000 pasos la política ya aguantaba 393 pasos sin explorar; a los 80.000 se había caído a 84 (una actualización mala la arruinó, aunque ya funcionaba), y desde los 120.000 aguanta siempre los 500. Esa caída a mitad de camino es justamente lo que el capítulo 10 aprende a evitar. Con `deterministic=True`, la prueba toma siempre la acción más probable en lugar de sortear: así se usa una política aprendida cuando ya no hace falta explorar. Con otra versión de SB3 o PyTorch, las cifras de cada tramo pueden variar.

Actor-crítico es la base de casi todo el refuerzo profundo moderno. Su punto débil es el tamaño del paso: un gradiente demasiado grande puede arruinar una política que ya funcionaba, y REINFORCE y A2C no tienen ninguna protección contra eso. El capítulo 10 presenta PPO, que pone ese freno.

> **Un caso real.** AlphaGo, el programa de DeepMind que en 2016 le ganó 4 a 1 al campeón Lee Sedol, usaba un gradiente de política. Primero se entrenó una red de política de forma supervisada, para imitar las jugadas de partidas humanas: acertaba la jugada de un experto el 57 % de las veces. Después, esa red jugó millones de partidas contra versiones anteriores de sí misma y se ajustó con REINFORCE, con recompensa +1 al ganar y −1 al perder. La red ajustada por refuerzo le ganaba a la red supervisada en el 80 % de las partidas. Era la misma regla de este capítulo, «más probabilidad a lo que salió bien», aplicada a un juego con más posiciones que átomos tiene el universo.

> **En la práctica.** **Una política que sortea, en el piso.** Teodoro desconfió en cuanto escuchó que la política «sortea» las acciones. «No quiero un robot que tire una moneda cerca de la rampa». Noemí le mostró la última práctica: durante el entrenamiento la política sortea para explorar, pero en la prueba se usa `deterministic=True` y el robot toma siempre la acción más probable; con acciones continuas, la media μ. Ulises se quedó con otra cosa: A2C con ocho copias del entorno aprovecha los ocho núcleos de su servidor de simulación, y no necesita una memoria de un millón de transiciones. Yolanda pidió que, antes de llevar nada al piso, alguien le explique qué pasa si una actualización mala arruina un robot que ya funcionaba. Noemí le dijo que ese es exactamente el problema que resuelve PPO.

## La idea clave

Los métodos de gradiente de política aprenden la política directamente: una red que devuelve probabilidades (o la media y el ancho de una campana, para acciones continuas), sin tabla de valores para decidir. El teorema del gradiente de política dice cómo mejorarla sin conocer la física del entorno: subir $\log \pi(a \mid s)$ en proporción a lo bien que salió. REINFORCE lo hace con el retorno de episodios completos y es muy ruidoso. Restar una **línea base**, el valor esperado del estado, convierte el retorno en una **ventaja** y reduce mucho la varianza. Actor-crítico reemplaza el retorno completo por el error TD de un crítico que aprende $V$, y A2C y A3C lo escalan con varias copias del entorno en paralelo. Subir la probabilidad de las acciones que resultaron mejores de lo esperado: la ventaja.

## Pruébate

### Pruébate

- **Da dos razones para aprender la política directamente en lugar de los valores Q.**
  Respuesta: Las acciones continuas (no hace falta buscar el máximo entre infinitas acciones: la red da la media y el ancho de una campana) y las políticas al azar a propósito (cuando lo mejor es sortear, como en piedra, papel o tijera o con estados que se ven iguales).
- **¿Qué tiene de especial el teorema del gradiente de política?**
  Respuesta: Que el gradiente del retorno esperado se puede calcular sin derivar la física del entorno: solo hacen falta el retorno de cada paso y el gradiente del logaritmo de la probabilidad de la acción tomada, que el agente sabe calcular.
- **En CartPole todas las recompensas son +1. ¿Qué hace REINFORCE sin línea base con las acciones de un episodio corto?**
  Respuesta: Las vuelve más probables igual, porque todos los retornos son positivos; solo que menos que las de un episodio largo. Por eso aprende despacio y con mucho ruido.
- **¿Por qué restar una línea base no cambia lo que aprende el agente en promedio?**
  Respuesta: Porque la línea base no depende de la acción: en promedio, lo que se resta se cancela entre las acciones. Solo reduce cuánto varía el gradiente de un episodio a otro.
- **¿Qué hacen el actor y el crítico en un actor-crítico?**
  Respuesta: El actor es la política: elige las acciones y ajusta sus probabilidades. El crítico estima V(s) y calcula el error TD δ = R + γV(S′) − V(S), que le dice al actor si la acción salió mejor o peor de lo esperado.
- **¿En qué se diferencian A3C y A2C?**
  Respuesta: En A3C varios trabajadores mandan sus gradientes a la red compartida cada uno cuando termina, a destiempo. En A2C todos los entornos avanzan juntos y sus pasos forman un solo lote para una sola actualización. Rinden parecido y A2C aprovecha mejor una GPU.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Por qué la regla de REINFORCE del libro de Sutton y Barto lleva un factor γ elevado a t y casi ninguna implementación lo usa?
   Pista: busca «policy gradient discount factor gamma^t bias Thomas 2014».
2. ¿Qué es el truco de la razón de verosimilitud (*likelihood ratio*) y en qué áreas de la estadística y la simulación se usaba antes de REINFORCE?
   Pista: busca «likelihood ratio gradient estimation score function Glynn».
3. ¿Cómo funciona DDPG y cómo usa un crítico Q para entrenar una política determinista con acciones continuas?
   Pista: busca «Deep Deterministic Policy Gradient Lillicrap 2015».
4. ¿Qué es el gradiente natural de la política y por qué la «distancia» entre dos políticas no se mide bien con la distancia entre sus parámetros?
   Pista: busca «natural policy gradient Kakade 2001 Fisher information».
5. ¿Qué relación propone la neurociencia entre la arquitectura actor-crítico y el estriado del cerebro?
   Pista: busca «actor-critic basal ganglia dorsal ventral striatum».

## Para saber más

### Para saber más

- [Simple statistical gradient-following algorithms for connectionist reinforcement learning](https://link.springer.com/article/10.1007/BF00992696) · el artículo de REINFORCE de Ronald Williams (1992), en inglés
- [Policy Gradient Methods for Reinforcement Learning with Function Approximation](https://papers.nips.cc/paper/1999/hash/464d828b85b0bed98e80ade0a5c43b0f-Abstract.html) · el teorema del gradiente de política (1999), en inglés
- [Asynchronous Methods for Deep Reinforcement Learning](https://arxiv.org/abs/1602.01783) · el artículo de A3C (2016), en inglés
- [Spinning Up: Intro to Policy Optimization](https://spinningup.openai.com/en/latest/spinningup/rl_intro3.html) · la deducción paso a paso del gradiente de política, de OpenAI, en inglés
