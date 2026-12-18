---
titulo: "PPO: pasos de política seguros"
curso: "Aprendizaje por refuerzo"
posicion: "Capítulo 10 de 12"
url: https://aaramirez.github.io/aprendizaje-por-refuerzo/10-ppo.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# PPO: pasos de política seguros

*Un gradiente de política puede arruinar en una sola actualización una política que ya funcionaba, y en refuerzo eso puede no tener vuelta. Este capítulo cuenta cómo TRPO y después PPO le pusieron un freno a cada paso, por qué PPO se volvió el algoritmo por defecto y qué otros métodos conviene conocer.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/aprendizaje-por-refuerzo/10-ppo.html.

## El problema: un paso demasiado grande y la política colapsa

Yolanda Pinto había dejado una pregunta pendiente al final de la reunión anterior: qué pasa si una actualización mala arruina un robot que ya funcionaba. Ulises Robles llegó con la respuesta en una gráfica. En el simulador había entrenado un **actor-crítico** (*actor-critic*) en CartPole con actualizaciones grandes, para que aprendiera rápido. La curva subía hasta el tope de 500 pasos y de pronto se desplomaba: en pocas iteraciones el péndulo caía a los 10 pasos, peor que un agente que empuja al azar, y tardaba mucho en volver a levantarse. «Si eso pasa con un robot en el piso», dijo Teodoro Vidal, «lo quiero saber antes».

Noemí Ferrer reconoció el problema. Todos los métodos de **gradiente de política** (*policy gradient*) del capítulo 9 dan un paso en la dirección que mejora la política, pero no dicen **cuánto** caminar. El gradiente es una aproximación local: dice hacia dónde sube el terreno justo donde estás parado, no qué hay diez metros más allá. Con un paso chico, la aproximación vale; con uno grande, puedes terminar en cualquier parte.

> **Imagínalo así.** Imagina que bajas un cerro en la niebla y solo ves el suelo bajo tus pies. Si das pasos cortos, cada paso corrige al anterior. Si das un salto largo porque «parece que baja», puedes caer por un barranco que no veías. Y en refuerzo hay algo peor: una vez abajo, solo ves el fondo del barranco, porque la niebla te muestra únicamente el lugar donde estás.

Ese «algo peor» es lo que distingue al refuerzo del aprendizaje supervisado. En un problema supervisado, los datos son fijos: si un paso se pasa de largo, la pérdida sube, y el paso siguiente, calculado sobre los mismos datos, la vuelve a bajar. En refuerzo, **la política genera sus propios datos**. Si una actualización empeora la política, los episodios siguientes los juega la política peor: el péndulo cae en 10 pasos y el agente solo ve estados de un péndulo cayendo. Si además la política se volvió casi determinista hacia la acción equivocada, deja de explorar, y no hay ningún episodio bueno del que aprender a volver.

*Diagrama: **Por qué un paso grande es más peligroso en refuerzo.** A la izquierda, el aprendizaje supervisado: los datos no cambian, y si un paso se pasa del fondo de la pérdida (flecha roja), los siguientes vuelven (flechas moradas). A la derecha, el refuerzo: la política juega, genera datos nuevos y aprende de ellos. La curva es la del agente sin freno del primer laboratorio: llega al tope de 500 pasos y cae a 9.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-por-refuerzo/10-ppo.html#10-diagrama-1))

Hay una razón más, técnica. El tamaño del paso se mide en los **parámetros** de la red, pero lo que importa es cuánto cambia el **comportamiento**. Un mismo cambio de pesos puede mover casi nada la probabilidad de una acción en un estado y mucho en otro. Para controlar el riesgo hay que medir la distancia entre la política vieja y la nueva en el lugar correcto: en lo que hacen.

## Regiones de confianza: TRPO

La forma natural de medir cuánto cambió una política es comparar sus probabilidades. Para eso se usa la **divergencia de Kullback-Leibler** (*Kullback-Leibler divergence*, KL), una medida de cuánto difieren dos distribuciones de probabilidad: vale 0 si son iguales y crece a medida que se separan. Si en un estado la política vieja empujaba a la derecha con probabilidad 0,70 y la nueva lo hace con 0,80, la KL entre las dos es 0,028: un cambio chico. Si la nueva salta a 0,95, la KL es 0,32, más de diez veces mayor.

En 2015, John Schulman y sus colegas de la Universidad de California en Berkeley publicaron **TRPO** (*Trust Region Policy Optimization*, optimización de políticas por región de confianza). La idea es un viejo recurso de la optimización numérica, la **región de confianza** (*trust region*): no confíes en tu aproximación del terreno más allá de cierto radio alrededor de donde estás, y busca la mejor mejora **dentro** de ese radio. En TRPO, el radio se mide con la KL: se busca la política que más mejora el objetivo con la condición de que la KL media con la política vieja no pase de un límite δ, típicamente 0,01.

> **Imagínalo así.** Es como pasear a un perro con correa. El perro puede ir hacia donde huele algo bueno, pero la correa no lo deja alejarse más de dos metros de ti. Paso a paso igual llega lejos, y nunca termina en medio de la calle.

TRPO trajo otra pieza que PPO heredó: el **objetivo sustituto** (*surrogate objective*). Para saber si una política nueva es mejor, lo ideal sería jugar episodios con ella, pero eso es caro. El truco es reutilizar los episodios que jugó la política vieja, pesando cada acción por el **cociente de probabilidades** (*probability ratio*):

$$
\rho(\theta) = \frac{\pi_\theta(a \mid s)}{\pi_{\text{vieja}}(a \mid s)}
$$

Si la política nueva elige esa acción con más probabilidad que la vieja, ρ es mayor que 1; si con menos, menor. El objetivo sustituto es el promedio de $\rho \cdot A$ sobre los pasos jugados, con $A$ la **ventaja** (*advantage*) del capítulo 9: subirlo es volver más probables las acciones con ventaja positiva y menos las de ventaja negativa. A este recurso de corregir con un cociente las muestras de una distribución para estimar otra se le llama **muestreo por importancia** (*importance sampling*). Solo es confiable si las dos políticas se parecen; por eso necesita la correa.

TRPO funcionó muy bien, sobre todo en robots simulados que caminan. Pero es complicado: para respetar el límite de KL usa una aproximación de segundo orden, el método del gradiente conjugado y una búsqueda en línea que achica el paso hasta cumplir la condición. Es difícil de programar, más lento por iteración y no se lleva bien con redes que comparten capas entre el actor y el crítico.

## PPO (2017): recortar el cociente de probabilidades

En julio de 2017, el mismo Schulman, ya en OpenAI, publicó con Filip Wolski, Prafulla Dhariwal, Alec Radford y Oleg Klimov **PPO** (*Proximal Policy Optimization*, optimización proximal de políticas). La pregunta era si se podía obtener la estabilidad de TRPO con un método de primer orden, el mismo descenso por gradiente de siempre. La respuesta fue un cambio de una línea en el objetivo: en lugar de imponer un límite de KL, **recortar el cociente**.

$$
L^{\text{CLIP}}(\theta) = \mathbb{E}\left[\min\left(\rho \, A,\ \operatorname{recorte}(\rho,\ 1-\varepsilon,\ 1+\varepsilon)\, A\right)\right]
$$

Se lee por casos, con el **rango de recorte** ε (*clip range*) en su valor habitual de 0,2:

- **Ventaja positiva.** La acción salió mejor de lo esperado y conviene volverla más probable. El objetivo crece con ρ, pero solo hasta 1,2. Si la acción ya es un 20 % más probable que en la política vieja, subirla más no suma nada: el término recortado manda, su gradiente es cero y esa muestra deja de empujar.
- **Ventaja negativa.** La acción salió peor de lo esperado y conviene volverla menos probable. El objetivo mejora al bajar ρ, pero solo hasta 0,8.
- **El mínimo.** Si un cambio va en la dirección mala (una acción con ventaja negativa que se volvió **más** probable), el mínimo elige el término sin recortar y el castigo es completo. PPO frena las mejoras, nunca los errores: es pesimista a propósito.

Con números: una acción tenía probabilidad 0,50 y ventaja +1. Si la nueva política la sube a 0,55, ρ = 1,1 y la muestra aporta 1,1. Si la sube a 0,70, ρ = 1,4, pero el recorte lo deja en 1,2: lo que pasa de 0,60 no se premia, y el optimizador no tiene motivo para seguir empujando esa acción con esos datos.

*Diagrama: **El objetivo recortado.** Cada gráfica muestra lo que aporta una muestra según el cociente ρ entre su probabilidad nueva y la vieja, con ε = 0,2 (la franja morada va de 0,8 a 1,2). A la izquierda, con ventaja positiva: la línea sube hasta ρ = 1,2 y después queda plana; sin recorte (punteada) seguiría subiendo. A la derecha, con ventaja negativa: la línea queda plana por debajo de 0,8, pero si la acción mala se vuelve más probable, el castigo no se recorta.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-por-refuerzo/10-ppo.html#10-diagrama-2))

El recorte permite algo que REINFORCE y A2C no se atreven a hacer: **usar los mismos datos varias veces**. Una iteración de PPO juega un lote de pasos, calcula las ventajas y después hace varias **épocas** (*epochs*) de descenso por gradiente sobre ese lote, en **minilotes** (*minibatches*). Sin freno, repetir los mismos datos empuja la política cada vez más lejos en la misma dirección; con el recorte, las muestras que ya cambiaron lo suficiente dejan de empujar solas. El objetivo completo suma además el error del crítico, como en A2C, y un pequeño **bono de entropía** (*entropy bonus*) para que la política no deje de explorar demasiado pronto.

*Diagrama: **Una iteración de PPO.** Arriba, los cuatro pasos: jugar N pasos con la política actual, en varias copias del entorno (rosa); puntuar cada paso con una ventaja (ámbar); hacer K épocas de minilotes con el objetivo recortado (morado), y avanzar: la política nueva pasa a ser la vieja y los datos se descartan (azul). Abajo, el detalle del paso ②, que explica la sección siguiente.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-por-refuerzo/10-ppo.html#10-diagrama-3))

El artículo propone también una segunda versión, que en lugar de recortar resta del objetivo una **penalización KL** con un peso que se ajusta solo: si la política se alejó demasiado, el peso sube; si se movió poco, baja. En sus experimentos rindió algo peor que el recorte y casi nadie la usa para robots. Pero la idea de penalizar la KL va a volver en el capítulo 11, en el ajuste de los modelos de lenguaje.

> **Laboratorio interactivo: Mueve el rango de recorte de PPO y mira cuándo la política mejora estable y cuándo se derrumba**
>
> Dos agentes con la misma semilla aprenden CartPole a la vez, con actualizaciones agresivas: diez épocas por lote y una tasa de aprendizaje alta. El de la izquierda usa el recorte; el otro, no. Pulsa «Entrenar» y compara las dos curvas y, sobre todo, la KL de la derecha: cuánto se mueve la política en cada actualización. Después prueba ε = 1 y ε = 0,05, y el tamaño «moderado».
>
> Dos agentes con la misma semilla y la misma red aprenden CartPole a la vez. Cada iteración juega 512 pasos y después actualiza la política con esos pasos. La única diferencia: el de la izquierda recorta el cociente de probabilidades; el otro no tiene freno.
>
> Se usa en la página: https://aaramirez.github.io/aprendizaje-por-refuerzo/10-ppo.html#10-lab-1

En nuestra prueba con la semilla de referencia, el agente sin recorte llega primero: toca los 500 pasos en la iteración 7. Pero en las once iteraciones siguientes se derrumba hasta 10 pasos y tarda otras quince en recuperarse. El agente con recorte llega a 500 en la iteración 11 y no vuelve a bajar en las 100. La diferencia está en la KL: con recorte, cada actualización mueve la política 0,013 en promedio; sin recorte, 4,4, más de 300 veces más. Con ε = 1 el freno casi no actúa, y el agente sube y cae durante todo el entrenamiento. Con ε = 0,05 aprende sin sobresaltos, pero más despacio: tarda 22 iteraciones en llegar a 500. Con el tamaño moderado, el agente sin recorte también aprende, aunque oscila entre unos 50 y 500 pasos. Las cifras exactas cambian con la semilla y hasta con el navegador, porque una diferencia mínima en un redondeo se amplifica a lo largo del entrenamiento; la forma de las curvas, no.

### Práctica (en la terminal): PPO en CartPole, con y sin recorte

Vas a entrenar PPO con Stable-Baselines3 en `CartPole-v1` y a leer, después de cada tramo, dos números que mide la biblioteca: la KL aproximada y la fracción de muestras recortadas. Entra a `refuerzo` y activa el entorno; necesitas PyTorch y Stable-Baselines3 (capítulo 8).

1. Guarda este programa como `ppo_cartpole.py`:

```
"""PPO en CartPole-v1 con Stable-Baselines3: 8 copias del entorno; prueba la politica cada 20.000 pasos, hasta 60.000.
Uso: python ppo_cartpole.py            (recorte 0.2, el valor por defecto)
     python ppo_cartpole.py 100        (recorte 100: en la practica, sin recorte)"""
import sys
import time
import gymnasium as gym
from stable_baselines3 import PPO
from stable_baselines3.common.env_util import make_vec_env
from stable_baselines3.common.evaluation import evaluate_policy
from stable_baselines3.common.monitor import Monitor

recorte = float(sys.argv[1]) if len(sys.argv) > 1 else 0.2
envs = make_vec_env("CartPole-v1", n_envs=8, seed=42)
modelo = PPO("MlpPolicy", envs, n_steps=32, batch_size=256, n_epochs=20, learning_rate=0.001,
             gamma=0.98, gae_lambda=0.8, clip_range=recorte, ent_coef=0.0, seed=42, verbose=0)

inicio = time.time()
for tramo in range(1, 4):
    modelo.learn(total_timesteps=20_000, reset_num_timesteps=False)
    media, _ = evaluate_policy(modelo, Monitor(gym.make("CartPole-v1")), n_eval_episodes=10, deterministic=True)
    m = modelo.logger.name_to_value             # lo que midio la ultima actualizacion
    print(f"{tramo * 20_000:7,d} pasos ({time.time() - inicio:3.0f} s): aguanta {media:5.1f} pasos | "
          f"KL aprox. {m['train/approx_kl']:.4f} | muestras recortadas {m['train/clip_fraction']:.0%}")

if recorte == 0.2:
    modelo.save("ppo_cartpole")                 # lo usa la practica del capitulo 12
```

2. Córrelo con el recorte por defecto y después con un recorte de 100, que en la práctica es no recortar:

```
# Windows
python ppo_cartpole.py
python ppo_cartpole.py 100

# macOS y Linux
python3 ppo_cartpole.py
python3 ppo_cartpole.py 100
```

3. Compara las tres líneas de cada corrida. Los hiperparámetros son los que publica la colección RL Zoo para CartPole: 20 épocas sobre cada lote, muy agresivo a propósito.

**Qué observar:** con recorte 0,2, la política aguanta los 500 pasos desde el primer tramo de 20.000, con una KL de 0,007 a 0,001 y entre el 4 y el 10 % de las muestras recortadas. Con recorte 100, aguanta 9,2 pasos y se queda ahí: la KL marca 0,0000 porque la política ya es determinista y no cambia, y ninguna muestra se recorta. Es el colapso del laboratorio, con una biblioteca profesional. En el equipo de prueba, ocupado con otras tareas, cada corrida tardó unos 6 minutos; en un portátil desocupado debería tardar menos. Con otra versión de SB3 o PyTorch, las cifras exactas pueden cambiar. La corrida con el recorte por defecto guarda la política en `ppo_cartpole.zip`: no lo borres, lo usa el capítulo 12.

## La ventaja generalizada (GAE)

PPO necesita una ventaja para cada paso, y hay varias formas de estimarla. El capítulo 9 mostró las dos puntas. Con el retorno completo, $G_t - V(S_t)$, no hay sesgo pero hay mucho ruido, porque $G_t$ suma el azar de todo el resto del episodio. Con el error TD de un paso, $\delta_t = R_{t+1} + \gamma V(S_{t+1}) - V(S_t)$, hay poco ruido pero sesgo, porque se confía en un crítico que puede estar equivocado. En el medio están las ventajas de $n$ pasos: $n$ recompensas reales y después la estimación del crítico.

En 2015, Schulman, Philipp Moritz, Sergey Levine, Michael Jordan y Pieter Abbeel propusieron no elegir: la **estimación de ventaja generalizada** (*Generalized Advantage Estimation*, GAE) promedia todas las ventajas de $n$ pasos con pesos que caen como $\lambda^{n-1}$. La cuenta queda sorprendentemente simple:

$$
\hat{A}_t = \delta_t + (\gamma\lambda)\,\delta_{t+1} + (\gamma\lambda)^2\,\delta_{t+2} + \dots
$$

la suma de los errores TD que vienen, cada uno descontado por γλ. Con λ = 0 es el error TD de un paso; con λ = 1, el retorno completo menos $V$, como Monte Carlo. El valor habitual, λ = 0,95, queda cerca de Monte Carlo pero con algo del alivio de TD. Es la misma idea de las trazas de elegibilidad y TD(λ) del capítulo 6, aplicada a la ventaja.

> **Imagínalo así.** Para juzgar una jugada de fútbol puedes mirar solo el pase siguiente (rápido, pero te pierdes si terminó en gol) o el partido entero (completo, pero mezclado con todo lo que pasó después). Un buen comentarista mira lo que siguió a la jugada dando cada vez menos peso a lo más lejano. Eso es λ.

Con números: si los tres errores TD que siguen a un paso son +1,0, −0,5 y +0,8, con γ = 0,99 y λ = 0,95 (γλ = 0,9405), la ventaja es $1{,}0 + 0{,}9405 \cdot (-0{,}5) + 0{,}9405^2 \cdot 0{,}8 = 1{,}24$. Se calcula de atrás hacia adelante, igual que el retorno: $\hat{A}_t = \delta_t + \gamma\lambda\,\hat{A}_{t+1}$, cortando la suma al final de cada episodio. El diagrama de la sección anterior muestra los pesos que reciben los retornos de 1 a 7 pasos con cada λ.

## Entornos continuos: caminar, saltar, manipular

El terreno donde TRPO y PPO se hicieron fuertes fue el control continuo: robots simulados que deben aprender a caminar moviendo cada articulación. Para eso se usa **MuJoCo** (*Multi-Joint dynamics with Contact*, dinámica de varias articulaciones con contacto), un motor de física pensado para robótica que calcula cómo se mueven cuerpos unidos por articulaciones cuando chocan con el piso. Nació en la Universidad de Washington, lo compró DeepMind en 2021 y desde 2022 es libre y gratuito. Gymnasium trae, con un paquete aparte, los entornos clásicos: Hopper (una pata que salta), Walker2d (un caminante de dos patas), HalfCheetah (medio guepardo que corre), Ant (una hormiga de cuatro patas) y Humanoid, una figura humana con 17 articulaciones.

En esos entornos la acción es un vector de fuerzas o torques, uno por articulación, y la política es la campana del capítulo 9: la red da la media de cada torque y la acción se sortea alrededor de ella. El artículo de PPO comparó los métodos en siete de estos robots con un millón de pasos cada uno, unas horas de cálculo en 2017. Ese mismo año, DeepMind mostró figuras simuladas que aprendían a correr, saltar obstáculos y agacharse con una versión distribuida de PPO, solo con una recompensa por avanzar.

> **Laboratorio interactivo: Un caminante simulado aprende a avanzar: compara la política a las 10, 100 y 1000 iteraciones**
>
> Este caminante es mucho más simple que los de MuJoCo: un cuerpo con una pata de dos articulaciones que se mueven por pasos fijos, para que entrene en el navegador. Pulsa «Entrenar 1.000 iteraciones» y mira la curva. Cuando termine, pulsa «Ver la carrera»: las tres copias guardadas de la política corren a la vez desde la misma postura.
>
> El caminante tiene un cuerpo apoyado en el piso y una pata con cadera y rodilla. En cada paso elige una de cuatro acciones: subir o bajar la cadera, estirar o doblar la rodilla. Gana lo que avanza. Cada iteración de PPO juega un episodio de 100 pasos y actualiza la política; se guarda una copia de la política a las 10, a las 100 y a las 1.000 iteraciones.
>
> Se usa en la página: https://aaramirez.github.io/aprendizaje-por-refuerzo/10-ppo.html#10-lab-2

Al azar, el caminante avanza unos 6 centímetros en 100 pasos: mueve la pata sin orden. Con la semilla de referencia, la política a las 10 iteraciones avanza 0,37 m, apenas un empujón. A las 100 iteraciones ya encontró un ciclo, levantar la pata, estirarla, apoyarla y tirar del cuerpo, y avanza 4,62 m. A las 1.000, el ciclo se pulió y avanza 5,90 m, lo máximo que permite este caminante: es lo que da la iteración de valor del capítulo 4 cuando conoce las reglas. PPO no las conoce; solo recibe lo que avanzó en cada paso.

### Práctica (en la terminal): PPO con una acción continua: el péndulo que se levanta

Vas a entrenar PPO en `Pendulum-v1`, un entorno de Gymnasium con una acción continua: el torque de un motor, entre −2 y 2, que debe levantar un péndulo colgado y sostenerlo arriba. La recompensa castiga en cada paso el ángulo, la velocidad y el torque usado, así que lo mejor posible ronda 0; un episodio dura 200 pasos. Usa la misma carpeta y el mismo entorno.

1. Guarda este programa como `ppo_pendulo.py`:

```
"""PPO con una accion continua: Pendulum-v1 (levantar un pendulo y sostenerlo arriba con un motor de torque).
La politica es una campana: la red da la media del torque y la politica sortea alrededor de ella."""
import time
import gymnasium as gym
from stable_baselines3 import PPO
from stable_baselines3.common.env_util import make_vec_env
from stable_baselines3.common.evaluation import evaluate_policy
from stable_baselines3.common.monitor import Monitor

env = Monitor(gym.make("Pendulum-v1"))
print("Accion:", env.action_space, "| observacion:", env.observation_space.shape)
envs = make_vec_env("Pendulum-v1", n_envs=4, seed=42)
modelo = PPO("MlpPolicy", envs, n_steps=1024, n_epochs=10, learning_rate=0.001, gamma=0.9, gae_lambda=0.95,
             clip_range=0.2, use_sde=True, sde_sample_freq=4, seed=42, verbose=0)

media, _ = evaluate_policy(modelo, env, n_eval_episodes=10)
print(f"      0 pasos: recompensa por episodio {media:7.1f} (sin entrenar)")
inicio = time.time()
for tramo in range(1, 4):
    modelo.learn(total_timesteps=20_000, reset_num_timesteps=False)
    media, _ = evaluate_policy(modelo, env, n_eval_episodes=10, deterministic=True)
    print(f"{tramo * 20_000:7,d} pasos ({time.time() - inicio:3.0f} s): recompensa por episodio {media:7.1f}")
```

2. Córrelo:

```
# Windows
python ppo_pendulo.py

# macOS y Linux
python3 ppo_pendulo.py
```

3. Mira la primera línea: `Box(-2.0, 2.0, (1,), float32)` es una acción continua, un número real entre −2 y 2. Es el mismo `PPO("MlpPolicy", ...)` que en CartPole: la biblioteca elige la campana sola al ver que la acción es continua.

**Qué observar:** sin entrenar, la política pierde unos 990 puntos por episodio: el péndulo cuelga y gira. A los 20.000 pasos sube a −222; a los 40.000, a −157, y a los 60.000, a −142: levanta el péndulo en pocos segundos y lo sostiene arriba. Los hiperparámetros son los de RL Zoo; uno de ellos, `use_sde=True`, cambia la forma de explorar (está entre las preguntas para investigar). En el equipo de prueba tardó unos 8 minutos; con otra versión de las bibliotecas las cifras cambian algo.

> **Un caso real.** En 2019, OpenAI mostró una mano robótica de cinco dedos, Dactyl, que resolvía un cubo de Rubik con una sola mano. La política que movía los dedos se entrenó con PPO, por completo en simulación, sobre miles de procesadores en paralelo, y después se pasó a la mano real sin más entrenamiento. Para que eso funcionara, en cada episodio simulado se cambiaban al azar la fricción, el tamaño del cubo, el peso de los dedos y decenas de parámetros más. El capítulo 12 vuelve sobre esa técnica, porque es la que permite cruzar del simulador al mundo real.

## Por qué PPO se volvió el algoritmo por defecto

PPO no es el método que más rinde en cada problema. Su ventaja es otra: funciona razonablemente bien en casi todos, sin mucho ajuste. Las razones son prácticas:

1. **Es simple.** Sobre un actor-crítico como A2C, PPO agrega el cociente, el recorte y un bucle de épocas. Es descenso por gradiente de primer orden, sin el gradiente conjugado de TRPO.
2. **Es robusto.** Los valores por defecto (ε = 0,2, λ = 0,95, unas 10 épocas) sirven en problemas muy distintos, discretos y continuos.
3. **Aprovecha mejor los datos que A2C**, porque cada lote se usa varias veces, y escala bien con muchas copias del entorno en paralelo.

Por eso es el algoritmo por defecto en bibliotecas como Stable-Baselines3, RLlib o CleanRL, y la base de algunos de los resultados más visibles del campo: OpenAI Five, que en 2019 le ganó al campeón mundial de Dota 2, un videojuego de equipos de cinco, se entrenó con PPO jugando contra sí mismo el equivalente a unos 180 años de partidas por día durante diez meses. Y es el algoritmo con que se ajustaron los primeros asistentes de conversación con preferencias humanas, el tema del capítulo 11.

Tiene también límites. Es **on-policy** (*on-policy*: aprende solo de lo que juega la política actual): los datos de cada iteración se descartan, así que necesita muchas interacciones, algo barato en un simulador y caro con un robot real. Y es más sensible de lo que parece a los detalles de programación: en 2022, un trabajo muy citado contó 37 detalles de implementación, como normalizar las ventajas o recortar la norma del gradiente, que cambian bastante el resultado. Los laboratorios de este capítulo usan varios de ellos.

> **En la práctica.** **El freno, a la vista.** Noemí repitió en la reunión el laboratorio del recorte. Teodoro miró la gráfica de la KL: «O sea que cada actualización tiene permitido cambiar el robot solo un poco». Esa era la idea. Yolanda preguntó si eso garantiza que nunca va a empeorar. No lo garantiza: PPO hace improbable el colapso, no imposible, y por eso Noemí propuso guardar una copia de la política cada cierto número de iteraciones y probarla en el simulador antes de reemplazar la anterior, como se hace con cualquier versión de software. Ulises calculó el costo: PPO necesita cientos de miles de pasos aun en problemas chicos, así que todo el entrenamiento va a ocurrir en el simulador. Al salir, Teodoro hizo una pregunta que nadie esperaba: el proveedor del asistente de texto que usan los supervisores dice que su modelo «se ajustó con PPO». ¿Es el mismo PPO del robot?

## Otros métodos que vale la pena conocer: SAC, basados en modelo y AlphaZero

PPO es un buen punto de partida, pero no es el único camino. Tres familias más aparecen a menudo.

**SAC** (*Soft Actor-Critic*, actor-crítico suave), publicado en 2018 por Tuomas Haarnoja y sus colegas en Berkeley, es un actor-crítico **off-policy**: guarda las experiencias en una memoria de repetición, como DQN, y las reutiliza muchas veces. Además, maximiza la recompensa **más** la entropía de la política, de modo que explora por diseño. Con acciones continuas suele necesitar muchos menos pasos que PPO, y por eso se usa en robots reales: en 2019, el mismo grupo enseñó a caminar a un robot de cuatro patas en unas dos horas de práctica en el piso. TD3, de la misma época, es otro actor-crítico off-policy muy usado.

Los **métodos basados en modelo** (*model-based*) aprenden, además de la política, un modelo del entorno: qué estado y qué recompensa siguen a cada acción. Con ese modelo pueden planificar o «imaginar» experiencias sin tocar el mundo real. La idea viene de Dyna, de Sutton (1990); versiones modernas como Dreamer entrenan la política dentro de los sueños de su modelo, y DreamerV3, publicado en 2025 en la revista Nature, consiguió diamantes en el videojuego Minecraft sin datos humanos. Es lo mismo que hacía la programación dinámica del capítulo 4, con la diferencia de que el modelo se aprende.

**AlphaZero**, de DeepMind (2017-2018), combina aprendizaje y búsqueda. Una red da, para cada posición del tablero, una política (qué jugadas parecen buenas) y un valor (quién va ganando). Una búsqueda en árbol usa esa red para mirar muchas jugadas adelante, y la red se entrena para imitar lo que la búsqueda encontró y predecir quién ganó. Jugando solo contra sí mismo, sin partidas humanas, superó en horas a los mejores programas de ajedrez, go y shogi. Su sucesor, MuZero, aprende además el modelo de las reglas.

*Diagrama: **Un mapa del refuerzo profundo.** Cuatro familias: sin modelo que aprenden valores (DQN, azul), sin modelo que aprenden la política (REINFORCE, A2C, TRPO, PPO, SAC y TD3, morado), con un modelo del mundo aprendido (Dyna, Dreamer, MuZero, ámbar) y con búsqueda (AlphaGo, AlphaZero, rosa). La flecha de abajo ordena, en general, de las que necesitan más interacciones con el entorno a las que necesitan menos, a cambio de más cálculo y de más piezas que pueden fallar.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-por-refuerzo/10-ppo.html#10-diagrama-4))

## La idea clave

Un gradiente de política dice hacia dónde mejorar, pero no cuánto, y en refuerzo un paso demasiado grande puede hundir una política que ya funcionaba sin dejarle datos de los que recuperarse. TRPO resolvió el problema con una región de confianza: mejorar lo más posible sin que la KL con la política vieja pase de un límite. PPO consiguió casi lo mismo con un recurso mucho más simple: recortar el cociente de probabilidades entre 1 − ε y 1 + ε, para que ninguna muestra empuje la política más allá de un cambio moderado. Con eso puede reutilizar cada lote varias épocas, y con la ventaja generalizada (GAE) estima cuánto mejor fue cada acción con un buen equilibrio entre sesgo y ruido. Simple, robusto y fácil de escalar, se volvió el algoritmo por defecto. Mejorar la política sin alejarse demasiado de la anterior.

## Pruébate

### Pruébate

- **¿Por qué un paso demasiado grande es más grave en refuerzo que en aprendizaje supervisado?**
  Respuesta: Porque en refuerzo la política genera sus propios datos: si empeora, los episodios siguientes los juega la política peor, y si se vuelve determinista hacia el lado equivocado deja de explorar. En supervisado los datos son fijos y el paso siguiente corrige.
- **¿Qué mide la KL entre dos políticas y para qué la usa TRPO?**
  Respuesta: Cuánto difieren sus probabilidades: 0 si son iguales, más a medida que se separan. TRPO busca la política que más mejora el objetivo con la condición de que la KL media con la política vieja no pase de un límite (la región de confianza).
- **Una acción tenía probabilidad 0,40 y ventaja positiva. Con ε = 0,2, ¿a partir de qué probabilidad deja de empujar esa muestra?**
  Respuesta: Cuando el cociente llega a 1,2, es decir, cuando la probabilidad nueva llega a 0,48. Por encima, el término recortado manda y su gradiente es cero.
- **¿Qué permite el recorte que REINFORCE y A2C no hacen?**
  Respuesta: Reutilizar cada lote de experiencia en varias épocas de descenso por gradiente sin que la política se aleje demasiado de la que juntó los datos.
- **¿Qué pasa con GAE cuando λ vale 0 y cuando vale 1?**
  Respuesta: Con λ = 0, la ventaja es el error TD de un paso (poco ruido, más sesgo). Con λ = 1, es el retorno completo menos V(s), como Monte Carlo (sin sesgo por el crítico, más ruido).
- **Nombra una ventaja y una desventaja de PPO frente a SAC.**
  Respuesta: PPO es más simple, robusto y fácil de paralelizar, y sirve para acciones discretas y continuas. Pero es on-policy y descarta los datos de cada iteración, así que necesita muchas más interacciones que SAC, que reutiliza la experiencia con una memoria de repetición.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el método del gradiente conjugado y por qué TRPO lo usa en lugar de invertir una matriz?
   Pista: busca «conjugate gradient Fisher-vector product TRPO».
2. ¿Por qué la KL no es simétrica, y qué cambia si se mide de la política vieja a la nueva o al revés?
   Pista: busca «forward vs reverse KL divergence».
3. ¿Cómo funciona la búsqueda de árbol Monte Carlo (MCTS) que usan AlphaGo y AlphaZero?
   Pista: busca «Monte Carlo tree search UCT PUCT AlphaZero».
4. ¿Qué es la exploración dependiente del estado (gSDE) que usa la práctica del péndulo y por qué conviene en robots reales?
   Pista: busca «generalized state dependent exploration Raffin 2021».
5. ¿Por qué simular el contacto y la fricción entre cuerpos es tan difícil para un motor de física como MuJoCo?
   Pista: busca «contact dynamics simulation complementarity MuJoCo soft contacts».

## Para saber más

### Para saber más

- [Proximal Policy Optimization Algorithms](https://arxiv.org/abs/1707.06347) · el artículo de PPO (2017), en inglés
- [Trust Region Policy Optimization](https://arxiv.org/abs/1502.05477) · el artículo de TRPO (2015), en inglés
- [High-Dimensional Continuous Control Using Generalized Advantage Estimation](https://arxiv.org/abs/1506.02438) · el artículo de GAE (2015), en inglés
- [Spinning Up: Proximal Policy Optimization](https://spinningup.openai.com/en/latest/algorithms/ppo.html) · la explicación de OpenAI, con pseudocódigo, en inglés
- [The 37 Implementation Details of Proximal Policy Optimization](https://iclr-blog-track.github.io/2022/03/25/ppo-implementation-details/) · los detalles que cambian el resultado (2022), en inglés
- [PPO en Stable-Baselines3](https://stable-baselines3.readthedocs.io/en/master/modules/ppo.html) · la documentación de la implementación de las prácticas, en inglés
