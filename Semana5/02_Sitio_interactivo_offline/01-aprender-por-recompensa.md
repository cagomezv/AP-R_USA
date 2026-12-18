---
titulo: "Aprender por recompensa"
curso: "Aprendizaje por refuerzo"
posicion: "Capítulo 01 de 12"
url: https://aaramirez.github.io/aprendizaje-por-refuerzo/01-aprender-por-recompensa.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Aprender por recompensa

*Nadie le dice al agente qué hacer: solo recibe una nota cuando algo sale bien o mal. Este capítulo presenta el ciclo del aprendizaje por refuerzo, el robot del almacén que recorre el curso y el primer dilema de todo agente: probar algo nuevo o quedarse con lo que ya funciona.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/aprendizaje-por-refuerzo/01-aprender-por-recompensa.html.

## Un tercer tipo de aprendizaje: ni supervisado ni no supervisado

Noemí Ferrer es ingeniera de robótica en Almacén Ejemplo, el centro de distribución ficticio de una cadena de tiendas. Doce robots de reparto llevan cajas desde las estanterías hasta los muelles de carga, unos 4.000 viajes al día. Cada ruta está programada a mano, regla por regla: «en el pasillo 3, dobla a la izquierda; si hay una caja, espera». Cada temporada se mueven estanterías y alguien tiene que reescribir las reglas. Teodoro Vidal, el jefe de operaciones, le hizo una pregunta directa: «¿no puede el robot aprender solo a moverse?».

Puede, y la forma de hacerlo tiene nombre: **aprendizaje por refuerzo** (*reinforcement learning*, RL), el aprendizaje a partir de una recompensa. Para ver qué tiene de distinto, conviene compararlo con los dos tipos de aprendizaje automático que quizá ya conoces.

> **Imagínalo así.** Piensa en cómo se aprende a andar en bicicleta. Nadie te da una tabla con el ángulo exacto del manubrio para cada segundo, y tampoco te dejan solo mirando bicicletas. Te subes, pruebas, te caes, ajustas. La caída es una señal clarísima de que algo salió mal, pero no te dice qué hacer distinto: eso lo descubres tú, intento tras intento.

En el **aprendizaje supervisado** (*supervised learning*), el modelo recibe ejemplos con la respuesta correcta: miles de fotos de dígitos, cada una con su número. Aprende a imitar esas respuestas. En el **aprendizaje no supervisado** (*unsupervised learning*) no hay respuestas: el modelo recibe datos sueltos y busca estructura por su cuenta, como grupos de clientes parecidos. Los dos se tratan a fondo en [Aprendizaje automático](https://aaramirez.github.io/aprendizaje-estadistico/temario.html).

El aprendizaje por refuerzo es un tercer camino. El que aprende no recibe la respuesta correcta, sino una **recompensa** (*reward*): un número que dice qué tan bien le fue. La diferencia es profunda. Una respuesta correcta dice «debiste girar a la izquierda»; una recompensa solo dice «eso valió −1». Es una señal que **evalúa** en lugar de **instruir**: califica lo que hiciste, pero no dice qué habría sido mejor.

*Diagrama: **Tres formas de aprender.** Cada columna muestra qué recibe el que aprende. En el supervisado, ejemplos con su respuesta («esto es un 7»). En el no supervisado, datos sin etiqueta, y el modelo descubre grupos que nadie nombró. En el refuerzo, el robot actúa sobre el almacén y recibe solo una nota numérica, muchas veces pequeña (−0,1 por cada paso) y a veces grande y tardía (+10 al llegar). La pregunta que responde cada uno también cambia: «¿qué es esto?», «¿qué se parece a qué?» y «¿qué hago ahora?».* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-por-refuerzo/01-aprender-por-recompensa.html#01-diagrama-1))

Hay una segunda diferencia: la recompensa puede llegar tarde. Cuando el robot llega al muelle de entrega después de siete pasos, ¿cuál de los siete merece el crédito? ¿El primero, que lo sacó de la base, o el último? Ese es el **problema de asignación de crédito** (*credit assignment problem*), y buena parte del curso se trata de resolverlo. Una recompensa que llega varios pasos después de la acción que la causó se llama **recompensa diferida** (*delayed reward*).

Por último, en el refuerzo **las decisiones cambian los datos**. Un modelo supervisado aprende de un archivo fijo de ejemplos. El robot, en cambio, solo ve los pasillos por los que decide ir: si nunca prueba el pasillo de arriba, nunca sabrá si era mejor. Esa tensión entre probar y aprovechar es el tema de la segunda mitad del capítulo.

## El ciclo: el agente observa, actúa y recibe una recompensa

Todo problema de refuerzo tiene dos protagonistas. El **agente** (*agent*) es el que aprende y decide: aquí, el programa que controla al robot. El **entorno** (*environment*) es todo lo demás: el almacén, sus pasillos, el piso, las reglas de la física. La frontera no siempre coincide con la carcasa del robot: sus ruedas y su batería son parte del entorno, porque el agente no las controla a voluntad, solo les manda órdenes.

Entre los dos hay un ciclo que se repite en pasos de tiempo $t = 0, 1, 2, \dots$:

1. El entorno muestra al agente un **estado** (*state*) $S_t$: la situación en que se encuentra, por ejemplo «estoy en la casilla C5». Si el agente solo ve una parte de la situación (una cámara que no ve detrás de las estanterías), se habla de **observación** (*observation*).
2. El agente elige una **acción** (*action*) $A_t$: «arriba».
3. El entorno responde con una **recompensa** $R_{t+1}$ y un estado nuevo $S_{t+1}$.

La regla con que el agente elige sus acciones se llama **política** (*policy*), y se escribe $\pi$: una función que, dado un estado, dice qué acción tomar o con qué probabilidad tomar cada una. Aprender, en este campo, significa mejorar la política. Una partida completa, desde un estado inicial hasta un final, es un **episodio** (*episode*): un viaje del robot desde su base hasta el muelle, o hasta que algo sale mal.

*Diagrama: **El ciclo del refuerzo, paso a paso.** El agente (el robot) a la izquierda y el entorno (el almacén) a la derecha, con el tiempo corriendo hacia abajo. ① El entorno dice dónde está el robot: en C5, su base. ② El robot elige «arriba». ③ El entorno responde con dos cosas: una recompensa de −0,1 (cada paso cuesta) y el estado nuevo, C4. ④ y ⑤ repiten el ciclo. En el paso 7, ⑥, el robot entra al muelle: recibe +10 y el episodio termina. Las barras de la derecha marcan cada paso: una acción y una respuesta.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-por-refuerzo/01-aprender-por-recompensa.html#01-diagrama-2))

Que todo se reduzca a un número puede parecer pobre. La propuesta de Richard Sutton y Andrew Barto, los autores del libro de referencia del campo, es justamente que basta: cualquier objetivo se puede expresar como maximizar la suma de las recompensas a lo largo del tiempo. Se la conoce como la **hipótesis de la recompensa** (*reward hypothesis*). Llegar rápido al muelle, sin caerse y gastando poca batería se traduce en recompensas: un premio grande al llegar, un castigo al caer, un costo pequeño por cada paso.

Para probar estas ideas sin arriesgar un robot real, Noemí usa una **maqueta**: una esquina del almacén reducida a una cuadrícula de 6 columnas por 5 filas, que se recorre en el simulador que mantiene Ulises Robles, el ingeniero de sistemas. Yolanda Pinto, la supervisora de piso, le contó dónde están los peligros reales: el foso de mantenimiento, la rampa de carga sin baranda y la zona de lavado, donde el piso queda resbaloso y los robots patinan.

*Diagrama: **La maqueta del almacén: el mundo que recorre el curso.** Las columnas van de A a F y las filas de 1 a 5, de arriba abajo; cada casilla se nombra como en un tablero (C5 es la base de carga, con el borde punteado). El robot quiere llegar al muelle de entrega, F1 (+10). Si cae en el foso (D3) o por la rampa (F2) recibe −10, y en los dos casos el episodio termina. Las casillas grises son estanterías: no se atraviesan. Cada paso cuesta −0,1 y el piso es resbaloso: el robot va adonde quiere 8 de cada 10 veces y patina hacia un costado las otras 2. Hay dos caminos naturales: el atajo de 7 pasos (ámbar, punteado), que pasa junto al foso y la rampa, y el rodeo de 11 pasos (morado), por el pasillo de arriba, protegido por las estanterías.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-por-refuerzo/01-aprender-por-recompensa.html#01-diagrama-3))

Esta cuadrícula es la versión del curso del clásico «mundo cuadriculado» (*gridworld*) de los libros de texto. El capítulo 2 la describe con precisión matemática, el 3 calcula cuánto vale cada casilla, el 4 encuentra el mejor camino conociendo las reglas, y los capítulos 5 a 7 lo encuentran sin conocerlas, a fuerza de recorrerla. Desde el capítulo 8 se cambia por mundos más grandes, donde ya no se puede llevar una tabla con todas las situaciones y hace falta una red neuronal (las redes se explican en [Aprendizaje profundo](https://aaramirez.github.io/aprendizaje-profundo/temario.html)).

*Diagrama: **La ruta del curso.** Arriba, las cinco partes, de izquierda a derecha, con sus capítulos. En la fila del medio, qué conoce el agente en cada parte: al principio se define el problema; luego el agente conoce las reglas y puede planificar sin moverse; después solo conoce su propia experiencia; más adelante los estados ya no caben en una tabla y hace falta una red neuronal; al final, la recompensa la dan las preferencias de las personas. Abajo, en qué mundo se prueba cada idea.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-por-refuerzo/01-aprender-por-recompensa.html#01-diagrama-4))

El ciclo de la figura 2 es exactamente la interfaz de **Gymnasium**, la biblioteca de Python con entornos de prueba que usan las prácticas del curso, mantenida por la Fundación Farama. Todo entorno de Gymnasium tiene dos métodos: `reset()`, que empieza un episodio y devuelve el primer estado, y `step(accion)`, que devuelve el estado nuevo, la recompensa y si el episodio terminó.

### Práctica (en la terminal): Crea la carpeta del curso y mira el ciclo en código

Vas a crear la carpeta `refuerzo` con un entorno virtual de Python y las tres bibliotecas del curso, y a correr un agente que actúa al azar en CartPole, el péndulo sobre un carro que vuelve en el capítulo 8. Necesitas Python 3.10 o más reciente y unos 150 MB de espacio.

```
# Windows
mkdir $HOME\refuerzo
cd $HOME\refuerzo
python -m venv .venv
.venv\Scripts\activate
pip install numpy matplotlib gymnasium

# macOS y Linux
mkdir -p ~/refuerzo
cd ~/refuerzo
python3 -m venv .venv
source .venv/bin/activate
pip install numpy matplotlib gymnasium
```

1. Guarda este programa como `ciclo.py` dentro de `refuerzo`:

```
"""El ciclo del aprendizaje por refuerzo en código: observar, actuar, recibir una recompensa.

Usa CartPole-v1 de Gymnasium (un péndulo sobre un carro) con un agente que actúa al azar.
Uso: python ciclo.py
"""
import gymnasium as gym

env = gym.make("CartPole-v1")
print("Qué observa el agente:", env.observation_space)
print("Qué puede hacer:", env.action_space, "(0 = empujar a la izquierda, 1 = a la derecha)")

obs, info = env.reset(seed=42)             # el entorno da el primer estado
env.action_space.seed(42)                  # para que el azar del agente se repita
print("Primer estado [posición, velocidad, ángulo, velocidad angular]:", obs.round(3))

largos = []
for episodio in range(20):
    obs, info = env.reset()
    total, terminado, truncado = 0.0, False, False
    while not (terminado or truncado):
        accion = env.action_space.sample()                           # el agente elige (aquí, al azar)
        obs, recompensa, terminado, truncado, info = env.step(accion)  # el entorno responde
        total += recompensa
    largos.append(total)
    if episodio < 3:
        print(f"Episodio {episodio + 1}: {total:.0f} pasos de recompensa +1; termina con ángulo {obs[2]:.3f} rad")

print("Recompensa de los 20 episodios:", [int(x) for x in largos])
print(f"Promedio: {sum(largos) / len(largos):.1f} pasos (el máximo posible es 500)")
env.close()
```

2. Córrelo:

```
# Windows
python ciclo.py

# macOS y Linux
python3 ciclo.py
```

3. Busca en el código las tres piezas del ciclo: el estado (`obs`), la acción (`accion`) y la recompensa (`recompensa`).

**Qué observar:** el estado de CartPole son cuatro números (posición y velocidad del carro, ángulo y velocidad angular del péndulo) y las acciones son dos. El entorno paga +1 por cada paso que el péndulo sigue en pie, así que la recompensa total de un episodio es su duración. Un agente al azar lo sostiene unos 20 a 30 pasos (con gymnasium 1.4 y estas semillas, el promedio de los 20 episodios da 26,1) y cada episodio termina cuando el ángulo pasa de unos 0,21 radianes, 12 grados. Fíjate en que hay dos maneras de terminar: `terminado` (el péndulo cayó) y `truncado` (se alcanzó el tope de 500 pasos); el capítulo 2 explica por qué no son lo mismo.

## Historia: de Thorndike y Pavlov a TD-Gammon, AlphaGo y los modelos de lenguaje

La idea de aprender por recompensa es más vieja que las computadoras. En 1898, el psicólogo Edward Thorndike encerró gatos en «cajas problema» de las que se salía tirando de una cuerda o pisando una palanca. Al principio los gatos daban con la salida por casualidad; con cada repetición tardaban menos. Thorndike lo resumió en la **ley del efecto** (*law of effect*): las conductas seguidas de una satisfacción tienden a repetirse, y las seguidas de una molestia, a abandonarse. Es el aprendizaje por refuerzo en una frase.

En esos mismos años, Iván Pávlov estudiaba en perros cómo una señal (un sonido) llegaba a anunciar la comida, y en 1938 B. F. Skinner sistematizó el **condicionamiento operante** (*operant conditioning*): cómo las consecuencias de una acción moldean la frecuencia con que se repite. De ahí viene la palabra «refuerzo».

La matemática llegó por otro lado. En 1957, Richard Bellman publicó la **programación dinámica** (*dynamic programming*), un método para tomar decisiones en secuencia que el capítulo 4 desarrolla, y con ella la ecuación que lleva su nombre y que es el tema del capítulo 3. Muy pronto hubo programas que aprendían jugando: el de damas de Arthur Samuel (1959), que acuñó la expresión «aprendizaje automático», y MENACE (1961), de Donald Michie, un jugador de tres en raya hecho con cajas de fósforos y cuentas de colores que «aprendía» quitando o agregando cuentas según ganara o perdiera.

El campo moderno nace en los años ochenta. Andrew Barto, Richard Sutton y Charles Anderson publicaron en 1983 un sistema que aprendía a equilibrar un péndulo sobre un carro: el mismo CartPole de la práctica. Sutton formalizó en 1988 el aprendizaje por **diferencias temporales** (capítulo 6) y Christopher Watkins presentó en 1989 **Q-learning** (capítulo 7). En 1992, Gerald Tesauro, de IBM, entrenó TD-Gammon, un programa de backgammon que aprendió jugando contra sí mismo cientos de miles de partidas y llegó al nivel de los mejores jugadores humanos.

*Diagrama: **Una línea de tiempo del aprendizaje por refuerzo.** Quince hitos numerados, de izquierda a derecha y alternando arriba y abajo de la línea (no está a escala). El color indica de dónde viene cada uno: la psicología del aprendizaje (1898-1938), la matemática de la decisión (Bellman, 1957), los algoritmos de refuerzo (1983-2017), los programas que juegan (de las damas en 1959 a AlphaGo en 2016) y, al final, los modelos de lenguaje ajustados con preferencias humanas (2022) y entrenados para razonar con recompensas (2025).* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-por-refuerzo/01-aprender-por-recompensa.html#01-diagrama-5))

La segunda ola llegó con las redes neuronales. En 2015, DeepMind publicó en la revista Nature un agente, **DQN** (capítulo 8), que aprendió a jugar 49 juegos de la consola Atari 2600 mirando solo los píxeles de la pantalla y el puntaje, y en muchos superó a jugadores humanos. En marzo de 2016, AlphaGo, que combinaba redes neuronales, búsqueda y refuerzo, venció 4 a 1 a Lee Sedol, uno de los mejores jugadores de go del mundo. En 2017 aparecieron PPO, el algoritmo del capítulo 10, y AlphaZero, que aprendió ajedrez, go y shogi sin partidas humanas.

La tercera ola es la de los modelos de lenguaje. En 2022, InstructGPT y luego ChatGPT usaron **refuerzo con retroalimentación humana** (capítulo 11) para que un modelo de lenguaje respondiera como las personas prefieren. Desde fines de 2024, los llamados modelos de razonamiento se entrenan con refuerzo sobre problemas cuya respuesta se puede verificar, como ejercicios de matemática o programas que deben pasar pruebas. En 2025, Barto y Sutton recibieron el premio Turing, el más prestigioso de la computación, por fundar el campo.

## El bandido multibrazo: cinco máquinas tragamonedas y una sola moneda

Antes de mover robots conviene estudiar la versión más simple del problema, donde ya aparece el dilema central. Imagina un casino con cinco máquinas tragamonedas, A, B, C, D y E. En cada turno tiras de la palanca de una sola; la máquina paga 1 ficha o nada, con una probabilidad que no conoces y que es distinta en cada una. Tienes 1.000 tiradas. ¿Cómo juntas la mayor cantidad de fichas?

Se lo llama **bandido multibrazo** (*multi-armed bandit*): en inglés, a una tragamonedas se la apoda «bandido de un brazo», porque tiene una palanca y te deja sin dinero. Es un problema de refuerzo sin estados: no hay pasillos ni posiciones, solo una decisión que se repite. Cada acción tiene un **valor** (*action value*) verdadero, la ficha que paga en promedio, que se escribe $q_*(a)$. En el curso, las cinco máquinas pagan:

| Máquina | Probabilidad de pagar, $q_*(a)$ |
|---|---|
| A | 0,25 |
| B | 0,40 |
| C | **0,55** |
| D | 0,50 |
| E | 0,30 |

La mejor es la C, pero la D está cerca a propósito: distinguirlas cuesta. Si supieras la tabla, tirarías siempre la C y ganarías unas 550 fichas en 1.000 tiradas. Jugando al azar ganarías unas 400, el promedio de las cinco.

El agente no conoce la tabla, así que la estima. La estimación más natural del valor de una máquina es el **promedio de la muestra** (*sample average*): las fichas que dio dividido entre las veces que se tiró. Se escribe $Q(a)$, con mayúscula, para distinguirla del valor verdadero. No hace falta guardar todas las tiradas: cada vez que llega una recompensa $R$, el promedio se actualiza así:

$$
Q_{\text{nuevo}} = Q_{\text{viejo}} + \frac{1}{n}\,\big(R - Q_{\text{viejo}}\big)
$$

donde $n$ es el número de veces que se tiró esa máquina. Léelo con calma, porque esta forma va a aparecer en casi todos los algoritmos del curso: **estimación nueva = estimación vieja + tamaño del paso × (objetivo − estimación vieja)**. La diferencia entre lo que llegó y lo que se esperaba es un error; la estimación se corre un poco en la dirección de ese error. Aquí el objetivo es la recompensa y el **tamaño del paso** (*step size*) es $1/n$, que va achicándose a medida que hay más evidencia.

> **Laboratorio interactivo: El bandido multibrazo: juega tú contra un agente ε-codicioso**
>
> Tira de las palancas: tienes 50 tiradas. En cada turno, el agente juega su propia tirada con las mismas cinco máquinas, y sus barras muestran lo que va estimando (en rosa cuando explora). Al final se revelan las probabilidades verdaderas. Juega varias partidas (las máquinas cambian de lugar) y prueba a subir el ε del agente.
>
> Se usa en la página: https://aaramirez.github.io/aprendizaje-por-refuerzo/01-aprender-por-recompensa.html#01-lab-1

Si jugaste, seguramente hiciste algo así: probaste cada máquina un par de veces y después te quedaste con la que mejor te había ido. Es razonable, y tiene una trampa: con pocas tiradas, la suerte engaña. Una máquina que paga el 55 % puede darte 1 ficha de 4, y una que paga el 40 %, 3 de 4. Si te quedas con la que tuvo la racha buena, quizá nunca vuelvas a la mejor.

## Explorar o explotar: ε-codicioso, valores iniciales optimistas y UCB

Elegir siempre la acción con la mayor estimación se llama actuar de forma **codiciosa** o voraz (*greedy*). Es **explotar** (*exploitation*) lo que ya sabes. Elegir otra para aprender algo nuevo es **explorar** (*exploration*). No se pueden hacer las dos cosas en la misma tirada, y ahí está el dilema: cada tirada de prueba cuesta una ficha probable, pero sin probar no sabrás si te estás perdiendo algo mejor.

> **Imagínalo así.** Es el dilema de elegir restaurante. Ir siempre a tu favorito es explotar: sabes que comerás bien. Probar uno nuevo es explorar: puede ser una decepción o tu nuevo favorito. Quien nunca prueba nada se pierde lo mejor de la ciudad; quien prueba un lugar nuevo cada noche come mal la mitad de las veces. Lo sensato está en el medio, y depende de cuánto tiempo te queda en la ciudad.

La estrategia codiciosa pura funciona mal. En las simulaciones del curso (1.000 tiradas, promediando 2.000 juegos para quitar la suerte), el agente codicioso junta 436 fichas y solo termina jugando la C en 29 de cada 100 juegos: en el resto se casa con la primera máquina que le dio una racha buena. La diferencia entre lo que gana un agente y lo que habría ganado jugando siempre la mejor se llama **pérdida** o arrepentimiento (*regret*): para el codicioso, 114 fichas.

Hay tres arreglos clásicos:

- **ε-codicioso** (*ε-greedy*, se lee «épsilon codicioso»). Antes de cada tirada se lanza una moneda cargada: con probabilidad $\varepsilon$ (por ejemplo 0,1) se elige una máquina al azar; el resto del tiempo, la de mayor $Q$. Es simple y funciona: con $\varepsilon = 0{,}1$, el agente junta 512 fichas (pérdida de 38) y al final elige la C el 70 % de las veces. Nunca llega al 100 %: sigue explorando aunque ya sepa.
- **Valores iniciales optimistas** (*optimistic initial values*). Se empieza creyendo que todas las máquinas pagan siempre, $Q = 1$, y se actúa de forma codiciosa. Cada tirada decepciona y baja la estimación de la máquina tirada, así que la codiciosa pasa a otra. El optimismo obliga a probarlas todas al principio, sin moneda. Con un tamaño de paso fijo de 0,1, junta 506 fichas.
- **UCB** (*Upper Confidence Bound*, cota superior de confianza). En lugar de explorar al azar, explora con criterio: a cada estimación le suma un bono que crece cuanto menos se ha probado la máquina, y elige la de mayor suma:

$$
A_t = \arg\max_a \Big[\, Q(a) + c\,\sqrt{\frac{\ln t}{N(a)}} \,\Big]
$$

$N(a)$ es cuántas veces se tiró la máquina $a$, $t$ el número de tiradas hasta ahora, $\ln$ el logaritmo natural y $c$ un número que regula cuánto se explora. Una máquina poco probada tiene un bono grande: puede ser mejor de lo que parece. Con $c = 0{,}5$, UCB junta 523 fichas y al final elige la C el 82 % de las veces, la mejor de las tres.

*Diagrama: **Tres maneras de explorar.** A la izquierda, ε-codicioso: una moneda decide si se explora al azar (rosa) o se explota la máquina de mayor estimación (morado), que con estas barras es la C. En el centro, los valores optimistas: todas las estimaciones empiezan en 1 (la línea punteada) y cada tirada las baja, lo que obliga a probarlas todas. A la derecha, UCB: a la estimación (azul) se le suma un bono (rosa) que es mayor cuanto menos se tiró la máquina (el número sobre cada barra). UCB elige la D: es casi tan buena como la C y está mucho menos probada.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-por-refuerzo/01-aprender-por-recompensa.html#01-diagrama-6))

> **Laboratorio interactivo: Mueve ε de 0 a 1 y mira cuánto pierde el agente**
>
> Mueve ε y mira dos cosas: a la izquierda, cuántas fichas por tirada gana el agente a lo largo de 1.000 tiradas, comparado con el codicioso; a la derecha, la pérdida total para cada ε, con tu elección marcada. Después compara con los valores optimistas y con UCB.
>
> Se usa en la página: https://aaramirez.github.io/aprendizaje-por-refuerzo/01-aprender-por-recompensa.html#01-lab-2

La curva de la derecha del laboratorio tiene forma de U. Con $\varepsilon = 0$ se pierde mucho porque el agente se atasca; con $\varepsilon$ cerca de 1 se pierde mucho porque juega casi al azar aunque ya sepa cuál es la mejor. El fondo de la U está cerca de 0,1. Esa forma no es casualidad del bandido: aparece en todo el curso, cada vez que un agente tiene que decidir cuánto explorar.

### Práctica (en la terminal): El bandido en tu computadora

Vas a simular las 2.000 partidas de 1.000 tiradas con numpy, para seis estrategias, y a guardar un gráfico. Entra a `refuerzo` y activa el entorno, como en la práctica anterior (`cd` y `activate`).

1. Guarda este programa como `bandido.py`:

```
"""El bandido de cinco máquinas: cuánto gana un agente epsilon-codicioso según cuánto explora.

Cada máquina paga 1 ficha con una probabilidad que el agente no conoce. Se juegan 1.000 tiradas
y se repite todo 2.000 veces (corridas) para promediar la suerte. Uso: python bandido.py
"""
import numpy as np
import matplotlib
matplotlib.use("Agg")                      # dibuja en un archivo, sin abrir ventanas
import matplotlib.pyplot as plt

PROBS = np.array([0.25, 0.40, 0.55, 0.50, 0.30])   # máquinas A-E (la mejor es la C)
TIRADAS, CORRIDAS = 1000, 2000

def jugar(epsilon=0.1, ucb=None, semilla=42):
    """Juega las 2.000 corridas a la vez (una fila por corrida). Devuelve fichas por tirada y % de la mejor."""
    rng = np.random.default_rng(semilla)
    Q = np.zeros((CORRIDAS, 5))            # lo que cree cada agente que paga cada máquina
    N = np.zeros((CORRIDAS, 5))            # cuántas veces tiró cada una
    filas = np.arange(CORRIDAS)
    fichas = np.zeros(TIRADAS)
    mejor = np.zeros(TIRADAS)
    for t in range(TIRADAS):
        ruido = rng.random((CORRIDAS, 5)) * 1e-6      # desempata al azar entre máquinas iguales
        if ucb is None:
            a = np.argmax(Q + ruido, axis=1)                          # explotar: la mejor estimada
            explora = rng.random(CORRIDAS) < epsilon                  # con probabilidad epsilon...
            a[explora] = rng.integers(0, 5, explora.sum())            # ...una al azar
        else:
            bono = ucb * np.sqrt(np.log(t + 1) / np.maximum(N, 1e-9))
            bono[N == 0] = 1e9                                        # primero, probar cada una una vez
            a = np.argmax(Q + bono + ruido, axis=1)
        r = (rng.random(CORRIDAS) < PROBS[a]).astype(float)           # 1 ficha o nada
        N[filas, a] += 1
        Q[filas, a] += (r - Q[filas, a]) / N[filas, a]                # promedio incremental
        fichas[t] = r.mean()
        mejor[t] = (a == PROBS.argmax()).mean()
    return fichas, mejor

print(f"{'estrategia':16} {'fichas':>7} {'perdida':>8} {'elige la C al final':>20}")
curvas = {}
for nombre, kw in [("al azar", {"epsilon": 1.0}), ("codiciosa", {"epsilon": 0.0}),
                   ("epsilon 0,01", {"epsilon": 0.01}), ("epsilon 0,1", {"epsilon": 0.1}),
                   ("epsilon 0,5", {"epsilon": 0.5}), ("UCB c 0,5", {"ucb": 0.5})]:
    fichas, mejor = jugar(**kw)
    curvas[nombre] = fichas
    total = fichas.sum()
    print(f"{nombre:16} {total:7.1f} {550 - total:8.1f} {mejor[-100:].mean():19.1%}")

plt.figure(figsize=(8, 4.5))
for nombre, fichas in curvas.items():
    suave = np.convolve(fichas, np.ones(20) / 20, mode="valid")   # media móvil de 20 tiradas
    plt.plot(suave, label=nombre)
plt.axhline(0.55, ls="--", c="gray", label="siempre la C")
plt.xlabel("tirada"); plt.ylabel("fichas por tirada (promedio)"); plt.legend(); plt.tight_layout()
plt.savefig("bandido.png", dpi=120)
print("Gráfico guardado en bandido.png")
```

2. Córrelo y abre `bandido.png`:

```
# Windows
python bandido.py

# macOS y Linux
python3 bandido.py
```

3. Cambia `PROBS` para que la D pague 0,54 y vuelve a correrlo: ¿qué estrategia sufre más?

**Qué observar:** la tabla repite las cifras del capítulo (la primera vez tarda más, porque matplotlib prepara sus fuentes): al azar unas 400 fichas, la codiciosa unas 435 y elige la C en menos del 30 % de los juegos, ε = 0,1 unas 510, ε = 0,5 vuelve a bajar a unas 467 y UCB llega a unas 524. Las cifras cambian en el primer decimal respecto de las del capítulo porque numpy usa otro generador de azar que el laboratorio. En el gráfico, la curva codiciosa sube rápido y se aplana temprano; la de ε = 0,01 sube despacio pero sigue subiendo. Con una D casi igual a la C, todas las estrategias tardan más en distinguirlas: cuanto más parecidas son las opciones, más cuesta explorar.

## Donde ya se usa: recomendaciones, publicidad y pruebas A/B que se adaptan

El bandido parece un juego de casino, pero describe muchas decisiones de negocio. Una tienda en línea que prueba cinco versiones de su página de inicio, un servicio de noticias que elige qué titular destacar, un banco de imágenes que decide qué foto mostrar en un anuncio: en todos hay varias opciones, una recompensa (un clic, una compra) y la necesidad de aprender cuál funciona mientras se sigue operando.

La forma tradicional de decidirlo es la **prueba A/B** (*A/B test*): se reparte el tráfico en partes iguales entre las versiones durante un tiempo fijo y, al final, se elige la ganadora. Es exploración pura primero y explotación pura después. Un bandido hace lo mismo de forma gradual: a medida que una versión muestra mejores resultados, recibe más tráfico, y las malas reciben menos. Se pierde menos dinero mientras se aprende, a cambio de conclusiones estadísticas menos limpias. Muchas plataformas de experimentación ofrecen hoy las dos modalidades.

Cuando la mejor opción depende de quién mira (a un cliente le conviene una oferta y a otro otra), el problema se convierte en un **bandido contextual** (*contextual bandit*): antes de elegir, el agente ve información del contexto, como el tipo de cliente o la hora. Es un paso intermedio entre el bandido y el refuerzo completo, en el que además las acciones cambian la situación siguiente.

> **Un caso real.** Netflix contó en 2017 cómo elige la imagen de portada que ve cada persona para una misma película o serie. Para cada título hay varias imágenes posibles, y la que hace que alguien la abra depende de sus gustos: a quien ve comedias puede atraerle la foto de un actor cómico. En lugar de pruebas A/B fijas, usaron bandidos contextuales que aprenden de los clics mientras eligen, explorando una parte del tiempo para no quedarse con una imagen que solo parecía buena. Es el mismo dilema del casino, con millones de jugadores a la vez.

> **En la práctica.** **La primera reunión.** Noemí le mostró a Teodoro el bandido del laboratorio y le explicó el dilema con un ejemplo del almacén: un robot que siempre toma el pasillo que mejor le fue al principio puede no descubrir nunca uno mejor; uno que explora siempre pierde viajes. Teodoro hizo su pregunta de siempre: «¿cuántos robots se van a caer por la rampa mientras aprenden?». Acordaron tres cosas. Primero, que el robot aprende en la maqueta del simulador de Ulises, nunca en el piso real. Segundo, que antes de entrenar nada hay que escribir con precisión qué es la recompensa, porque el robot va a optimizar exactamente eso. Tercero, que Yolanda revisará las reglas de la maqueta (dónde patina el piso, qué casillas son peligrosas) para que se parezca al almacén. Escribir esas reglas en lenguaje matemático es el tema del capítulo 2.

## La idea clave

En el aprendizaje por refuerzo, un agente aprende a actuar a partir de una recompensa: un número que califica lo que hizo, pero no le dice qué debió hacer, y que a veces llega mucho después. El ciclo es siempre el mismo: el agente observa un estado, elige una acción según su política y recibe una recompensa y un estado nuevo. Como el agente solo aprende de lo que prueba, enfrenta desde el primer paso un dilema que no desaparece en todo el curso: **explorar** para descubrir algo mejor o **explotar** lo que ya sabe. Las estrategias ε-codicioso, valores optimistas y UCB son tres maneras de repartir ese esfuerzo, y la curva en U de la pérdida muestra que ni explorar nada ni explorar todo funciona.

## Pruébate

### Pruébate

- **¿En qué se diferencia una recompensa de la respuesta correcta del aprendizaje supervisado?**
  Respuesta: La respuesta correcta dice qué se debió hacer; la recompensa solo califica lo que se hizo, con un número, sin decir qué habría sido mejor. Además puede llegar varios pasos después de la acción que la causó.
- **¿Qué son el agente, el entorno y la política en el caso del robot del almacén?**
  Respuesta: El agente es el programa que decide los movimientos del robot; el entorno es todo lo demás (el almacén, el piso, las estanterías, incluso las ruedas del robot); la política es la regla que dice qué acción tomar en cada casilla.
- **Una máquina tiene una estimación Q = 0,40 tras 4 tiradas y en la quinta paga 1 ficha. ¿Cuál es la estimación nueva?**
  Respuesta: Q = 0,40 + (1/5)·(1 − 0,40) = 0,40 + 0,12 = 0,52. Es el promedio de las cinco tiradas: 2,6 fichas ÷ 5.
- **¿Por qué un agente codicioso puede no encontrar nunca la mejor máquina?**
  Respuesta: Porque, después de unas pocas tiradas, se queda con la que tuvo mejor suerte; como no vuelve a tirar las demás, nunca corrige una estimación baja que solo fue mala racha.
- **¿Qué tiene UCB de mejor que ε-codicioso?**
  Respuesta: ε-codicioso explora al azar, incluso máquinas que ya sabe malas, y nunca deja de hacerlo. UCB explora con criterio: prefiere las máquinas poco probadas o prometedoras, y su bono baja a medida que las conoce. En el bandido del curso pierde 27 fichas frente a 38.
- **¿En qué se diferencia un bandido de una prueba A/B clásica?**
  Respuesta: La prueba A/B reparte el tráfico en partes iguales durante un tiempo fijo y decide al final; el bandido va moviendo el tráfico hacia la opción que mejor funciona mientras aprende, y pierde menos durante el experimento.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el muestreo de Thompson y por qué se propuso en 1933 pensando en ensayos médicos?
   Pista: busca «Thompson sampling 1933 clinical trials».
2. ¿Qué demostraron Lai y Robbins en 1985 sobre la pérdida mínima que puede tener cualquier estrategia de bandido?
   Pista: busca «Lai Robbins lower bound regret logarithmic».
3. ¿Cuántas cajas de fósforos usaba MENACE y cómo decidía cuántas cuentas quitar o agregar?
   Pista: busca «MENACE Donald Michie matchboxes».
4. ¿Qué dice el artículo «Reward is enough» (2021) y por qué la hipótesis de la recompensa es polémica?
   Pista: busca «Reward is enough Silver Singh Precup Sutton crítica».
5. ¿Por qué el go se consideraba mucho más difícil que el ajedrez para una computadora?
   Pista: busca «factor de ramificación go ajedrez».

## Para saber más

### Para saber más

- [Reinforcement Learning: An Introduction](http://incompleteideas.net/book/the-book-2nd.html) · el libro de Sutton y Barto (2.ª ed., 2018), gratuito en línea; los capítulos 1 y 2 tratan este tema, en inglés
- [Spinning Up: conceptos clave](https://spinningup.openai.com/en/latest/spinningup/rl_intro.html) · introducción de OpenAI al vocabulario del refuerzo, en inglés
- [Gymnasium](https://gymnasium.farama.org/) · la documentación de la biblioteca de entornos de las prácticas, en inglés
- [Artwork Personalization at Netflix](https://research.netflix.com/publication/artwork-personalization-at-netflix) · el caso de los bandidos contextuales para elegir portadas, en inglés
