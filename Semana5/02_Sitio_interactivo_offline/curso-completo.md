# Aprendizaje por refuerzo

> Agentes que aprenden por prueba y error a partir de una recompensa, de los procesos de decisión de Markov a Q-learning, DQN, PPO y el ajuste de los modelos de lenguaje con retroalimentación humana.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/aprendizaje-por-refuerzo/

---

# Tabla de contenido

*Los 12 capítulos con sus secciones y sus laboratorios.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/aprendizaje-por-refuerzo/temario.html.

## Parte 1 · El problema

Qué es aprender por recompensa y cómo se describe en lenguaje matemático lo que el agente quiere.

### 01. Aprender por recompensa

Agente, entorno, acción y recompensa, y el dilema de explorar o explotar con el bandido multibrazo.

- Un tercer tipo de aprendizaje: ni supervisado ni no supervisado
- El ciclo: el agente observa, actúa y recibe una recompensa
- Historia: de Thorndike y Pavlov a TD-Gammon, AlphaGo y los modelos de lenguaje
- El bandido multibrazo: cinco máquinas tragamonedas y una sola moneda
- Explorar o explotar: ε-codicioso, valores iniciales optimistas y UCB
- Donde ya se usa: recomendaciones, publicidad y pruebas A/B que se adaptan

**Laboratorios**

- El bandido multibrazo: juega tú contra un agente ε-codicioso y compara la recompensa acumulada
- Mueve ε de 0 a 1 y mira cuánto pierde el agente por explorar poco o demasiado

**La idea clave:** El dilema de explorar o explotar aparece en todo el aprendizaje por refuerzo.

### 02. Procesos de decisión de Markov (MDP)

Estados, acciones, transiciones, recompensas y descuento: el lenguaje común de todo el curso.

- Estados y la propiedad de Markov: el presente resume el pasado
- Acciones y transiciones con azar
- La recompensa y el retorno
- El descuento γ: cuánto vale el futuro
- Episodios que terminan y tareas que siguen
- La cuadrícula del robot: el MDP que recorre el curso
- Diseñar la recompensa: lo que pides es lo que obtienes

**Laboratorios**

- Arma una cuadrícula con premios, trampas y un piso resbaloso, y mira las trayectorias posibles
- Mueve γ y mira cómo cambia el retorno de cada camino

**La idea clave:** Todo problema de refuerzo se formula como un MDP: estados, acciones, transiciones, recompensas y descuento.

### 03. Valor y política: las ecuaciones de Bellman

Qué tan bueno es un estado, qué tan buena es una acción y cómo se relacionan.

- La política: qué hace el agente en cada estado
- La función de valor de estado V
- La función de valor de acción Q
- La ecuación de Bellman: el valor de hoy en función del de mañana
- La política óptima y la ecuación de optimalidad
- Por qué casi todos los algoritmos estiman V o Q

**Laboratorios**

- Mapa de calor del valor de cada casilla bajo una política que tú dibujas con flechas
- Cambia una flecha de la política y mira cómo se propaga el cambio de valor

**La idea clave:** La ecuación de Bellman: el valor de un estado es la recompensa inmediata más el valor descontado de lo que sigue.

## Parte 2 · Con el mapa en la mano

Si el agente conoce las reglas del mundo, puede calcular la mejor política sin moverse.

### 04. Programación dinámica: evaluar y mejorar políticas

Iteración de política e iteración de valor sobre un mundo conocido.

- Planificar con un modelo del entorno
- Evaluación de política: aplicar Bellman hasta que no cambie
- Mejora de política: elegir la acción codiciosa
- Iteración de política
- Iteración de valor
- La iteración generalizada de política: la idea que reaparece en todo el curso
- El límite: la maldición de la dimensionalidad

**Laboratorios**

- Iteración de valor en la cuadrícula, barrido por barrido, con el valor que se propaga desde el premio
- Iteración de política: alterna evaluar y mejorar y cuenta cuántas vueltas hacen falta

**La idea clave:** Iteración generalizada de política: evaluar y mejorar, una y otra vez, hasta que ninguna de las dos cambie nada.

## Parte 3 · Aprender de la experiencia

Sin conocer las reglas, el agente aprende de lo que le pasa: episodios completos o un paso a la vez.

### 05. Métodos de Monte Carlo

Promediar los retornos de episodios completos para estimar el valor.

- Aprender sin modelo: jugar y promediar
- Predicción de Monte Carlo: primera visita y toda visita
- Control de Monte Carlo con exploración
- Políticas ε-suaves
- *On-policy* y *off-policy*: aprender de lo que hace otro
- El costo: esperar al final del episodio

**Laboratorios**

- Blackjack: el agente juega miles de manos y el mapa de valor se va llenando
- Episodios en la cuadrícula: mira cómo la estimación del valor se acerca al valor real con más episodios

**La idea clave:** Estimar el valor con muestras: no hace falta conocer el mundo, basta con vivirlo muchas veces.

### 06. Diferencias temporales: TD(0) y SARSA

Aprender en cada paso con una estimación de la siguiente: el corazón del refuerzo moderno.

- La idea de Sutton (1988): corregir una predicción con la siguiente
- TD(0): el error de diferencia temporal
- Monte Carlo frente a TD: sesgo y varianza
- SARSA: control *on-policy* paso a paso
- *n* pasos y trazas de elegibilidad: entre TD y Monte Carlo
- El error TD en el cerebro: la dopamina como señal de sorpresa

**Laboratorios**

- El error TD en vivo: mira cómo cada paso corrige el valor del estado anterior
- Monte Carlo frente a TD sobre el mismo entorno: cuál converge antes y con cuánto ruido

**La idea clave:** *Bootstrapping*: actualizar una estimación con otra estimación, sin esperar el resultado final.

### 07. Q-learning

Aprender la mejor política mientras se explora con otra: el algoritmo más usado del refuerzo tabular.

- La regla de actualización de Watkins (1989)
- *Off-policy*: aprender la política codiciosa explorando con ε
- La tabla Q, celda por celda
- El acantilado: SARSA camina seguro, Q-learning camina al borde
- Doble Q-learning y la sobreestimación
- El límite de la tabla: cuando hay millones de estados

**Laboratorios**

- Q-learning en la cuadrícula: la tabla Q y las flechas de la política cambian episodio a episodio
- El acantilado: SARSA y Q-learning lado a lado, con la ruta que aprende cada uno
- Mueve la tasa de aprendizaje, γ y ε y mira la curva de recompensa por episodio

**La idea clave:** Aprender el valor de la mejor acción aunque el agente todavía esté explorando.

## Parte 4 · Refuerzo profundo

Cuando los estados no caben en una tabla, una red neuronal estima el valor o elige la acción.

### 08. Aproximación de funciones y DQN

Una red que estima Q a partir de la pantalla, con la memoria de repetición y la red objetivo.

- De la tabla a una función: generalizar entre estados parecidos
- Aproximación lineal y con redes neuronales
- La tríada mortal: aproximación, *bootstrapping* y *off-policy*
- DQN (2013-2015): Atari a partir de los píxeles
- La memoria de repetición de experiencias
- La red objetivo
- Las mejoras: doble DQN, *dueling* y repetición priorizada

**Laboratorios**

- El péndulo invertido (CartPole): un DQN aprende a equilibrarlo, con la curva de recompensa
- Apaga la memoria de repetición o la red objetivo y mira cómo se vuelve inestable el aprendizaje

**La idea clave:** Estabilizar el aprendizaje: repetir experiencias mezcladas y perseguir un objetivo que cambia despacio.

### 09. Gradiente de política y actor-crítico

Aprender la política directamente, sin pasar por la tabla de valores.

- Por qué optimizar la política: acciones continuas y políticas al azar
- La política como red que devuelve probabilidades
- El teorema del gradiente de política
- REINFORCE: más probabilidad a lo que salió bien
- La línea base y la ventaja: reducir la varianza
- Actor-crítico: una red que actúa y otra que evalúa
- A2C y A3C

**Laboratorios**

- REINFORCE en CartPole: las probabilidades de cada acción cambian episodio a episodio
- Con y sin línea base: el mismo agente, la varianza de la curva de aprendizaje a la vista

**La idea clave:** Subir la probabilidad de las acciones que resultaron mejores de lo esperado: la ventaja.

### 10. PPO: pasos de política seguros

Cómo evitar que una actualización grande destruya una política que ya funcionaba.

- El problema: un paso demasiado grande y la política colapsa
- Regiones de confianza: TRPO
- PPO (2017): recortar el cociente de probabilidades
- La ventaja generalizada (GAE)
- Entornos continuos: caminar, saltar, manipular
- Por qué PPO se volvió el algoritmo por defecto
- Otros métodos que vale la pena conocer: SAC, basados en modelo y AlphaZero

**Laboratorios**

- Mueve el rango de recorte de PPO y mira cuándo la política mejora estable y cuándo se derrumba
- Un caminante simulado aprende a avanzar: compara la política a las 10, 100 y 1000 iteraciones

**La idea clave:** Mejorar la política sin alejarse demasiado de la anterior.

## Parte 5 · Del laboratorio al mundo

El refuerzo fuera de los juegos: alinear modelos de lenguaje, diseñar recompensas y los límites del método.

### 11. El puente con RLHF: refuerzo con preferencias humanas

Cómo PPO se usa para ajustar un modelo de lenguaje a lo que las personas prefieren.

- El modelo de lenguaje como política: el texto es la acción
- Preferencias humanas: comparar dos respuestas
- El modelo de recompensa
- PPO con penalización KL: mejorar sin olvidar el lenguaje
- Recompensas verificables: matemática y código, la base de los modelos de razonamiento
- DPO, el ajuste con instrucciones y el resto del alineamiento están en Modelos de IA

**Laboratorios**

- Un modelo de recompensa de juguete: elige entre pares de respuestas y mira cómo aprende tus preferencias
- Mueve el peso de la penalización KL y mira cómo la política se aleja o se queda cerca del modelo original

**La idea clave:** La preferencia humana convertida en recompensa: la misma maquinaria de PPO, ahora sobre texto.

### 12. El refuerzo en el mundo: recompensas, simuladores y límites

Cuándo conviene el aprendizaje por refuerzo, cómo falla y qué hace falta para usarlo de verdad.

- *Reward hacking*: el agente que encuentra el atajo
- Moldear la recompensa sin cambiar el objetivo
- Simuladores y la brecha con la realidad
- Eficiencia de muestras: millones de intentos
- Refuerzo fuera de línea: aprender de datos ya registrados
- Casos: juegos, robótica, control de energía, recomendaciones y redes
- Cuándo no usar refuerzo: un modelo supervisado o una regla bastan

**Laboratorios**

- *Reward hacking*: diseña la recompensa de un bote de carreras y mira el atajo que encuentra el agente
- La brecha del simulador: entrena en un mundo sin fricción y prueba en uno con fricción

**La idea clave:** El agente optimiza la recompensa que le diste, no la que querías darle.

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

---

# Valor y política: las ecuaciones de Bellman

*¿Qué tan buena es cada casilla para el robot? ¿Y cada movimiento? Este capítulo define la política, el valor de un estado y el valor de una acción, y muestra la ecuación que los une: el valor de hoy es lo que se gana ahora más el valor descontado de lo que sigue.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/aprendizaje-por-refuerzo/03-valor-y-politica.html.

## La política: qué hace el agente en cada estado

Al final de la reunión de la recompensa, Teodoro pidió algo concreto: «quiero ver, casilla por casilla, qué tan buena es cada posición para el robot». Noemí sabía que la respuesta depende de una pregunta previa: ¿qué va a hacer el robot desde cada casilla? Una misma posición es excelente para un robot que sabe adónde ir y pésima para uno que camina al azar. Antes de hablar de valor hay que hablar de política.

Una **política** (*policy*), que se escribe $\pi$, es la regla que dice qué hace el agente en cada estado. Puede ser **determinista** (*deterministic policy*): en cada casilla, una sola acción, como una flecha pintada en el piso. O puede ser **estocástica** (*stochastic policy*): en cada casilla, una probabilidad para cada acción. Se escribe $\pi(a \mid s)$, «la probabilidad de elegir $a$ en el estado $s$». La política al azar del capítulo 2 es estocástica: 0,25 para cada una de las cuatro direcciones, en todas las casillas.

> **Imagínalo así.** Una política es como el manual de procedimientos de un centro de atención: para cada situación («el cliente pide un reembolso», «el sistema está caído»), dice qué hacer. Un manual rígido da una sola respuesta por situación; uno flexible permite variar. Lo importante es que cubre **todas** las situaciones, no solo la más común, porque nadie sabe cuál va a aparecer.

Eso es lo que distingue una política de un plan. El atajo «arriba, derecha, derecha, arriba, arriba, arriba, derecha» es un plan: sirve mientras todo salga como se espera. En el piso resbaloso, el robot puede terminar en una casilla que el plan no contemplaba, y ahí necesita saber qué hacer. Una política responde para las 22 casillas libres.

En el capítulo 2 aparecieron tres políticas que siguen a lo largo de este capítulo: la política **al azar**; la del **atajo**, que lleva por el pasillo del foso hacia el muelle; y la del **rodeo**, que lleva por el pasillo de arriba. Las dos últimas son deterministas, con una flecha por casilla. Ahora se trata de medir cuánto vale cada una.

## La función de valor de estado V

La **función de valor de estado** (*state-value function*) de una política $\pi$ dice, para cada estado, qué retorno espera el agente si empieza ahí y sigue la política para siempre:

$$
V^\pi(s) = \mathbb{E}_\pi\big[\,G_t \mid S_t = s\,\big]
$$

Se lee: «el **valor esperado** (*expected value*) del retorno, sabiendo que el agente está en $s$ y sigue $\pi$». El valor esperado es el promedio que saldría si el robot repitiera el viaje muchísimas veces desde esa casilla; el repaso de esa idea está en [Probabilidad](https://aaramirez.github.io/mate-probabilidad/temario.html). Como hay azar en el piso y quizá en la política, un solo viaje no basta: el valor es el promedio de todos los viajes posibles, ponderados por su probabilidad.

> **Imagínalo así.** Piensa en el precio de un departamento. No depende solo del departamento: depende de lo que hay alrededor y de adónde te lleva vivir ahí (el colegio, el transporte, el ruido). El valor de una casilla tampoco depende solo de la casilla, sino de todo lo que el robot puede esperar desde ella, dado cómo se comporta.

Para la política al azar, el valor de la base es $V(\text{C5}) = -2{,}71$: un robot que camina sin rumbo espera perder, porque casi siempre termina en una trampa. El valor de E1, junto al muelle, es 1,98; el de E3, junto al foso, −6,00. Con la política del rodeo, en cambio, $V(\text{C5}) = 1{,}75$ y $V(\text{E1}) = 9{,}39$. La misma casilla vale muy distinto según la política: el valor siempre es «valor bajo una política».

> **Laboratorio interactivo: Mapa de calor del valor de cada casilla bajo una política que tú dibujas con flechas**
>
> Elige una política de ejemplo y mira el mapa: azul donde el robot espera ganar, rojo donde espera perder, con el valor escrito en cada casilla. Después toca casillas para cambiar sus flechas (tocar dos veces la misma la hace girar; «Al azar» reparte las cuatro direcciones). Intenta superar el 1,75 de la base que logra el rodeo.
>
> Toca una casilla para elegirla; tocarla otra vez gira su flecha.
>
> Se usa en la página: https://aaramirez.github.io/aprendizaje-por-refuerzo/03-valor-y-politica.html#03-lab-1

En el laboratorio se ven tres cosas. Primero, el valor crece hacia el muelle: cuanto más cerca, menos pasos que pagar y menos descuento sobre el premio. Segundo, una sola flecha mala puede hundir a muchas casillas: si apuntas una casilla hacia el foso, se vuelven rojas también las que llevan a ella. Tercero, hay políticas que nunca llegan: si una flecha empuja contra una estantería, el robot paga −0,1 por paso para siempre, y su valor se acerca a −1, que es lo que suma ese costo con $\gamma = 0{,}9$.

## La función de valor de acción Q

El valor de estado responde «¿qué tan bueno es estar aquí?». Muchas veces la pregunta útil es otra: «¿qué tan bueno es hacer esto aquí?». La responde la **función de valor de acción** (*action-value function*), que se escribe $Q^\pi(s, a)$ y por eso se la llama **función Q**: el retorno que se espera si en el estado $s$ se elige la acción $a$, y desde ahí en adelante se sigue la política $\pi$.

$Q$ y $V$ se calculan una a partir de la otra. Si conoces $V$, el valor de una acción es lo que paga ese movimiento más el valor descontado de adonde lleva, promediado con las probabilidades del piso:

$$
Q^\pi(s, a) = \sum_{s'} p(s' \mid s, a)\,\big[\,r + \gamma\, V^\pi(s')\,\big]
$$

Y si conoces $Q$, el valor del estado es el promedio de los valores de las acciones, cada una con la probabilidad con que la política la elige: $V^\pi(s) = \sum_a \pi(a \mid s)\, Q^\pi(s, a)$.

En la base, siguiendo después el rodeo, las cuatro acciones valen: arriba 1,68, derecha 1,49, abajo 1,50 e izquierda 1,75. Derecha y abajo valen poco porque chocan con la estantería D5 o con el borde y desperdician el paso. Izquierda, la primera flecha del rodeo, es la mejor. Arriba vale casi lo mismo: subir a C4 no es mala idea si después se sigue actuando bien.

¿Para qué tener las dos? Porque $Q$ trae la decisión incorporada. Para elegir la mejor acción con $V$, el agente necesita conocer las reglas del entorno: tiene que imaginar adónde lo lleva cada acción, con qué probabilidad, y mirar el valor de cada destino. Con $Q$, basta con comparar cuatro números y quedarse con el mayor. Por eso, cuando el agente no conoce las reglas (capítulos 5 a 7), aprende $Q$.

## La ecuación de Bellman: el valor de hoy en función del de mañana

En el capítulo 2 apareció una igualdad sencilla: el retorno de hoy es la recompensa de hoy más el retorno de mañana descontado, $G_t = R_{t+1} + \gamma\, G_{t+1}$. Si se promedia esa igualdad sobre todo lo que puede pasar, se obtiene la **ecuación de Bellman** (*Bellman equation*), por Richard Bellman, que la publicó en 1957:

$$
V^\pi(s) = \sum_a \pi(a \mid s) \sum_{s'} p(s' \mid s, a)\,\big[\,r + \gamma\, V^\pi(s')\,\big]
$$

Léela de afuera hacia adentro: el valor de un estado es el promedio, sobre las acciones que elige la política, del promedio, sobre los destinos posibles, de la recompensa inmediata más el valor descontado del destino. La palabra clave es que el valor de una casilla se escribe **en función del valor de sus vecinas**. No hace falta imaginar viajes completos: basta mirar un paso adelante.

> **Imagínalo así.** ¿Cuánto vale estar en el tercer año de una carrera? Lo que te cuesta este año, más lo que vale estar en cuarto año, descontado porque está más lejos y es menos seguro. Y cuánto vale estar en cuarto se define igual, con quinto. Nadie calcula la carrera completa de una vez: cada etapa se valora a partir de la siguiente.

*Diagrama: **Los diagramas de respaldo de V y de Q.** Se leen de arriba abajo, como un paso del tiempo. A la izquierda, el valor de un estado: del estado $s$ (círculo azul) salen las acciones (puntos morados), cada una con la probabilidad que le da la política; de cada acción salen los destinos posibles (círculos), cada uno con su probabilidad. En cada destino se suma la recompensa y el valor descontado. A la derecha, el valor de una acción: el árbol empieza en una acción ya elegida, promedia sus destinos y, en cada destino, lo que hará la política después. Se llaman de respaldo (*backup diagrams*) porque el valor «sube» desde abajo hacia la raíz.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-por-refuerzo/03-valor-y-politica.html#03-diagrama-1))

Con números se ve mejor. En E1 el robot sigue la política óptima, que lo manda a la derecha, al muelle. Con 0,8 llega: paga +10 y el episodio termina, así que no hay nada más que sumar. Con 0,1 patina hacia abajo, a E2: paga −0,1 y queda en una casilla que vale 6,23. Con 0,1 patina hacia arriba, choca con el borde y se queda en E1: paga −0,1 y sigue valiendo lo mismo. La ecuación de Bellman dice:

$$
V(\text{E1}) = 0{,}8 \cdot 10 + 0{,}1 \cdot (-0{,}1 + 0{,}9 \cdot 6{,}23) + 0{,}1 \cdot (-0{,}1 + 0{,}9 \cdot 9{,}39) = 9{,}39
$$

*Diagrama: **La ecuación de Bellman con números, en E1.** De izquierda a derecha: el robot en E1 elige «derecha» y tiene tres destinos, cada uno en una caja con su recompensa (ámbar) y el valor descontado de donde termina (azul). A la derecha, cada resultado multiplicado por su probabilidad: 8,00 + 0,55 + 0,83. La suma, 9,39, es exactamente el valor de E1: la ecuación se cumple.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-por-refuerzo/03-valor-y-politica.html#03-diagrama-3))

Fíjate en que $V(\text{E1})$ aparece a los dos lados del signo igual, y $V(\text{E2})$ también depende de otras casillas. La ecuación de Bellman no es una fórmula que se calcula de una vez: es un **sistema de ecuaciones**, una por cada casilla libre. Para una política fija, son 22 ecuaciones lineales con 22 incógnitas, y hay dos maneras de resolverlas. Una es la del álgebra: escribir el sistema como matrices y resolverlo de un golpe. La otra es empezar con todos los valores en cero y aplicar la ecuación a todas las casillas una y otra vez, cada pasada con los valores de la anterior, hasta que dejan de cambiar. Cada pasada se llama **barrido** (*sweep*) y el método, **evaluación de política** (*policy evaluation*). Para la política al azar, el cambio baja de 0,01 en 29 barridos y de una milmillonésima en 154.

> **Laboratorio interactivo: Cambia una flecha de la política y mira cómo se propaga el cambio de valor**
>
> El mapa empieza con la política óptima y sus valores, que cumplen la ecuación de Bellman en cada casilla (abajo a la derecha la ves con números). Elige una casilla, cambia su flecha y pulsa «Un barrido» varias veces: el contorno rosa marca las casillas que cambiaron en ese barrido. Prueba E1 hacia la izquierda y E3 hacia la izquierda, y compara cuánto llega cada cambio a la base.
>
> Se usa en la página: https://aaramirez.github.io/aprendizaje-por-refuerzo/03-valor-y-politica.html#03-lab-2

El laboratorio muestra que la información viaja por la ecuación una casilla por barrido, desde la casilla cambiada hacia las que dependen de ella. Si E3 apunta al foso, E3 cae de 3,58 a −8,05 y arrastra a las casillas que pasan por ella (D4, E4, F3, F4, E5, F5), pero la base apenas cambia: su política la lleva por el rodeo, lejos de E3. Si E1 apunta a la izquierda, en cambio, el robot va y viene entre D1 y E1 sin entrar nunca al muelle, y el desastre llega a todas las casillas: la base baja de 1,75 a −1,12.

### Práctica (en la terminal): Resuelve la ecuación de Bellman de las dos maneras

Vas a evaluar la política al azar, el atajo y el rodeo con `almacen.py`: primero como un sistema lineal con numpy y después barrido a barrido. Entra a `refuerzo` y activa el entorno; `almacen.py` debe estar en la carpeta (lo guardaste en el capítulo 2).

1. Guarda este programa como `evaluar.py`:

```
"""Evaluar una política en la maqueta del almacén: la ecuación de Bellman resuelta de dos maneras.

1) Como un sistema de ecuaciones lineales (una ecuación por casilla), con numpy.
2) Barrido a barrido: aplicar la ecuación una y otra vez hasta que V deja de cambiar.
Usa almacen.py (en la misma carpeta). Uso: python evaluar.py
"""
import numpy as np
from almacen import Almacen

env = Almacen()
g = env.gamma

# Políticas deterministas dibujadas con flechas ASCII (^ arriba, > derecha, v abajo, < izquierda)
POLITICAS = {
    "atajo": [">>>>>P", "^###^T", "^>vT^<", "^#>>^^", "^>^#^^"],
    "rodeo": [">>>>>P", "^###^T", "^<<T^v", "^#^v^<", "^<<#^<"],
}

def matriz(dibujo):
    """Pasa un dibujo de flechas a una tabla pi[s, a] de probabilidades."""
    pi = np.zeros((env.nS, 4))
    for s in env.libres():
        pi[s, "^>v<".index(dibujo[s // env.cols][s % env.cols])] = 1.0
    return pi

def resolver(pi):
    """V = R + g P V  ->  (I - g P) V = R : una ecuación por casilla libre."""
    L = env.libres()
    i = {s: k for k, s in enumerate(L)}
    A, b = np.eye(len(L)), np.zeros(len(L))
    for s in L:
        for a in range(4):
            for p, s2, r, fin in env.P[s][a]:
                b[i[s]] += pi[s, a] * p * r
                if not fin and s2 in i:
                    A[i[s], i[s2]] -= pi[s, a] * p * g
    V = np.zeros(env.nS)
    V[L] = np.linalg.solve(A, b)
    return V

def barrer(pi, tol=1e-9):
    """Evaluación iterativa: V(s) <- sum_a pi(a|s) sum p [r + g V(s')], para todas las casillas a la vez."""
    V, barridos = np.zeros(env.nS), 0
    while True:
        nuevo = np.zeros(env.nS)
        for s in env.libres():
            nuevo[s] = sum(pi[s, a] * p * (r + (0 if fin else g * V[s2]))
                           for a in range(4) for p, s2, r, fin in env.P[s][a])
        barridos += 1
        cambio = np.abs(nuevo - V).max()
        V = nuevo
        if cambio < tol:
            return V, barridos

azar = np.zeros((env.nS, 4))
azar[env.libres()] = 0.25
V = resolver(azar)
print("Política al azar: V de cada casilla (sistema lineal)")
env.dibujar(V=V)
V2, n = barrer(azar)
print(f"Barrido a barrido: {n} barridos; diferencia máxima con el sistema lineal: {np.abs(V - V2).max():.1e}")

for nombre, dibujo in POLITICAS.items():
    pi = matriz(dibujo)
    V = resolver(pi)
    print(f"\nPolítica «{nombre}»: V(C5) = {V[env.inicio]:.2f}")
    env.dibujar(V=V)

# Q a partir de V: el valor de cada acción en C5 si después se sigue el rodeo
V = resolver(matriz(POLITICAS["rodeo"]))
print("\nQ(C5, a) siguiendo el rodeo después:")
for a, nombre in enumerate(["arriba", "derecha", "abajo", "izquierda"]):
    q = sum(p * (r + (0 if fin else g * V[s2])) for p, s2, r, fin in env.P[env.inicio][a])
    print(f"  {nombre:9} {q:6.2f}")
```

2. Córrelo:

```
# Windows
python evaluar.py

# macOS y Linux
python3 evaluar.py
```

3. Cambia una flecha del dibujo del rodeo (por ejemplo, la de E3 por `<`) y vuelve a correrlo.

**Qué observar:** la política al azar da los mismos valores que el laboratorio (C5 −2,71, E1 1,98, E3 −6,00), y los dos métodos coinciden hasta la octava cifra decimal; el barrido a barrido necesita 154 pasadas. El atajo vale 0,30 en la base y el rodeo 1,75, aunque las dos políticas dan los mismos valores en la fila de arriba: las diferencias están en las casillas del pasillo del foso, como B3 y C3, que en el atajo valen menos de cero. Los valores de Q en C5 son 1,68, 1,49, 1,50 y 1,75: el mayor es «izquierda», la primera flecha del rodeo. Aquí no hay azar, así que tus números deben coincidir con estos.

## La política óptima y la ecuación de optimalidad

Con la función de valor se pueden comparar políticas. Una política es mejor o igual que otra si su valor es mayor o igual en **todas** las casillas. Puede parecer una exigencia demasiado fuerte (¿y si una es mejor en unas casillas y otra en otras?), pero en un MDP finito siempre existe al menos una política que es mejor o igual que todas las demás en todas las casillas a la vez: la **política óptima** (*optimal policy*), $\pi_*$. Y siempre hay una óptima determinista: una flecha por casilla.

Su valor es la **función de valor óptima** (*optimal value function*), $V_*$, el mayor valor posible en cada casilla. Su función de acción es $Q_*$: el valor de hacer $a$ en $s$ y después actuar lo mejor posible. Para ellas, la ecuación de Bellman cambia en un solo punto: en lugar de promediar las acciones con la política, se elige la mejor. Es la **ecuación de optimalidad de Bellman** (*Bellman optimality equation*):

$$
V_*(s) = \max_a \sum_{s'} p(s' \mid s, a)\,\big[\,r + \gamma\, V_*(s')\,\big]
$$

$$
Q_*(s, a) = \sum_{s'} p(s' \mid s, a)\,\big[\,r + \gamma \max_{a'} Q_*(s', a')\,\big]
$$

Detrás está el **principio de optimalidad** (*principle of optimality*) de Bellman: una política óptima tiene la propiedad de que, sea cual sea el primer paso, lo que sigue también es óptimo desde donde se llegó. Si el mejor viaje desde la base pasa por A1, entonces el tramo de A1 al muelle es el mejor viaje desde A1.

*Diagrama: **La solución de la maqueta: el valor óptimo y la política óptima.** Cada casilla muestra la flecha de la política óptima y, debajo, su valor óptimo, con el azul más intenso donde el robot espera más. El valor crece de 1,75 en la base a 9,39 en E1, al lado del muelle. La política toma el rodeo: desde C5 va a la izquierda y sube por la columna A, y las casillas del pasillo del foso (C3, B3) también mandan al robot hacia la columna A. A la derecha, el valor de cada acción en la base: izquierda vale 1,75 y arriba 1,68; derecha y abajo, que chocan, valen menos.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-por-refuerzo/03-valor-y-politica.html#03-diagrama-2))

La política óptima se lee directamente de $Q_*$: en cada casilla, la acción con el mayor $Q_*$. También se puede leer de $V_*$, mirando un paso adelante con las reglas del piso: la acción cuyo destino promedio vale más. Por eso se dice que la política óptima es **codiciosa** (*greedy*) respecto de $V_*$: actuar con miopía de un paso es óptimo, siempre que el valor ya incluya todo el futuro. La miopía del agente codicioso del capítulo 1 era un problema porque sus estimaciones estaban mal, no porque mirar un paso esté mal.

Hay una diferencia importante con la ecuación de una política fija. Por el máximo, la ecuación de optimalidad no es lineal y no se resuelve con un sistema de matrices. Se resuelve por aproximaciones sucesivas, y eso es lo que hace el capítulo 4. Para la maqueta, el resultado es el mapa de la figura: $V_*(\text{C5}) = 1{,}75$, que es justo el valor del rodeo. El rodeo **es** la política óptima con el piso resbaloso.

> **En la práctica.** **El mapa para Teodoro.** Noemí le llevó la figura con $V_*$ y la política óptima. Teodoro preguntó por qué el robot sale a la izquierda si el muelle está arriba a la derecha. Noemí le mostró los cuatro valores de la base: ir a la izquierda vale 1,75 y subir, 1,68. La diferencia es pequeña porque los dos caminos son razonables, pero el de la izquierda evita del todo el pasillo del foso. Yolanda hizo una observación que cambió la conversación: en verano la zona de lavado se seca rápido y el piso patina la mitad. Noemí cambió la probabilidad a 0,1 en el laboratorio del capítulo 2: con ese piso, la política óptima vuelve al atajo. «Entonces la mejor ruta depende de la temporada», dijo Teodoro. Y preguntó lo obvio: ¿cómo se calcula la política óptima cuando cambian las reglas? Es el tema del capítulo 4.

## Por qué casi todos los algoritmos estiman V o Q

Con $V$ y $Q$ definidos, se puede ver el curso entero desde arriba. Casi todos los algoritmos de refuerzo hacen dos cosas que se alternan: **estimar** qué tan buena es la política actual (calcular o aprender $V$ o $Q$) y **mejorar** la política usando esa estimación (volverla más codiciosa respecto de sus valores). El capítulo 4 le pone nombre a ese vaivén: la iteración generalizada de política.

Lo que cambia de un algoritmo a otro es cómo se estima el valor. Si el agente conoce las reglas, puede aplicar la ecuación de Bellman directamente: es la programación dinámica del capítulo 4, una técnica que también se estudia en [Investigación de operaciones](https://aaramirez.github.io/investigacion-de-operaciones/temario.html). Si no las conoce, tiene que reemplazar el promedio sobre los destinos por la experiencia: viajes completos (Monte Carlo, capítulo 5) o un solo paso (diferencias temporales y Q-learning, capítulos 6 y 7). Cuando los estados no caben en una tabla, una red neuronal estima $Q$ (capítulo 8). Y los métodos que aprenden la política directamente (capítulos 9 y 10) igual usan una estimación de $V$ para decidir qué acciones salieron mejor de lo esperado.

*Diagrama: **Qué estima cada algoritmo del curso.** Cada fila es un método. La segunda columna dice qué estima: el valor (V o Q, en azul) o la política directamente (en morado). La tercera, si necesita conocer las reglas del entorno. La cuarta, el objetivo con el que corrige su estimación en cada paso: el promedio de Bellman, el retorno completo, la recompensa más el valor del siguiente estado, o el máximo de Q. Al pie, la forma común de todas las correcciones.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-por-refuerzo/03-valor-y-politica.html#03-diagrama-4))

Todas esas correcciones tienen la forma que apareció con el bandido en el capítulo 1: **estimación nueva = estimación vieja + tamaño del paso × (objetivo − estimación vieja)**. En el bandido, el objetivo era la recompensa. En los capítulos que vienen será el retorno de un episodio, o la recompensa más el valor descontado del estado siguiente: el lado derecho de la ecuación de Bellman. La ecuación de Bellman es, en el fondo, la definición de qué significa que una estimación de valor sea correcta, y cada algoritmo es una manera distinta de perseguir esa igualdad.

> **Un caso real.** TD-Gammon, el programa de backgammon de Gerald Tesauro (IBM, 1992), es un ejemplo limpio de esta idea. Una red neuronal estimaba el valor de cada posición del tablero: la probabilidad de ganar desde ahí. Para elegir una jugada, el programa miraba todas las jugadas legales con los dados que habían salido, calculaba el valor de la posición que dejaba cada una y elegía la mejor: exactamente la política codiciosa respecto de V, mirando un paso adelante con las reglas del juego. Toda la inteligencia estaba en la función de valor, que aprendió jugando contra sí mismo. El capítulo 6 explica el método con que la entrenó.

## La idea clave

Una **política** dice qué hace el agente en cada estado. Su **función de valor de estado** $V^\pi(s)$ es el retorno que se espera desde $s$ siguiendo la política, y su **función de valor de acción** $Q^\pi(s, a)$, el que se espera si primero se hace $a$. Las dos cumplen la **ecuación de Bellman**: el valor de un estado es la recompensa inmediata más el valor descontado de lo que sigue, promediado sobre lo que puede pasar. Para la mejor política, el promedio sobre las acciones se cambia por el máximo: es la **ecuación de optimalidad**, y la política óptima se obtiene eligiendo en cada estado la acción de mayor $Q_*$. Casi todos los algoritmos del curso son maneras de estimar $V$ o $Q$ para cumplir esa ecuación.

## Pruébate

### Pruébate

- **¿Qué diferencia hay entre $V^\pi(s)$ y $Q^\pi(s, a)$?**
  Respuesta: $V^\pi(s)$ es el retorno esperado desde $s$ siguiendo la política desde el primer paso; $Q^\pi(s, a)$ es el retorno esperado si en $s$ se hace primero la acción $a$ (sea o no la que elegiría la política) y después se sigue la política.
- **¿Por qué la misma casilla puede valer −6,00 o 3,58?**
  Respuesta: Porque el valor depende de la política: E3 vale −6,00 con la política al azar, que la lleva muchas veces al foso, y 3,58 con la política óptima, que la manda hacia arriba.
- **Con $V(\text{E2}) = 6{,}23$ y $V(\text{E1}) = 9{,}39$, ¿cuánto vale «izquierda» en E1? (Con 0,8 va a D1, que vale 8,12; con 0,1 patina hacia arriba y se queda en E1; con 0,1 patina a E2.)**
  Respuesta: 0,8·(−0,1 + 0,9·8,12) + 0,1·(−0,1 + 0,9·9,39) + 0,1·(−0,1 + 0,9·6,23) = 5,77 + 0,83 + 0,55 = 7,15. Ir a la izquierda junto al muelle cuesta más de dos puntos frente a ir a la derecha (9,39).
- **¿Por qué la ecuación de Bellman de una política fija se puede resolver como un sistema lineal y la de optimalidad no?**
  Respuesta: Porque la de una política fija solo tiene sumas y productos por números conocidos (las probabilidades de la política y del entorno); la de optimalidad tiene un máximo sobre las acciones, que no es lineal.
- **¿Por qué un agente que no conoce las reglas del entorno prefiere aprender Q y no V?**
  Respuesta: Porque para elegir la mejor acción con V necesita saber adónde lleva cada acción y con qué probabilidad; con Q le basta comparar los valores de las acciones en su estado y quedarse con el mayor.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un operador de contracción y por qué garantiza que la evaluación barrido a barrido siempre converge cuando γ < 1?
   Pista: busca «Bellman operator contraction mapping Banach».
2. ¿Por qué Richard Bellman eligió el nombre «programación dinámica»?
   Pista: busca «Bellman why dynamic programming name Wilson».
3. ¿Cómo se resuelve un MDP con programación lineal y qué relación tiene con la ecuación de optimalidad?
   Pista: busca «linear programming formulation MDP».
4. ¿Qué es la ecuación de Hamilton-Jacobi-Bellman y para qué se usa en control con tiempo continuo?
   Pista: busca «Hamilton-Jacobi-Bellman equation optimal control».
5. ¿Qué relación hay entre el principio de optimalidad y el algoritmo de Dijkstra para caminos más cortos?
   Pista: busca «Dijkstra dynamic programming principle of optimality».

## Para saber más

### Para saber más

- [Reinforcement Learning: An Introduction](http://incompleteideas.net/book/the-book-2nd.html) · Sutton y Barto, sección 3.5 a 3.8: políticas, funciones de valor y optimalidad, en inglés
- [Spinning Up: funciones de valor](https://spinningup.openai.com/en/latest/spinningup/rl_intro.html#value-functions) · las ecuaciones de Bellman explicadas con su notación, en inglés
- [Curso de David Silver](https://www.davidsilver.uk/teaching/) · las clases 2 y 3 del curso de UCL tratan los MDP y la programación dinámica, con diapositivas y videos, en inglés
- [Ecuación de Bellman](https://es.wikipedia.org/wiki/Ecuaci%C3%B3n_de_Bellman) · la ecuación en su contexto de economía y control

---

# Programación dinámica: evaluar y mejorar políticas

*Si el robot conoce las reglas del almacén, puede calcular el mejor camino sin dar un solo paso. Este capítulo presenta los dos algoritmos que lo hacen, la iteración de política y la iteración de valor, y la idea que ambos comparten y que reaparece en todo el curso: evaluar y mejorar, una y otra vez.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/aprendizaje-por-refuerzo/04-programacion-dinamica.html.

## Planificar con un modelo del entorno

Ulises Robles terminó de cargar en el simulador el plano de la maqueta: dónde están las estanterías, dónde el foso y la rampa, y la probabilidad de patinar que midió Yolanda Pinto en la zona de lavado (8 de cada 10 veces el robot va adonde quiere; 2 de cada 10 patina hacia un costado). Con eso, el simulador sabe, para cada casilla y cada orden, a qué casillas puede llegar el robot, con qué probabilidad y qué recompensa recibe. Teodoro Vidal dejó pendiente una pregunta en la última reunión: Yolanda le contó que en verano el piso patina la mitad, y con eso el mejor camino cambia. «Si las reglas cambian cada temporada, ¿cómo se recalcula el mejor camino? No quiero mandar el robot a probar».

Noemí Ferrer puede hacerlo. En el capítulo 3 escribió la ecuación de Bellman, que relaciona el valor de cada casilla con el de sus vecinas, y la de optimalidad, que define el mejor valor posible. Lo que falta es un procedimiento para resolverlas con cualquier juego de reglas y para sacar de la solución la mejor política. Ese procedimiento es el tema de este capítulo.

> **Imagínalo así.** Planear un viaje en carretera con un mapa completo y el pronóstico del tiempo es muy distinto de salir a explorar. Con el mapa en la mano, te sientas a la mesa, comparas rutas, calculas tiempos y decides antes de arrancar. No hace falta equivocarse de salida para saber que esa salida era mala: el mapa ya te lo dice.

El mapa, en refuerzo, se llama **modelo del entorno** (*model of the environment*): la descripción completa de cómo responde el mundo. Para un MDP finito como la maqueta, es la función $p(s', r \mid s, a)$ del capítulo 2, la probabilidad de llegar al estado $s'$ con recompensa $r$ si en el estado $s$ se toma la acción $a$. Usar el modelo para calcular una política sin actuar se llama **planificación** (*planning*). Y el conjunto de algoritmos que planifican resolviendo las ecuaciones de Bellman barrido tras barrido se llama **programación dinámica** (*dynamic programming*, DP), un nombre que puso Richard Bellman en los años cincuenta.

La programación dinámica no aprende de la experiencia: calcula. Por eso es la base teórica del resto del curso. Los métodos de los capítulos 5 a 7 hacen lo mismo que este capítulo, pero sin modelo, reemplazando el cálculo exacto por promedios de lo que le pasa al robot. Si quieres ver la programación dinámica aplicada a problemas de inventarios, rutas y producción, está en [Investigación de operaciones](https://aaramirez.github.io/investigacion-de-operaciones/temario.html).

*Diagrama: **Una actualización de Bellman y el modelo que necesita.** A la izquierda, un árbol que se lee de arriba abajo. Arriba, la casilla E3, al lado del foso. Debajo, la acción que toma la política óptima: arriba (punto morado). Abajo, los tres resultados posibles con su probabilidad, los mismos de la transición del capítulo 2: con 0,8 llega a E2, con 0,1 patina a la derecha, a F3 (las dos pagan −0,1), y con 0,1 patina a la izquierda y cae en el foso D3 (−10, y el episodio termina). El recuadro hace la cuenta: cada resultado aporta su probabilidad por su recompensa más el valor descontado de donde cae, y el total da 3,58. A la derecha, lo que hace posible la cuenta: el modelo, una lista de resultados posibles para cada casilla y acción, 88 listas en total.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-por-refuerzo/04-programacion-dinamica.html#04-diagrama-1))

La cuenta del diagrama es la misma que el capítulo 3 hizo en E1, ahora junto al foso: el 10 % de caer pesa −1,00 en el valor de E3. Lo que cambia es quién la hace y cuántas veces: el algoritmo la repite para cada una de las 22 casillas libres, una y otra vez, hasta que los números dejan de moverse. En Gymnasium, los entornos pequeños como FrozenLake traen su modelo a la vista, en `env.unwrapped.P`, con el mismo formato que la tabla de la derecha; el archivo `almacen.py` del capítulo 2 lo expone en `env.P`.

## Evaluación de política: aplicar Bellman hasta que no cambie

El primer problema es más modesto que encontrar la mejor política: dada una política $\pi$ cualquiera, ¿cuánto vale cada casilla si el robot la sigue? Se llama **evaluación de política** (*policy evaluation*) o **problema de predicción** (*prediction problem*).

La ecuación de Bellman para $V_\pi$ dice que el valor de una casilla es el promedio, según la política y el modelo, de la recompensa inmediata más el valor descontado de la casilla siguiente:

$$
V_\pi(s) = \sum_a \pi(a \mid s) \sum_{s', r} p(s', r \mid s, a)\,\big[r + \gamma\, V_\pi(s')\big]
$$

Son 22 ecuaciones con 22 incógnitas, una por casilla libre. Se pueden resolver como un sistema lineal, como hiciste en la práctica del capítulo 3, pero hay una forma más simple y que escala mejor: empezar con cualquier valor (por ejemplo, cero en todas partes) y usar la ecuación como una regla para actualizar. En cada pasada, cada casilla reemplaza su valor por el lado derecho de la ecuación, calculado con los valores que tienen sus vecinas en ese momento:

$$
V_{k+1}(s) \leftarrow \sum_a \pi(a \mid s) \sum_{s', r} p(s', r \mid s, a)\,\big[r + \gamma\, V_k(s')\big]
$$

Una pasada completa por todas las casillas es un **barrido** (*sweep*). Se repite hasta que el cambio más grande de un barrido, que se escribe $\Delta$ (delta mayúscula), queda por debajo de una tolerancia pequeña, por ejemplo una millonésima. Este método se llama **evaluación iterativa de política** (*iterative policy evaluation*). Está garantizado que converge al valor verdadero de la política cuando $\gamma < 1$ o cuando todos los episodios terminan.

> **Imagínalo así.** Imagina un edificio donde cada vecino quiere saber cuánto tarda en llegar al metro, y nadie tiene mapa. Cada mañana, cada uno pregunta a los vecinos de al lado su estimación y calcula la suya: «un minuto hasta su puerta más lo que ellos tardan». El primer día casi todos dicen «no sé». Pero los que viven junto a la estación sí saben, y su dato se propaga piso por piso. Después de unos días, todos los números se estabilizan en el tiempo real.

Con la política al azar (cada flecha con probabilidad un cuarto), la evaluación de la maqueta tarda 29 barridos en que ningún valor cambie más de 0,01 y 154 en bajar de una milmillonésima. El resultado es el del capítulo 3: $V_\pi(\text{C5}) = -2{,}71$. Un robot que camina al azar desde la base termina, en promedio, con un retorno descontado negativo: lo más probable es que caiga en una trampa antes de encontrar el muelle.

Hay una variante que ahorra memoria y suele converger antes: actualizar **en el lugar** (*in place*), usando el valor nuevo de una casilla en cuanto se calcula, sin esperar a terminar el barrido. Las dos versiones llegan al mismo resultado. Los laboratorios de este capítulo usan la versión con dos copias, que es más fácil de seguir con la vista, porque cada barrido usa solo los valores del barrido anterior.

## Mejora de política: elegir la acción codiciosa

Saber cuánto vale la política al azar no basta: Teodoro no quiere un robot que camine al azar. La pregunta siguiente es cómo usar esos valores para encontrar una política mejor.

La respuesta está en la función $Q$ del capítulo 3. Con el modelo y los valores $V_\pi$, se puede calcular cuánto vale, en cada casilla, tomar cada una de las cuatro acciones y después seguir con $\pi$:

$$
q_\pi(s, a) = \sum_{s', r} p(s', r \mid s, a)\,\big[r + \gamma\, V_\pi(s')\big]
$$

Si en alguna casilla hay una acción con $q_\pi(s, a)$ mayor que $V_\pi(s)$, conviene cambiar la política para tomarla: esa casilla gana valor y, como las demás dependen de ella, ninguna pierde. Hacerlo en todas las casillas a la vez, eligiendo en cada una la acción de mayor $q$, es la **mejora de política** (*policy improvement*). La política resultante es **codiciosa** (*greedy*) respecto de $V_\pi$: mira un solo paso adelante y elige lo que parece mejor.

El **teorema de mejora de política** (*policy improvement theorem*) garantiza que la política nueva es al menos tan buena como la anterior en todas las casillas. Y si la mejora no cambia nada, porque la política ya era codiciosa respecto de su propio valor, entonces su valor cumple la ecuación de optimalidad de Bellman del capítulo 3: la política es óptima.

> **Imagínalo así.** Un vendedor recorre su zona siempre en el mismo orden. Un día, con el registro de cuánto vendió en cada cliente, se pregunta en cada esquina: «si desde aquí voy primero al cliente de la izquierda y después sigo mi ruta de siempre, ¿me va mejor?». Cada vez que la respuesta es sí, cambia ese tramo. La ruta nueva nunca es peor que la vieja, porque cada cambio se hizo comparando con lo que ya sabía que pasaba.

En la maqueta, la diferencia se ve de inmediato. Si se evalúa la política al azar y se mejora una sola vez, cada una de las 22 casillas pasa de cuatro flechas repartidas a una sola, y el valor de la base sube de −2,71 a −1,01. Todavía no es la política óptima, porque la mejora se calculó con los valores de un robot que caminaba al azar. Pero ya no camina al azar: apunta hacia el muelle y lejos de las trampas.

## Iteración de política

Evaluar y mejorar se pueden encadenar. Se parte de una política cualquiera, se evalúa, se mejora, se evalúa la política nueva, se mejora otra vez, y así. Cada vuelta da una política al menos tan buena como la anterior, y como hay un número finito de políticas deterministas, en algún momento la mejora ya no cambia ninguna flecha. Ese algoritmo es la **iteración de política** (*policy iteration*), de Ronald Howard (1960).

*Diagrama: **Iteración de política.** A la izquierda, el ciclo. Se parte de la política al azar, se evalúa (azul: Bellman con la política fija, barrido tras barrido, hasta que el valor no cambia) y se mejora (morado: en cada casilla, la flecha hacia la acción de mayor valor). La flecha morada devuelve la política nueva al paso de evaluar. Si la mejora no cambió ninguna flecha, la política es óptima. A la derecha, las seis vueltas en la maqueta: cuántos barridos costó cada evaluación, cuántas flechas cambió cada mejora y cuánto vale la base, C5, con cada política.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-por-refuerzo/04-programacion-dinamica.html#04-diagrama-2))

La tabla del diagrama cuenta la historia completa. La primera mejora cambia las 22 flechas; la segunda, 7; la tercera, otras 7; después 3, 2 y ninguna. El valor de la base sube de −2,71 a −1,01, a 0,47, a 1,74 y termina en 1,75, el valor óptimo $V^*(\text{C5})$ del capítulo 3. La política final es la que ya conoces: el rodeo por el pasillo de arriba.

Fíjate en la columna de los barridos. Las flechas se arreglan en seis vueltas, pero cada evaluación completa cuesta entre 19 y 119 barridos: 363 en total. Casi todo el trabajo de la iteración de política está en evaluar con mucha precisión políticas que se van a descartar enseguida.

> **Laboratorio interactivo: Iteración de política: alterna evaluar y mejorar y cuenta cuántas vueltas hacen falta**
>
> Empieza con la política al azar y pulsa «1. Evaluar» y «2. Mejorar» por turnos: mira cómo cambian las flechas y el mapa de calor en cada vuelta, y la tabla de la derecha. Después prueba «Siempre arriba» y «Siempre abajo» como políticas iniciales. Por último, baja el control «Barridos de evaluación en cada vuelta» de «hasta converger» a 1 y pulsa «Hasta que nada cambie»: compara el total de barridos.
>
> Se usa en la página: https://aaramirez.github.io/aprendizaje-por-refuerzo/04-programacion-dinamica.html#04-lab-2

La política inicial cambia el camino, no el destino. Desde «siempre arriba», la iteración de política llega a la misma política óptima en 5 vueltas; desde «siempre abajo», que manda al robot contra la pared de abajo, tarda 9. En los tres casos, el número de vueltas es pequeño comparado con el número de políticas posibles: con 4 acciones en 22 casillas hay $4^{22}$, unos 17 billones de políticas deterministas, y el algoritmo encuentra la mejor revisando menos de diez.

## Iteración de valor

Si casi todo el costo está en evaluar, una pregunta natural es cuánto hace falta evaluar antes de mejorar. La respuesta sorprendente es que basta con un solo barrido. Si en cada casilla se hace un único paso de evaluación y se mejora en el acto, las dos operaciones se funden en una sola regla, que es la ecuación de optimalidad de Bellman usada como actualización:

$$
V_{k+1}(s) \leftarrow \max_a \sum_{s', r} p(s', r \mid s, a)\,\big[r + \gamma\, V_k(s')\big]
$$

Cada casilla toma, en lugar del promedio según una política, el valor de su mejor acción. Por ese máximo, la ecuación de optimalidad no es lineal y no se puede resolver como un sistema de ecuaciones; se resuelve por aproximaciones sucesivas, barrido tras barrido. Este algoritmo es la **iteración de valor** (*value iteration*). No mantiene una política explícita mientras trabaja: al final, cuando los valores se estabilizan, la política óptima se lee eligiendo en cada casilla la acción codiciosa.

> **Laboratorio interactivo: Iteración de valor en la cuadrícula, barrido por barrido, con el valor que se propaga desde el premio**
>
> Todas las casillas empiezan en cero. Pulsa «Un barrido» varias veces y mira cómo el azul se extiende desde el muelle hacia la base: la casilla con borde morado es la que más cambió en ese barrido. Después pulsa «Correr» para llegar al final. Mueve la probabilidad de resbalar a 0 y mira qué camino elige la política; súbela a 0,4. Prueba también una recompensa por paso de −1.
>
> Se usa en la página: https://aaramirez.github.io/aprendizaje-por-refuerzo/04-programacion-dinamica.html#04-lab-1

Lo que se ve en el laboratorio es la información viajando. En el primer barrido, solo las casillas junto al muelle saben algo: E1 pasa de 0 a 7,98, porque desde ahí la acción derecha llega al premio 8 de cada 10 veces. Las demás casillas solo ven que cada paso cuesta −0,1. En el segundo barrido, E1 sube a 8,69 y su vecina D1 se entera de que tiene al lado una casilla valiosa. Barrido a barrido, el valor del premio recorre el pasillo de arriba: A1 recién recibe la noticia en el barrido 5 (pasa de −0,34 a 1,76) y la base, C5, en el barrido 7, cuando su valor deja de bajar y empieza a subir.

En la maqueta, las flechas codiciosas dejan de cambiar en el barrido 14, aunque los valores siguen moviéndose un poco más. El cambio máximo baja de 0,01 en el barrido 23 y de una milmillonésima en el 79. Con la tolerancia de una millonésima que usa el laboratorio, la iteración de valor termina en 55 barridos; la iteración de política, con la misma tolerancia, gastó 363. Cada barrido de la iteración de valor cuesta un poco más (compara las cuatro acciones en vez de promediar según la política), pero el total es mucho menor.

> **Un caso real.** La ecuación de Bellman mueve una parte de Internet. Los routers que usan el protocolo **RIP** (*Routing Information Protocol*, protocolo de información de enrutamiento), estandarizado en el [RFC 2453](https://www.rfc-editor.org/rfc/rfc2453), calculan la distancia a cada red con el algoritmo de Bellman-Ford: cada router le pregunta a sus vecinos a qué distancia están de cada destino y se queda con «uno más la distancia del mejor vecino». Es una iteración de valor repartida entre muchas máquinas, cada una con su parte de la tabla, que se actualiza a su ritmo. Protocolos más modernos como OSPF usan otro cálculo, pero RIP todavía se enseña y se usa en redes pequeñas, y su idea de actualizar con la estimación del vecino es la misma que verás en el capítulo 6.

### Práctica (en la terminal): Iteración de política e iteración de valor con numpy

Vas a programar los dos algoritmos sobre el modelo de `almacen.py` y a medir cuánto crece el trabajo cuando crece el mundo. Necesitas la carpeta `refuerzo` con su entorno y el archivo `almacen.py` del capítulo 2.

1. Entra a la carpeta y activa el entorno:

```
# Windows
cd $HOME\refuerzo
.venv\Scripts\activate

# macOS y Linux
cd ~/refuerzo
source .venv/bin/activate
```

2. Guarda este programa como `programacion_dinamica.py`:

```
"""Programación dinámica con el modelo completo: iteración de política e iteración de valor en el almacén,
y la iteración de valor sobre lagos congelados cada vez más grandes."""
import time
import numpy as np
import gymnasium as gym
from gymnasium.envs.toy_text.frozen_lake import generate_random_map
from almacen import Almacen

def q_de_v(P, nS, nA, V, gamma):
    """q(s,a) = suma de p * (r + gamma * V(s')) sobre los resultados posibles; si termina, V(s') cuenta 0."""
    Q = np.zeros((nS, nA))
    for s in range(nS):
        for a in range(nA):
            Q[s, a] = sum(p * (r + (0 if fin else gamma * V[s2])) for p, s2, r, fin in P[s][a])
    return Q

def evaluar(P, nS, nA, pi, gamma, tol=1e-6):
    """Evaluación de política: aplica Bellman a todas las casillas hasta que nada cambie más que tol."""
    V, barridos = np.zeros(nS), 0
    while True:
        Q = q_de_v(P, nS, nA, V, gamma)
        nuevo = Q[np.arange(nS), pi]
        barridos += 1
        if np.max(np.abs(nuevo - V)) < tol:
            return nuevo, barridos
        V = nuevo

def iteracion_politica(P, nS, nA, gamma, terminales):
    pi, vueltas, total = np.zeros(nS, dtype=int), 0, 0          # empieza con "siempre arriba"
    while True:
        vueltas += 1
        V, b = evaluar(P, nS, nA, pi, gamma)
        total += b
        nueva = np.argmax(q_de_v(P, nS, nA, V, gamma), axis=1)  # mejora: la acción codiciosa
        nueva[terminales] = 0
        cambios = int(np.sum(nueva != pi))
        print(f"   vuelta {vueltas}: {b} barridos de evaluacion, {cambios} flechas cambian, V(inicio) = {V[env.inicio]:.2f}")
        if cambios == 0:
            return V, pi, vueltas, total
        pi = nueva

def iteracion_valor(P, nS, nA, gamma, tol=1e-6):
    V, barridos = np.zeros(nS), 0
    while True:
        nuevo = q_de_v(P, nS, nA, V, gamma).max(axis=1)        # Bellman de optimalidad
        barridos += 1
        if np.max(np.abs(nuevo - V)) < tol:
            return nuevo, np.argmax(q_de_v(P, nS, nA, nuevo, gamma), axis=1), barridos
        V = nuevo

env = Almacen()
terminales = [s for s in range(env.nS) if env.tipo(s) in "#PT"]
print("1) Iteracion de politica en el almacen (gamma 0.9, resbalar 0.2)")
V, pi, vueltas, total = iteracion_politica(env.P, env.nS, env.nA, env.gamma, terminales)
print(f"   estable en {vueltas} vueltas y {total} barridos")
print("2) Iteracion de valor")
V2, pi2, barridos = iteracion_valor(env.P, env.nS, env.nA, env.gamma)
print(f"   {barridos} barridos; mayor diferencia con la de politica: {np.max(np.abs(V - V2)):.1e}")
env.dibujar(V=V2)
env.dibujar(pi=pi2)

print("3) La maldicion de la dimensionalidad: iteracion de valor en lagos de N x N")
for n in [8, 16, 32, 64]:
    lago = gym.make("FrozenLake-v1", desc=generate_random_map(size=n, p=0.9, seed=1), is_slippery=True)
    P = lago.unwrapped.P
    t0 = time.time()
    V, pi, b = iteracion_valor(P, n * n, 4, 0.99, tol=1e-4)
    print(f"   {n:>2} x {n:<2} = {n * n:>5} estados: {b:>4} barridos en {time.time() - t0:6.1f} s; "
          f"probabilidad de llegar desde el inicio: {V[0]:.2f}")
```

3. Córrelo (la última línea, el lago de 64 × 64, puede tardar un minuto):

```
# Windows
python programacion_dinamica.py

# macOS y Linux
python3 programacion_dinamica.py
```

4. En `Almacen()`, cambia la probabilidad de patinar: `Almacen(resbalar=0.0)` y vuelve a correrlo.

**Qué observar:** la iteración de política, que empieza con «siempre arriba», se estabiliza en 5 vueltas (la primera mejora cambia 17 flechas; la última, ninguna) y la iteración de valor llega a los mismos valores en 55 barridos: V(C5) = 1,75 y las flechas del rodeo. El programa evalúa cada política desde cero, por eso gasta más barridos que el laboratorio, que arranca cada evaluación con el valor anterior. Sin resbalones, la política cambia al atajo junto al foso, como en el capítulo 2. En los lagos congelados de FrozenLake (que traen su modelo en `env.unwrapped.P`), el tiempo crece mucho más rápido que el lado del lago: 64 estados se resuelven en menos de un segundo y 4.096 en casi un minuto, porque hay más estados y además hacen falta más barridos para que el valor cruce el lago. Los segundos dependen del equipo.

## La iteración generalizada de política: la idea que reaparece en todo el curso

La iteración de política evalúa hasta el final y después mejora. La iteración de valor evalúa un solo barrido y mejora. Entre los dos extremos caben todas las variantes intermedias: evaluar dos barridos, o cinco, o diez, antes de cada mejora. El laboratorio de la iteración de política lo deja probar con su control de barridos, y los números de la maqueta, siempre desde la política al azar, son estos:

| Barridos de evaluación por vuelta | Vueltas | Barridos en total |
|---|---|---|
| 1 (es la iteración de valor) | 56 | 56 |
| 2 | 29 | 57 |
| 5 | 13 | 65 |
| 10 | 9 | 90 |
| hasta converger (iteración de política) | 6 | 363 |

Todas llegan a la misma política óptima. Lo que cambia es cómo se reparte el trabajo entre evaluar y mejorar.

> **Imagínalo así.** Un cocinero ajusta una receta nueva. Puede probar la sopa con mucho cuidado, anotar todo y recién después cambiar la sal. O puede probar una cucharada, echar una pizca, probar otra cucharada, echar otra pizca. Las dos maneras terminan en la misma sopa. Lo que importa es que nunca deje de hacer las dos cosas: probar para saber cómo va, y corregir según lo que probó.

Sutton y Barto llaman a esta familia **iteración generalizada de política** (*generalized policy iteration*, GPI): dos procesos que interactúan, uno que hace que el valor sea coherente con la política (evaluar) y otro que hace que la política sea codiciosa respecto del valor (mejorar). No importa cuánto avance cada uno antes de ceder el turno, ni si trabajan sobre todas las casillas o solo sobre algunas. Mientras ninguno de los dos deje de actuar, los dos convergen juntos al valor y la política óptimos.

*Diagrama: **Iteración generalizada de política.** A la izquierda, dos rectas: la azul es el conjunto de valores coherentes con la política (lo que deja la evaluación) y la morada, el de las políticas codiciosas respecto del valor (lo que deja la mejora). Cada flecha azul evalúa y lleva hasta la recta azul; cada flecha morada mejora y lleva hasta la morada. Alcanzar una meta aleja un poco de la otra, pero el zigzag se va cerrando hasta el único punto que cumple las dos: el valor y la política óptimos (verde). A la derecha, seis algoritmos del curso que siguen la misma idea, con el capítulo donde aparecen.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-por-refuerzo/04-programacion-dinamica.html#04-diagrama-3))

Esta es la idea más importante del capítulo, y el diagrama anuncia por qué. Monte Carlo (capítulo 5) evalúa promediando episodios jugados en vez de usar el modelo, y mejora igual. SARSA (capítulo 6) evalúa y mejora en cada paso del robot. Q-learning (capítulo 7) y los métodos de actor y crítico (capítulo 9) son otras formas de repartir los mismos dos trabajos. Cuando en un capítulo futuro aparezca un algoritmo nuevo, una buena pregunta para entenderlo es: ¿dónde evalúa y dónde mejora?

Hay otra libertad que la GPI permite: no hace falta barrer todas las casillas en orden. La **programación dinámica asíncrona** (*asynchronous dynamic programming*) actualiza las casillas en cualquier orden, algunas más seguido que otras, por ejemplo las que el robot visita. Mientras ninguna quede abandonada para siempre, el resultado es el mismo. Es lo que hacen los routers del caso real, cada uno a su ritmo.

## El límite: la maldición de la dimensionalidad

Si la programación dinámica encuentra la política óptima en 55 barridos, ¿por qué no se usa siempre? Por dos razones, y las dos explican la estructura del resto del curso.

La primera es que necesita el modelo completo: la lista de resultados posibles de cada estado y acción, con sus probabilidades exactas. En la maqueta, Yolanda midió la probabilidad de patinar. En el almacén real, el piso cambia según cuánto se haya lavado, la carga del robot y el desgaste de las ruedas, y nadie tiene esa tabla. Muchas veces sí existe un simulador que genera ejemplos, pero no una fórmula con todas las probabilidades. Ese es el punto de partida del capítulo 5.

La segunda razón es el tamaño. Cada barrido visita todos los estados, y el número de estados crece de forma explosiva con el número de variables que describen la situación. Bellman le puso nombre: la **maldición de la dimensionalidad** (*curse of dimensionality*).

> **Imagínalo así.** Una cerradura de bicicleta con 3 ruedas de 10 dígitos tiene 1.000 combinaciones: un ladrón paciente las prueba todas en una tarde. Con 6 ruedas son un millón; con 12, un billón. Agregar una rueda no suma diez combinaciones: las multiplica por diez. Con los estados pasa lo mismo cada vez que se agrega una variable al problema.

La maqueta tiene 30 estados porque describe un solo robot por su casilla. Si Noemí quisiera planificar los 12 robots a la vez en las 22 casillas libres, sin dos robots en la misma casilla, el estado sería la posición de los doce: más de $3 \times 10^{14}$ estados. Un barrido a mil millones de estados por segundo tardaría tres días y medio, y harían falta decenas de barridos. Y eso en la maqueta: el almacén real tiene miles de casillas.

*Diagrama: **Cuántos estados tiene cada problema.** Las barras están en escala logarítmica: cada línea vertical multiplica por diez mil millones (10¹⁰). La maqueta del almacén tiene 30 estados, el Blackjack del capítulo 5 tiene 200 y un lago congelado de 64 × 64 tiene 4.096: todos se barren en un instante. Los 12 robots a la vez en la maqueta suman unos 3 × 10¹⁴; el backgammon, unos 10²⁰, y el Go, unos 2 × 10¹⁷⁰, tan lejos que su barra se corta. A la derecha, cuánto tardaría un solo barrido a mil millones de estados por segundo: de instantáneo a tres días y medio, a miles de años y a mucho más que la edad del universo.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-por-refuerzo/04-programacion-dinamica.html#04-diagrama-4))

La programación dinámica no es inútil por eso. Es exacta, es la referencia contra la que se comparan los demás métodos y sigue siendo la herramienta correcta cuando el modelo existe y los estados caben en memoria: la planificación de inventarios, el control de algunas máquinas, la estrategia exacta de juegos pequeños. Pero para problemas grandes, el curso toma dos caminos. Los capítulos 5 a 7 quitan la necesidad del modelo: el agente aprende de su experiencia y concentra su trabajo en los estados que de verdad visita. Los capítulos 8 a 10 quitan la tabla: una red neuronal estima el valor de estados que nunca vio, a partir de los que se parecen.

> **En la práctica.** **El plan de Noemí.** Noemí corre la iteración de valor en el simulador de Ulises y le muestra a Teodoro el mapa: el robot debe tomar el rodeo por el pasillo de arriba, llega al muelle el 98,6 % de las veces y tarda 14,2 pasos en promedio. Teodoro vuelve a su pregunta: ¿y en verano? Noemí baja la probabilidad de patinar a 0,1, vuelve a calcular en menos de un segundo y le muestra el atajo junto al foso: con menos resbalones, conviene, y el valor de la base sube de 1,75 a 2,62. «Entonces el plan se recalcula cada temporada con un clic», dice Teodoro. Yolanda agrega un problema: el 0,8 de la maqueta es un promedio, y en el piso real cambia durante el día. Noemí anota la pregunta que abre el capítulo 5: ¿cómo calcular el valor sin una tabla de probabilidades, solo a partir de los viajes que el robot ya hizo?

## La idea clave

Con un modelo completo del entorno, el mejor camino se calcula sin moverse. La evaluación de política aplica la ecuación de Bellman barrido tras barrido hasta que el valor deja de cambiar. La mejora de política elige en cada estado la acción codiciosa, y el teorema de mejora garantiza que nunca empeora. La iteración de política alterna las dos hasta que ninguna flecha cambia; la iteración de valor funde las dos en un solo barrido con el máximo. Las dos son casos de la iteración generalizada de política: evaluar y mejorar, una y otra vez, hasta que ninguna de las dos cambie nada. Esa idea reaparece en cada capítulo del curso. El límite es doble: hace falta el modelo y el número de estados crece de forma exponencial con las variables del problema.

## Pruébate

### Pruébate

- **¿Qué necesita la programación dinámica que no necesitan los métodos de los capítulos 5 a 7?**
  Respuesta: El modelo completo del entorno: la probabilidad de cada estado siguiente y recompensa para cada estado y acción, p(s′, r | s, a).
- **¿Qué es un barrido y cuándo se detiene la evaluación iterativa de política?**
  Respuesta: Un barrido es una pasada que actualiza el valor de todos los estados con la ecuación de Bellman. Se detiene cuando el cambio más grande de un barrido queda por debajo de una tolerancia pequeña.
- **Si al mejorar una política ninguna acción cambia, ¿qué se puede concluir?**
  Respuesta: Que la política ya es codiciosa respecto de su propio valor; ese valor cumple la ecuación de optimalidad de Bellman, así que la política es óptima.
- **¿En qué se diferencia la regla de la iteración de valor de la de la evaluación de política?**
  Respuesta: La evaluación promedia las acciones según la política; la iteración de valor toma el máximo sobre las acciones, es decir, usa la ecuación de optimalidad de Bellman.
- **En la maqueta, la iteración de política gastó 363 barridos y la de valor 55, y las dos llegaron a la misma política. ¿Dónde se fue la diferencia?**
  Respuesta: En evaluar con mucha precisión políticas intermedias que la mejora iba a cambiar enseguida; la iteración de valor evalúa un solo barrido antes de cada mejora.
- **¿Por qué planificar 12 robots a la vez es mucho más difícil que planificar uno?**
  Respuesta: Porque el estado pasa a ser la posición de los doce, y el número de combinaciones se multiplica con cada robot: de 30 estados a más de 3 × 10¹⁴. Es la maldición de la dimensionalidad.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Por qué Richard Bellman eligió el nombre «programación dinámica», que no se refiere a programar computadoras?
   Pista: busca la autobiografía de Bellman, «Eye of the Hurricane», y la anécdota sobre el secretario de Defensa.
2. ¿Qué es la propiedad de contracción del operador de Bellman y por qué garantiza que la evaluación iterativa converge con γ < 1?
   Pista: busca «Bellman operator contraction mapping Banach fixed point».
3. ¿Cómo se resuelve un MDP con programación lineal y cuándo conviene frente a la iteración de valor?
   Pista: busca «linear programming formulation of MDP».
4. ¿Qué es un POMDP y por qué la programación dinámica se complica cuando el robot no sabe con certeza en qué casilla está?
   Pista: busca «partially observable Markov decision process belief state».
5. ¿Qué es la programación dinámica aproximada y cómo se usa en problemas de logística con millones de estados?
   Pista: busca el libro de Warren Powell, «Approximate Dynamic Programming».

## Para saber más

### Para saber más

- [Reinforcement Learning: An Introduction, capítulo 4](http://incompleteideas.net/book/the-book-2nd.html) · el capítulo de programación dinámica del libro de Sutton y Barto (2.ª ed., 2018), gratuito, en inglés
- [FrozenLake en Gymnasium](https://gymnasium.farama.org/environments/toy_text/frozen_lake/) · el entorno de la práctica, con su modelo en P, en inglés
- [RFC 2453: RIP versión 2](https://www.rfc-editor.org/rfc/rfc2453) · el estándar del protocolo de enrutamiento del caso real, en inglés
- [Spinning Up: tipos de algoritmos de refuerzo](https://spinningup.openai.com/en/latest/spinningup/rl_intro2.html) · la diferencia entre métodos con modelo y sin modelo, en inglés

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

---

# Diferencias temporales: TD(0) y SARSA

*No hace falta esperar al final para aprender: cada paso trae una predicción nueva que permite corregir la anterior. Este capítulo presenta el aprendizaje por diferencias temporales, la idea más característica del refuerzo moderno, su versión para elegir acciones, SARSA, y su eco en el cerebro.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/aprendizaje-por-refuerzo/06-diferencias-temporales.html.

## La idea de Sutton (1988): corregir una predicción con la siguiente

Ulises Robles miró los registros del simulador y le hizo a Noemí Ferrer una pregunta incómoda: «cuando un robot patina en la zona de lavado y se demora, todos sabemos en ese mismo momento que el viaje va a salir más largo. ¿Por qué el algoritmo tiene que esperar a que llegue al muelle para enterarse?». Con Monte Carlo, la respuesta es que el retorno completo no se conoce hasta el final. Pero la pregunta de Ulises apunta a algo cierto: en el momento del resbalón ya hay información nueva, y desperdiciarla es un lujo.

> **Imagínalo así.** El lunes, el pronóstico dice que el sábado va a llover con 80 % de probabilidad. El martes, el pronóstico para el mismo sábado baja a 50 %. ¿Esperas al sábado para saber si el pronóstico del lunes era bueno? No: el martes ya sabes que el del lunes estaba algo alto, porque el pronóstico del martes tiene más información. Puedes corregir el del lunes con el del martes, y el del martes con el del miércoles, sin esperar a ver el cielo del sábado.

Esa es la idea del **aprendizaje por diferencias temporales** (*temporal-difference learning*, TD): corregir una predicción con la predicción siguiente, que llega un paso después y sabe un poco más. El nombre viene de que el aprendizaje usa la diferencia entre dos predicciones hechas en momentos distintos. Richard Sutton la formalizó en 1988 en el artículo «Learning to Predict by the Methods of Temporal Differences», aunque tiene raíces anteriores, como el programa de damas de Arthur Samuel (1959), que ajustaba su evaluación de una posición según la evaluación de las posiciones que venían después.

La diferencia con Monte Carlo se ve mejor con un ejemplo del almacén. Noemí le pide al simulador que, en cada punto del camino, prediga cuánto va a durar en total un viaje.

*Diagrama: **¿Cuánto tarda el viaje?** Dos gráficas con el mismo viaje del robot, que pasa por cinco puntos: 1 sale de la base, 2 entra al pasillo, 3 cruza la zona de lavado (resbala y se demora), 4 llega al fin del pasillo y 5 llega al muelle. En cada punto, el simulador predice el tiempo total del viaje (puntos negros): 6, 6, 8, 8 y 9 minutos. A la izquierda, Monte Carlo: al terminar, corrige todas las predicciones hacia el total real, 9 minutos (flechas rosas). A la derecha, TD: en cada punto corrige la predicción anterior hacia la nueva (flechas moradas); la del punto 2 se corrige hacia 8 en cuanto el robot resbala, sin esperar a que el viaje termine.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-por-refuerzo/06-diferencias-temporales.html#06-diagrama-1))

Con TD, la predicción del punto 2 ya aprende algo en el punto 3: «me quedé corto, desde aquí suele salir más largo». Con Monte Carlo, la misma lección llega al final, junto con todas las demás. Y si el viaje no termina nunca, con TD se sigue aprendiendo igual.

## TD(0): el error de diferencia temporal

En la maqueta, la versión más simple de TD funciona así. El robot está en la casilla $S_t$, actúa según su política, recibe la recompensa $R_{t+1}$ y llega a $S_{t+1}$. En ese momento, en vez del retorno completo $G_t$ que esperaría Monte Carlo, usa como objetivo la recompensa recibida más el valor descontado de la casilla a la que llegó:

$$
V(S_t) \leftarrow V(S_t) + \alpha\,\big[R_{t+1} + \gamma\, V(S_{t+1}) - V(S_t)\big]
$$

La expresión $R_{t+1} + \gamma V(S_{t+1})$ es el **objetivo TD** (*TD target*). La diferencia entre el objetivo y la estimación actual es el **error de diferencia temporal** o **error TD** (*TD error*), que se escribe $\delta$ (delta minúscula):

$$
\delta_t = R_{t+1} + \gamma\, V(S_{t+1}) - V(S_t)
$$

Es otra vez el patrón del capítulo 1, nueva estimación = vieja + paso × (objetivo − vieja), con un objetivo que llega un paso después en lugar de al final. Si $\delta$ es positivo, las cosas salieron mejor de lo que la estimación esperaba y el valor de $S_t$ sube; si es negativo, salieron peor y baja. El número $\alpha$ (alfa) es la **tasa de aprendizaje** (*learning rate*) o **tamaño de paso** (*step size*): qué fracción del error se corrige en cada paso. Este algoritmo se llama **TD(0)**, o TD de un paso: el cero se entiende en la última sección.

Fíjate en lo que tiene de raro el objetivo: usa $V(S_{t+1})$, que es otra estimación, tan imperfecta como la que se está corrigiendo. Actualizar una estimación usando otra estimación se llama ***bootstrapping*** (de la expresión «levantarse tirando de los cordones de las propias botas»). La programación dinámica del capítulo 4 también hacía *bootstrapping*: usaba el valor de las casillas vecinas. Monte Carlo no: usaba retornos reales. TD junta lo mejor de los dos: aprende de la experiencia, como Monte Carlo, y hace *bootstrapping*, como la programación dinámica.

> **Imagínalo así.** Un aprendiz de cocina prueba la salsa a mitad de la receta y la compara con lo que, según su experiencia, debería saber a esa altura. No espera a servir el plato para ajustar la sal. Su referencia de «cómo debería saber a mitad de camino» también es una estimación, aprendida de otras veces, y mejora con cada plato que prepara.

Un ejemplo con números de la maqueta. Supón que, con la política al azar, el robot está en C4 con $V(\text{C4}) = -4{,}0$, intenta ir a la derecha, llega a D4 y recibe −0,1. La estimación de D4 es $V(\text{D4}) = -5{,}0$. Con $\gamma = 0{,}9$, el objetivo TD es $-0{,}1 + 0{,}9 \times (-5{,}0) = -4{,}6$; el error, $\delta = -4{,}6 - (-4{,}0) = -0{,}6$. Con $\alpha = 0{,}2$, el valor de C4 baja a $-4{,}0 + 0{,}2 \times (-0{,}6) = -4{,}12$. Llegar a D4, junto al foso, fue peor de lo esperado, y C4 lo registra en ese mismo paso.

> **Laboratorio interactivo: El error TD en vivo: mira cómo cada paso corrige el valor del estado anterior**
>
> Todas las casillas empiezan en cero. Pulsa «Un paso» varias veces: el recuadro muestra el objetivo TD, el error δ y el valor nuevo de la casilla que el robot acaba de dejar (borde morado). Pulsa «Caminar» para verlo andar solo, y luego «100 episodios». Mira las barras de δ: verdes cuando las cosas salen mejor de lo esperado, rojas cuando salen peor. Prueba α = 1 y α = 0,05, y cambia a la política óptima.
>
> Se usa en la página: https://aaramirez.github.io/aprendizaje-por-refuerzo/06-diferencias-temporales.html#06-lab-1

Al principio, casi todos los errores son pequeños y negativos: cada paso cuesta −0,1 y nadie sabe aún dónde está el premio. Las barras grandes aparecen cuando el robot cae en una trampa (−10, muy por debajo de lo esperado) o llega al muelle (+10). Episodio a episodio, esas sorpresas se propagan hacia atrás: la casilla que llevó a la trampa aprende que es peligrosa, y la que llevó a esa casilla lo aprende en la siguiente visita. Con la política al azar y $\alpha = 0{,}2$, el valor estimado de la base termina rondando el valor real, −2,71, pero sin quedarse quieto: con una tasa constante, cada sorpresa lo mueve un poco. Con $\alpha$ más chico el error final es menor, pero tarda más en llegar.

## Monte Carlo frente a TD: sesgo y varianza

Monte Carlo y TD(0) resuelven el mismo problema, la predicción, con objetivos distintos. Monte Carlo corrige hacia el retorno completo $G_t$; TD(0), hacia $R_{t+1} + \gamma V(S_{t+1})$. ¿Cuál es mejor?

> **Imagínalo así.** Para estimar el precio de una casa puedes esperar a que se venda y anotar el precio real, o puedes tasarla hoy comparándola con la casa vecina, que ya tiene una tasación. El precio real no tiene sesgo, pero depende de muchos azares de la venta: quién apareció ese mes, si había urgencia. La tasación del vecino es estable, pero si esa tasación estaba mal, tu estimación hereda el error.

La analogía resume el compromiso, que en estadística se llama **sesgo y varianza** (*bias and variance*). El retorno de Monte Carlo es una muestra sin sesgo del valor verdadero: su promedio es exactamente $V_\pi$. Pero suma muchas recompensas, cada una afectada por el azar de muchos pasos, así que su varianza es grande. El objetivo TD solo depende del azar de un paso (una recompensa y una transición), así que su varianza es mucho menor. A cambio, tiene sesgo: usa $V(S_{t+1})$, que al principio está mal. El sesgo va desapareciendo a medida que las estimaciones mejoran, y está demostrado que TD(0) converge al valor verdadero con una tasa de aprendizaje adecuada.

En la práctica, en muchos problemas TD aprende más rápido. El ejemplo clásico de Sutton y Barto es una **caminata aleatoria** (*random walk*) de cinco casillas, A a E, entre dos salidas. El robot empieza en el medio, en C, y en cada paso va a la izquierda o a la derecha con la misma probabilidad. Si sale por la derecha recibe +1; por la izquierda, 0. Sin descuento, el valor de cada casilla es la probabilidad de salir por la derecha: 1/6, 2/6, 3/6, 4/6 y 5/6. Al conocer el valor verdadero, se puede medir el error de cada método episodio a episodio.

> **Laboratorio interactivo: Monte Carlo frente a TD sobre el mismo entorno: cuál converge antes y con cuánto ruido**
>
> Los dos métodos aprenden con los mismos episodios, en muchas corridas independientes; las líneas gruesas son el promedio de las corridas y las finas, una sola corrida. Pulsa «Correr el experimento» con los valores de partida. Luego prueba otros α para cada método: busca el mejor de cada uno. Después cambia al almacén con la política al azar. Por último, sube los pasos n de TD a 2, 4 y 8 y mira qué le pasa a la curva al principio y al final.
>
> Se usa en la página: https://aaramirez.github.io/aprendizaje-por-refuerzo/06-diferencias-temporales.html#06-lab-2

En la caminata, con los valores del laboratorio y 100 corridas, TD(0) con $\alpha = 0{,}1$ termina con un error de 0,057 tras 100 episodios; Monte Carlo con $\alpha = 0{,}02$, con 0,085. La diferencia ya se nota a los 10 episodios: 0,13 contra 0,20. Y la línea fina de una sola corrida de Monte Carlo salta mucho más que la de TD: de corrida a corrida, su error final varía ± 0,042, contra ± 0,025 de TD. Probando varios α, el mejor TD sigue ganándole al mejor Monte Carlo. En el almacén, con la política al azar, 30 corridas de 300 episodios, la ventaja se mantiene (0,69 contra 0,85), aunque es menor: allí las recompensas de ±10 hacen que hasta un solo paso tenga bastante ruido.

TD tiene una ventaja más sutil: aprovecha la propiedad de Markov. Al actualizar C4 con el valor de D4, usa todo lo que ya se aprendió sobre D4 en otros episodios, incluso los que nunca pasaron por C4. Monte Carlo trata cada episodio por separado y no comparte nada entre estados. Si el estado no cumple bien la propiedad de Markov (si «estar en D4» no resume todo lo importante), esa ventaja se vuelve una debilidad, y Monte Carlo resulta más robusto.

> **Un caso real.** En el capítulo 3 apareció TD-Gammon, el programa de backgammon que Gerald Tesauro, de IBM, presentó en 1992: una red neuronal que estimaba la probabilidad de ganar desde cada posición y elegía la jugada que llevaba a la mejor. El método con que se entrenó es el de este capítulo. Jugando contra sí mismo, después de cada jugada corregía su estimación de la posición anterior hacia la de la posición siguiente: un error TD en cada movimiento, con trazas de elegibilidad como las de la última sección. No tenía estrategia programada por expertos. Tras cientos de miles de partidas, y más de un millón en sus versiones posteriores, jugaba al nivel de los mejores humanos, y algunas de sus aperturas, que los expertos consideraban malas, terminaron adoptadas por los profesionales. Dos décadas después, DQN y AlphaGo partieron de la misma idea.

## SARSA: control *on-policy* paso a paso

TD(0) predice el valor de una política. Para controlar, es decir, para encontrar una buena política, se aplica el mismo razonamiento que en el capítulo 5: sin modelo, hay que estimar $Q$ y no $V$, y hay que explorar. Con eso, la regla de TD se traslada directamente a los pares de estado y acción:

$$
Q(S_t, A_t) \leftarrow Q(S_t, A_t) + \alpha\,\big[R_{t+1} + \gamma\, Q(S_{t+1}, A_{t+1}) - Q(S_t, A_t)\big]
$$

Para hacer esta actualización hacen falta cinco piezas: el estado $S_t$, la acción $A_t$, la recompensa $R_{t+1}$, el estado siguiente $S_{t+1}$ y la acción siguiente $A_{t+1}$. Sus iniciales le dan el nombre al algoritmo: **SARSA**. Lo propusieron Gavin Rummery y Mahesan Niranjan en 1994, y el nombre corto se lo puso Sutton poco después.

*Diagrama: **El nombre es la receta.** Las cinco piezas de un paso de SARSA, en orden de izquierda a derecha: la casilla actual (azul, S = C4), la acción elegida (morado, A = derecha), la recompensa (ámbar, R = −0,1), la casilla a la que llegó (azul, S′ = D4) y la acción que el robot va a tomar en D4 (morado, A′ = derecha). Debajo, la regla: Q(S, A) se corrige hacia la recompensa más el valor descontado de Q(S′, A′). La acción A′ se elige con la misma política ε-codiciosa que está aprendiendo y de verdad se ejecuta en el paso siguiente.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-por-refuerzo/06-diferencias-temporales.html#06-diagrama-3))

El algoritmo completo es corto. Al empezar cada episodio se elige la primera acción con la política ε-codiciosa respecto de $Q$. En cada paso, el robot ejecuta la acción, observa la recompensa y el estado siguiente, elige la acción siguiente con la misma política ε-codiciosa, actualiza $Q(S, A)$ con la regla y pasa a la acción que acaba de elegir. Si el estado siguiente es final, el objetivo es solo la recompensa. Como la política es ε-codiciosa respecto de $Q$, cada actualización de $Q$ cambia también la política: evaluar y mejorar ocurren en cada paso, la versión más fina de la iteración generalizada de política del capítulo 4.

SARSA es ***on-policy***: aprende el valor de la política que está siguiendo, con su exploración incluida. La acción $A_{t+1}$ del objetivo es la que de verdad va a tomar, incluso cuando es una de las acciones al azar del ε. Por eso, el valor que aprende SARSA incluye el costo de sus propios errores de exploración. El capítulo 7 cambia una sola pieza de esta regla, y con eso obtiene un algoritmo *off-policy*, Q-learning; allí se verá cuándo esa pieza hace una diferencia importante.

> **Laboratorio interactivo: SARSA en la cuadrícula: el robot aprende a moverse explorando con su propia política**
>
> Pulsa «Un episodio» un par de veces y mira el recorrido (ámbar): al principio el robot camina casi al azar. Pulsa «Entrenar 100 episodios» y mira cómo aparecen las flechas. Luego «Entrenar» hasta 3.000 y compara la curva con la línea verde de la política óptima. Cambia a «Tabla Q» para ver los cuatro valores de cada casilla. Reinicia y prueba ε = 0, ε = 0,3 y α = 0,5.
>
> Se usa en la página: https://aaramirez.github.io/aprendizaje-por-refuerzo/06-diferencias-temporales.html#06-lab-3

Con ε = 0,1 y α = 0,1, SARSA aprende rápido en la maqueta. A los 50 episodios, la política codiciosa todavía no llega bien al muelle; a los 100, ya toma el rodeo y, jugada sin explorar, llega el 98,7 % de las veces, con 17 de las 22 casillas apuntando como la política óptima. Tras 3.000 episodios coinciden 21 de 22. Mientras entrena, el retorno por episodio ronda 8, algo por debajo de los 8,36 de la política óptima: es el precio de seguir explorando una vez de cada diez.

Las otras configuraciones enseñan algo. Con ε = 0 (sin explorar), SARSA se queda con el primer camino que funciona: llega al muelle casi siempre, pero por una ruta más larga, y su retorno medio se estanca cerca de 7,3. Con α = 0,5, cada paso corrige la mitad del error, y una sola caída en una trampa cambia mucho los valores: la política se vuelve inestable y, en algunos tramos del entrenamiento, se olvida del camino.

### Práctica (en la terminal): TD(0) frente a Monte Carlo y SARSA en el almacén, con numpy

Vas a repetir la carrera de la caminata aleatoria con varios α y a entrenar SARSA en `almacen.py`. Necesitas la carpeta `refuerzo` con su entorno y el archivo `almacen.py` del capítulo 2.

1. Entra a la carpeta y activa el entorno:

```
# Windows
cd $HOME\refuerzo
.venv\Scripts\activate

# macOS y Linux
cd ~/refuerzo
source .venv/bin/activate
```

2. Guarda este programa como `td_sarsa.py`:

```
"""TD(0) frente a Monte Carlo en la caminata de 5 casillas, y SARSA en el almacén."""
import numpy as np
from almacen import Almacen

# 1) La caminata: casillas 1-5 (A-E), terminales 0 y 6, empieza en 3 (C), +1 solo al salir por la derecha.
REAL = np.arange(7) / 6.0

def caminata(rng):
    S, R, s = [3], [], 3
    while s not in (0, 6):
        s += 1 if rng.random() < 0.5 else -1
        S.append(s)
        R.append(1.0 if s == 6 else 0.0)
    return S, R

def experimento(metodo, alfa, corridas=100, episodios=100):
    errores = np.zeros(episodios)
    for c in range(corridas):
        rng = np.random.default_rng(c)
        V = np.full(7, 0.5)
        V[0] = V[6] = 0.0
        for k in range(episodios):
            S, R = caminata(rng)
            if metodo == "TD":                       # corrige en cada paso con la estimación siguiente
                for t in range(len(R)):
                    V[S[t]] += alfa * (R[t] + V[S[t + 1]] - V[S[t]])
            else:                                     # Monte Carlo: espera al final y usa el retorno real
                G = 0.0
                for t in reversed(range(len(R))):
                    G = R[t] + G
                    V[S[t]] += alfa * (G - V[S[t]])
            errores[k] += np.sqrt(np.mean((V[1:6] - REAL[1:6]) ** 2))
    return errores / corridas

print("1) Caminata de 5 casillas: error medio (100 corridas) a los 10, 50 y 100 episodios")
for metodo, alfa in [("TD", 0.05), ("TD", 0.1), ("TD", 0.15), ("MC", 0.01), ("MC", 0.02), ("MC", 0.04)]:
    e = experimento(metodo, alfa)
    print(f"   {metodo} alfa {alfa:<5} {e[9]:.3f}  {e[49]:.3f}  {e[99]:.3f}")

# 2) SARSA en el almacén: aprende Q(s, a) siguiendo su propia política epsilon-codiciosa.
env = Almacen()
rng = np.random.default_rng(42)
Q = np.zeros((env.nS, env.nA))
ALFA, EPS = 0.1, 0.1

def elegir(s):
    if rng.random() < EPS:
        return int(rng.integers(env.nA))
    mejores = np.flatnonzero(Q[s] == Q[s].max())
    return int(rng.choice(mejores))

s, _ = env.reset(seed=42)
retornos = []
for episodio in range(1, 3001):
    s, _ = env.reset()
    a, G, fin = elegir(s), 0.0, False
    while not fin:
        s2, r, terminado, truncado, _ = env.step(a)
        G += r
        if terminado:
            Q[s, a] += ALFA * (r - Q[s, a])             # después de un final no hay Q(S', A')
        else:
            a2 = elegir(s2)
            Q[s, a] += ALFA * (r + env.gamma * Q[s2, a2] - Q[s, a])
            s, a = s2, a2
        fin = terminado or truncado
    retornos.append(G)
    if episodio in (100, 300, 1000, 3000):
        print(f"2) SARSA, episodio {episodio}: retorno medio de los ultimos 100 = {np.mean(retornos[-100:]):.2f}")

pi = np.argmax(Q, axis=1)
print("   Politica codiciosa aprendida:")
env.dibujar(pi=pi)
llega = 0
for k in range(2000):
    s, _ = env.reset(seed=10_000 + k)
    fin = False
    while not fin:
        s, r, terminado, truncado, _ = env.step(int(pi[s]))
        fin = terminado or truncado
    llega += env.tipo(s) == "P"
print(f"   Sin explorar, llega al premio en {llega / 20:.1f} % de 2.000 episodios")
```

3. Córrelo (tarda menos de un minuto):

```
# Windows
python td_sarsa.py

# macOS y Linux
python3 td_sarsa.py
```

**Qué observar:** en la caminata, TD con α = 0,1 llega a un error de 0,057 a los 100 episodios, y el mejor Monte Carlo de la lista (α = 0,02) a 0,085: los mismos números del laboratorio, porque el problema es el mismo. Con α = 0,05, TD tarda más al principio (0,175 a los 10 episodios) pero termina mejor (0,036); con α grande, aprende rápido y se queda temblando. En el almacén, SARSA pasa de un retorno medio de 2,76 en los primeros 100 episodios a unos 8,5 a los 300, y la política codiciosa toma el rodeo por el pasillo de arriba y llega al muelle el 98,5 % de las veces. El robot de `almacen.py` usa el azar de numpy, distinto del de los laboratorios, así que los números de SARSA no coinciden exactamente con los del navegador.

## *n* pasos y trazas de elegibilidad: entre TD y Monte Carlo

TD(0) mira un paso adelante y después confía en la estimación; Monte Carlo mira hasta el final y no confía en nada. Entre los dos hay una familia entera de métodos. El **retorno de *n* pasos** (*n-step return*) suma las recompensas reales de los siguientes $n$ pasos y recién ahí usa la estimación:

$$
G_{t:t+n} = R_{t+1} + \gamma R_{t+2} + \dots + \gamma^{n-1} R_{t+n} + \gamma^n\, V(S_{t+n})
$$

Con $n = 1$ es el objetivo de TD(0). Con $n$ tan grande que se llega al final del episodio, es el retorno completo de Monte Carlo. El **TD de *n* pasos** (*n-step TD*) usa este objetivo, con la única molestia de tener que esperar $n$ pasos para actualizar cada estado.

*Diagrama: **Cuánto mira cada método.** Cuatro diagramas de respaldo en una tabla de dos por dos. En las columnas, la profundidad: a la izquierda, un paso y después la estimación (*bootstrapping*); a la derecha, hasta el final del episodio. En las filas, el ancho: arriba, una sola trayectoria muestreada, sin modelo; abajo, todas las ramas posibles, con el modelo. TD está arriba a la izquierda; Monte Carlo, arriba a la derecha; la programación dinámica, abajo a la izquierda; y la búsqueda exhaustiva de todas las ramas hasta el final, abajo a la derecha. La flecha de *n* pasos recorre todo el camino entre TD y Monte Carlo.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-por-refuerzo/06-diferencias-temporales.html#06-diagrama-2))

¿Cuál $n$ conviene? Depende del problema, y el laboratorio de Monte Carlo frente a TD lo deja probar. En la caminata de cinco casillas, con episodios cortos, gana $n = 1$: subir $n$ acerca la curva a la de Monte Carlo. En el almacén, con la política al azar y $\alpha = 0{,}1$, aparece el compromiso típico: con $n = 8$ el error baja mucho más rápido al principio (1,54 a los 30 episodios, contra 2,30 de TD(0)), porque la noticia de una trampa viaja ocho casillas de una vez; pero termina con más ruido (1,19 a los 300 episodios, contra 0,69). En problemas más grandes, los valores intermedios de $n$ suelen ser los mejores.

> **Imagínalo así.** Cuando caminas por la arena, cada paso deja una huella que el viento va borrando. Si de repente encuentras una moneda, las huellas más frescas, las de los últimos pasos, son las que más claramente te llevaron hasta ahí; las viejas, ya medio borradas, tuvieron menos que ver. Las trazas de elegibilidad son esas huellas: cuando llega una sorpresa, se reparte el crédito entre los estados recientes, más a los más frescos.

Hay otra forma de ir de TD a Monte Carlo sin esperar $n$ pasos. Cada estado visitado deja una **traza de elegibilidad** (*eligibility trace*): una marca que sube cuando el estado se visita y se desvanece un poco en cada paso, multiplicada por $\gamma\lambda$, donde $\lambda$ (lambda) es un número entre 0 y 1. Cuando aparece un error TD, se corrigen todos los estados a la vez, cada uno en proporción a su traza. El método se llama **TD(λ)** (*TD lambda*). Con $\lambda = 0$, la traza se borra enseguida y solo se corrige el último estado: es TD(0), y de ahí el cero del nombre. Con $\lambda = 1$, las trazas no se borran (salvo por γ) y el resultado equivale a Monte Carlo. TD-Gammon usaba TD(λ), y existe también una versión para el control, SARSA(λ).

## El error TD en el cerebro: la dopamina como señal de sorpresa

En los años ochenta y noventa, el neurocientífico Wolfram Schultz registró la actividad de neuronas de **dopamina** (*dopamine*), un mensajero químico del cerebro, en monos que aprendían una tarea simple: se encendía una luz y, un par de segundos después, recibían un poco de jugo. Lo que encontró no encajaba con la idea de que la dopamina es «la sustancia del placer».

*Diagrama: **Una neurona de dopamina responde a la sorpresa.** Tres registros de la actividad de una neurona en el tiempo, de izquierda a derecha. Arriba, antes de aprender: el jugo llega sin aviso y la neurona responde con un pico. En el medio, después de aprender que la luz anuncia el jugo: el pico aparece con la luz y desaparece cuando llega el jugo, que ya era esperado. Abajo, cuando la luz se enciende pero el jugo no llega: la actividad cae por debajo de lo normal justo en el momento en que el jugo debía llegar. A la derecha, la lectura de cada caso como error TD: positivo, casi cero y negativo.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-por-refuerzo/06-diferencias-temporales.html#06-diagrama-4))

Antes del aprendizaje, la neurona se activaba con el jugo. Después, se activaba con la luz, y ya no con el jugo. Y si la luz aparecía pero el jugo no, la actividad caía justo cuando el jugo debía llegar. En 1997, Schultz, Peter Dayan y Read Montague publicaron en *Science* la interpretación: esas neuronas no señalan la recompensa, sino la **diferencia entre la recompensa recibida y la esperada**. Es el error TD de este capítulo. La luz trae una predicción nueva de jugo, mejor que la anterior (δ positivo); el jugo esperado no sorprende (δ cercano a cero); el jugo que falta es peor de lo previsto (δ negativo).

La coincidencia es notable porque el algoritmo vino primero: Sutton y Barto lo desarrollaron como teoría del aprendizaje animal y como método de computación, y los registros neuronales le dieron una base biológica después. Hoy la **hipótesis del error de predicción de la recompensa** (*reward prediction error hypothesis*) es una de las teorías más estudiadas de la neurociencia del aprendizaje. Es una simplificación, y la investigación ha encontrado matices, pero la idea central sigue en pie: el cerebro, como TD, aprende de la sorpresa.

> **En la práctica.** **Aprender durante el viaje.** Noemí cambia el entrenamiento del simulador de Monte Carlo a SARSA, y la diferencia se nota de inmediato: los robots simulados mejoran durante cada viaje, no al final, y la política útil aparece en un centenar de episodios en lugar de miles. Ulises queda conforme: con TD podría, más adelante, aprender incluso en tareas que no terminan, como mantener a los doce robots repartidos por el almacén todo el turno. Teodoro, en cambio, mira la curva de entrenamiento y pregunta por qué el retorno se queda en 8 si la política óptima da 8,36. Noemí le explica que el robot sigue probando caminos al azar una vez de cada diez, y que eso le cuesta. «¿Y no puede aprender el mejor camino mientras explora, sin pagar por explorar?», pregunta Teodoro. Puede, con un cambio pequeño en la regla de SARSA: es el capítulo 7.

## La idea clave

El aprendizaje por diferencias temporales corrige una predicción con la siguiente, en cada paso, sin esperar el resultado final. Su señal es el error TD, δ = R + γ·V(S′) − V(S): positivo si las cosas salieron mejor de lo esperado, negativo si salieron peor. Actualizar una estimación con otra estimación es el *bootstrapping*, y le da a TD menos varianza que Monte Carlo a cambio de un sesgo que desaparece al aprender. SARSA lleva la misma idea al control: corrige Q(S, A) con la acción que de verdad va a tomar, así que aprende el valor de la política que sigue, exploración incluida. Los métodos de *n* pasos y las trazas de elegibilidad cubren todo el camino entre TD y Monte Carlo. Y la dopamina del cerebro parece transportar una señal muy parecida al error TD.

## Pruébate

### Pruébate

- **¿Cuál es el objetivo de la actualización de TD(0) y en qué se diferencia del de Monte Carlo?**
  Respuesta: TD(0) usa la recompensa del paso más el valor descontado del estado siguiente, R + γ·V(S′); Monte Carlo usa el retorno completo G hasta el final del episodio.
- **¿Qué significa *bootstrapping* y cuáles de los métodos vistos lo usan?**
  Respuesta: Actualizar una estimación usando otra estimación. Lo usan la programación dinámica y TD; Monte Carlo no, porque usa retornos reales.
- **El robot está en una casilla con V = 2,0, recibe −0,1 y llega a una casilla con V = 3,0. Con γ = 0,9 y α = 0,5, ¿cuánto vale δ y cuál es el valor nuevo?**
  Respuesta: El objetivo es −0,1 + 0,9 × 3,0 = 2,6; δ = 2,6 − 2,0 = 0,6; el valor nuevo es 2,0 + 0,5 × 0,6 = 2,3.
- **¿Por qué el objetivo de TD tiene menos varianza que el de Monte Carlo?**
  Respuesta: Porque depende del azar de un solo paso (una recompensa y una transición), mientras que el retorno de Monte Carlo suma el azar de todos los pasos hasta el final.
- **¿Qué significan las letras de SARSA y por qué el algoritmo es *on-policy*?**
  Respuesta: Estado, acción, recompensa, estado siguiente y acción siguiente. Es *on-policy* porque la acción siguiente del objetivo se elige con la misma política ε-codiciosa que se está aprendiendo y de verdad se ejecuta.
- **En el experimento de Schultz, ¿qué hace la neurona de dopamina cuando la luz se enciende pero el jugo no llega, y qué error TD corresponde?**
  Respuesta: Su actividad cae por debajo de lo normal en el momento en que debía llegar el jugo; corresponde a un error TD negativo, un resultado peor de lo esperado.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es SARSA esperado (*Expected SARSA*) y por qué reduce la varianza respecto de SARSA?
   Pista: busca la sección 6.6 del libro de Sutton y Barto.
2. ¿Qué es el entrenamiento por lotes de TD y por qué converge a la estimación de «equivalencia de certeza»?
   Pista: busca «batch TD(0) certainty-equivalence estimate».
3. ¿Qué diferencia hay entre las trazas de elegibilidad acumulativas, las de reemplazo y las «holandesas»?
   Pista: busca «accumulating replacing dutch traces true online TD(lambda)».
4. ¿Qué es el refuerzo distribucional y qué encontraron en 2020 al comparar sus predicciones con neuronas de dopamina?
   Pista: busca «distributional reinforcement learning dopamine Nature 2020».
5. ¿Qué es el modelo de Rescorla-Wagner del condicionamiento clásico y qué fenómenos explica el modelo TD que aquel no explica?
   Pista: busca «Rescorla-Wagner model second-order conditioning TD model».

## Para saber más

### Para saber más

- [Reinforcement Learning: An Introduction, capítulos 6, 7 y 12](http://incompleteideas.net/book/the-book-2nd.html) · TD, métodos de n pasos y trazas de elegibilidad en el libro de Sutton y Barto (2.ª ed., 2018), gratuito, en inglés
- [Learning to Predict by the Methods of Temporal Differences](https://link.springer.com/article/10.1007/BF00115009) · el artículo de Sutton de 1988 en la revista Machine Learning, en inglés
- [TD-Gammon](https://en.wikipedia.org/wiki/TD-Gammon) · la historia del programa de Tesauro y su influencia en el backgammon, en inglés
- [Temporal difference learning](https://en.wikipedia.org/wiki/Temporal_difference_learning) · resumen de TD con la sección sobre la dopamina y sus referencias, en inglés

---

# Q-learning

*SARSA aprende el valor de lo que el robot hace, tropiezos incluidos. Q-learning aprende el valor de lo mejor que podría hacer, aunque todavía esté explorando. Este capítulo arma la regla de Watkins celda por celda, la pone a prueba junto a un acantilado y muestra por qué la tabla deja de servir cuando el mundo crece.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/aprendizaje-por-refuerzo/07-q-learning.html.

## La regla de actualización de Watkins (1989)

Con SARSA, el robot de la maqueta aprendió a llegar al muelle sin conocer las reglas del piso. Teodoro Vidal quedó conforme a medias. «Me dices que el robot aprende el valor de lo que hace mientras explora», le dijo a Noemí Ferrer. «Pero en el piso no va a explorar: va a hacer lo mejor que sepa. ¿No puede aprender directamente eso, lo mejor, aunque en el simulador siga probando cosas?».

Puede. La respuesta es el algoritmo más conocido del refuerzo tabular: **Q-learning** (*Q-learning*, aprendizaje Q), propuesto por Chris Watkins en su tesis doctoral de 1989 en la Universidad de Cambridge, «Learning from Delayed Rewards» (aprender de recompensas diferidas). La idea cabe en una línea y es una pequeña variante de SARSA, pero cambia qué aprende el agente.

> **Imagínalo así.** Piensa en un repartidor nuevo que, para conocer la ciudad, a veces se desvía por calles que no conoce. Al final del día anota en su libreta cuánto tarda cada tramo. Si en una esquina se desvió por curiosidad, no anota «desde aquí tardo lo que tardé desviándome»: anota «desde aquí tardo lo que tardaría por el mejor camino que conozco». Sus paseos le sirven para llenar la libreta, pero la libreta describe la ruta buena, no los paseos.

Recuerda la **función de valor de acción** (*action-value function*) del capítulo 3: $Q(s, a)$ es el retorno que se espera si en el estado $s$ se toma la acción $a$ y después se sigue una política. Q-learning guarda una estimación de $Q$ para cada par (casilla, acción) y la corrige después de cada paso con esta regla:

$$
Q(S, A) \leftarrow Q(S, A) + \alpha \left[ R + \gamma \max_{a'} Q(S', a') - Q(S, A) \right]
$$

Se lee así. El robot estaba en la casilla $S$, tomó la acción $A$, recibió la recompensa $R$ y quedó en $S'$. Entre corchetes está el **error de diferencia temporal** (*TD error*) del capítulo 6: lo que acaba de ver, $R + \gamma \max_{a'} Q(S', a')$, menos lo que creía, $Q(S, A)$. La **tasa de aprendizaje** α (*learning rate*, alfa) dice qué fracción de ese error se corrige: con α = 0,1, la estimación se mueve un 10 % hacia el objetivo. El **factor de descuento** γ (*discount factor*, gamma) es el del capítulo 2: 0,9 en la maqueta.

La única diferencia con SARSA está en cómo se mira adelante. SARSA usa $Q(S', A')$, el valor de la acción $A'$ que el robot de verdad va a tomar en $S'$. Q-learning usa $\max_{a'} Q(S', a')$, el valor de la **mejor** acción en $S'$ según la tabla, la vaya a tomar o no. Es la ecuación de optimalidad de Bellman del capítulo 3 convertida en una corrección con muestras: en lugar de promediar sobre todas las casillas a las que se puede resbalar, como hacía la iteración de valor del capítulo 4, usa la única que de verdad ocurrió.

*Diagrama: **Un paso de Q-learning.** Arriba, los cuatro movimientos de cada paso, de izquierda a derecha: elegir una acción con ε-codicioso (rosa, porque a veces explora), observar la recompensa R y la casilla siguiente S′ (ámbar), mirar en la fila de S′ el mejor valor de la tabla (morado, la política codiciosa) y corregir una sola celda, Q(S, A) (azul, el valor). Abajo, el ejemplo con números de la primera vez que el robot llega al premio desde E1: la celda Q(E1, →) pasa de 0 a 1,00, y tras unas 50 visitas ronda 9,3, cerca del óptimo 9,39.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-por-refuerzo/07-q-learning.html#07-diagrama-1))

El ejemplo del diagrama muestra cómo se propaga el valor. La primera vez que el robot llega al premio desde E1, la tabla está en cero: el objetivo es 10 (el premio termina el episodio, así que no hay «después») y la celda $Q(E1, \rightarrow)$ sube de 0 a 1,00. La próxima vez que el robot pase por D1 y vaya a la derecha, el objetivo ya incluye ese 1,00 de E1: el valor empezó a correr hacia atrás, una casilla por vez, desde el premio hasta la base de carga. En la corrida de referencia (semilla 42), la celda $Q(E1, \rightarrow)$ vale 1,90 tras la segunda visita, 6,11 tras la décima y 9,27 tras la quincuagésima. El valor óptimo, el que calculó la iteración de valor, es 9,39.

Watkins y Peter Dayan demostraron en 1992 que Q-learning **converge** a los valores óptimos $Q^*$ con dos condiciones: que el agente siga visitando todos los pares (casilla, acción) una y otra vez, y que α vaya bajando con el tiempo a un ritmo adecuado. En la práctica se usa un α fijo y pequeño, y la tabla queda oscilando cerca de $Q^*$.

## *Off-policy*: aprender la política codiciosa explorando con ε

El capítulo 5 presentó dos maneras de aprender. Un método **en la política** (*on-policy*) aprende el valor de la misma política con la que actúa. Un método **fuera de la política** (*off-policy*) aprende el valor de una política distinta de la que usa para moverse. Para hablar con precisión hacen falta dos nombres:

- La **política de comportamiento** (*behavior policy*) es la que genera la experiencia: la que de verdad mueve al robot. En los dos algoritmos es **ε-codiciosa** (*ε-greedy*): casi siempre la mejor acción de la tabla y, con probabilidad ε, una al azar.
- La **política objetivo** (*target policy*) es la que se está evaluando y mejorando: aquella cuyo valor describe la tabla.

SARSA es *on-policy*: su política objetivo es la misma ε-codiciosa con la que explora, así que su tabla incluye el costo de los pasos al azar. Q-learning es *off-policy*: su política objetivo es la **codiciosa pura** (*greedy*), la que siempre toma la mejor acción, aunque el robot explore. El $\max$ de la regla es justamente eso: «supón que desde $S'$ en adelante ya no exploro».

*Diagrama: **La misma experiencia, dos objetivos.** Arriba, una experiencia junto al acantilado: el agente está en C3, va a la derecha, recibe −1 y queda en D3. A la izquierda, SARSA (verde azulado): sortea la acción que de verdad tomará en D3 y, si el azar elige bajar al acantilado, su objetivo es muy negativo; aprende el valor de la política que sigue, tropiezos incluidos. A la derecha, Q-learning (morado): usa el mejor valor de D3, como si nunca fuera a explorar. Abajo, las dos definiciones: política de comportamiento (rosa, la que mueve al agente) y política objetivo (morado, la que se evalúa).* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-por-refuerzo/07-q-learning.html#07-diagrama-2))

Que la experiencia venga de una política y el aprendizaje sea sobre otra tiene una consecuencia práctica enorme: la experiencia puede venir **de cualquier parte**. El robot puede explorar al azar, seguir las rutas que Yolanda Pinto programó a mano o repetir viajes de hace un mes, y Q-learning sigue aprendiendo el valor de la política codiciosa. El capítulo 5 mostró que Monte Carlo fuera de la política necesitaba corregir con **muestreo de importancia** (*importance sampling*), multiplicando cocientes de probabilidades. Q-learning de un paso no lo necesita, porque el $\max$ no depende de qué acción tomó la política de comportamiento en $S'$. Esa libertad es la que el capítulo 8 aprovecha para guardar experiencias viejas en una memoria y volver a usarlas.

> **Laboratorio interactivo: Q-learning en la cuadrícula: la tabla Q y las flechas de la política cambian episodio a episodio**
>
> Pulsa «Un paso» varias veces y lee abajo la cuenta de cada corrección: solo cambia una celda por paso. Después pulsa «Entrenar» y mira cómo los triángulos se tiñen de azul desde el premio hacia la base de carga. Cambia a «Política codiciosa y máx Q» para ver las flechas. Toca una casilla para comparar sus cuatro valores aprendidos con los óptimos. ¿En qué episodio la tabla ya conoce el rodeo?
>
> Toca una casilla para ver sus cuatro celdas de la tabla.
>
> Se usa en la página: https://aaramirez.github.io/aprendizaje-por-refuerzo/07-q-learning.html#07-lab-1

## La tabla Q, celda por celda

La **tabla Q** (*Q-table*) de la maqueta tiene una fila por casilla libre y una columna por acción: 22 × 4 = 88 celdas. Al principio todas valen 0, y el robot, que elige la mejor con empates al azar, se mueve como si no supiera nada. Así lo vive en sus primeros episodios, con α = 0,1, γ = 0,9 y ε = 0,1:

- **Episodio 1.** Por pura suerte llega al premio en 15 pasos. Toca 15 celdas: catorce bajan a −0,01 (el castigo del paso por la fracción α) y una, $Q(E1, \rightarrow)$, sube a 1,00.
- **Episodios 2 a 5.** Llega una vez más, cae dos veces en una trampa y en el quinto agota los 100 pasos sin terminar. Ya tocó 73 de las 88 celdas, casi todas con valores pequeños y negativos.
- **Episodio 50.** Si dejara de explorar y siguiera la tabla, llegaría al premio solo el 38 % de las veces: cerca de la base, la tabla aún lo hace ir y venir entre C4 y C3.
- **Episodio 100.** La política codiciosa ya toma **el rodeo** por el pasillo de arriba y llega el **95,7 %** de las veces.
- **Episodio 300 en adelante.** Llega el **98,4 %**, igual que la política óptima. En 18 de las 22 casillas, la flecha coincide con la de $\pi^*$; las otras cuatro son casillas que el robot casi nunca visita y donde la diferencia entre acciones es pequeña.

Que una flecha difiera de la óptima en una casilla que nadie visita no cuesta nada, y Q-learning lo sabe a su manera: corrige solo lo que ve. Por la misma razón, la tabla aprendida es buena **sobre el camino** y aproximada lejos de él. Si alguien pusiera al robot en B3, una casilla que casi no recorrió, sus valores serían menos confiables que los de C5.

Hay un detalle que confunde al principio. Mientras entrena, el retorno medio por episodio ronda 7,7 a 8,5, por debajo del 8,39 de la política óptima que se pierde cuando el robot explora y cae alguna vez en una trampa. La política que la tabla describe es mejor que la que el robot muestra mientras aprende. Es exactamente lo que pidió Teodoro.

### Práctica (en la terminal): Q-learning a mano en el almacén

Vas a programar Q-learning con numpy sobre la cuadrícula del almacén (`almacen.py`, del capítulo 2) y ver cómo la tabla aprende el rodeo sin mirar nunca `env.P`. Entra a `refuerzo` y activa el entorno:

```
# Windows
cd $HOME\refuerzo
.venv\Scripts\activate

# macOS y Linux
cd ~/refuerzo
source .venv/bin/activate
```

1. Guarda este programa como `q_almacen.py`, en la misma carpeta que `almacen.py`:

```
"""Q-learning en el almacén: la tabla Q se llena con la experiencia, sin mirar env.P."""
import numpy as np
from almacen import Almacen

env = Almacen()
rng = np.random.default_rng(42)
alfa, gamma, epsilon = 0.1, env.gamma, 0.1
Q = np.zeros((env.nS, env.nA))

def elegir(s):
    """epsilon-codicioso: a veces al azar; si no, la mejor de la tabla (empates al azar)."""
    if rng.random() < epsilon:
        return int(rng.integers(env.nA))
    mejores = np.flatnonzero(Q[s] == Q[s].max())
    return int(rng.choice(mejores))

def evaluar(Q, episodios=2000):
    """Fracción de episodios que llegan al premio siguiendo la tabla sin explorar."""
    prueba, llega = Almacen(), 0
    prueba.reset(seed=7)
    for _ in range(episodios):
        s, _ = prueba.reset()
        while True:
            s, r, terminado, truncado, _ = prueba.step(int(Q[s].argmax()))
            if terminado or truncado:
                llega += r > 0
                break
    return llega / episodios

env.reset(seed=42)
for episodio in range(1, 501):
    s, _ = env.reset()
    while True:
        a = elegir(s)
        s2, r, terminado, truncado, _ = env.step(a)
        objetivo = r if terminado else r + gamma * Q[s2].max()   # la regla de Watkins
        Q[s, a] += alfa * (objetivo - Q[s, a])
        s = s2
        if terminado or truncado:
            break
    if episodio in (10, 50, 100, 200, 500):
        print(f"Episodio {episodio:3d}: max Q(C5) = {Q[env.inicio].max():5.2f} | la tabla sin explorar llega al premio el {evaluar(Q):.1%}")

print("\nPolitica aprendida (la accion de mayor Q en cada casilla):")
env.dibujar(pi=Q.argmax(axis=1))
print("\nmax Q de cada casilla (comparalo con V* del capitulo 4):")
env.dibujar(V=Q.max(axis=1))
```

2. Córrelo (tarda menos de un minuto):

```
# Windows
python q_almacen.py

# macOS y Linux
python3 q_almacen.py
```

3. Sigue la columna del porcentaje: cuántas veces llega al premio la política codiciosa a medida que entrena. Después mira las flechas de la base de carga (C5) y del pasillo de arriba.

**Qué observar:** a los 10 episodios, la tabla sin explorar casi nunca llega (1,8 %); a los 50, el 23 %; a los 100 ya toma el rodeo y llega el 95 %, y a los 500, en las 2.000 pruebas, siempre. El máximo de Q en C5 termina en 1,73, muy cerca de V\*(C5) = 1,75, y la columna A y la fila 1 se parecen mucho a la tabla de V\* del capítulo 4. En cambio, la columna E, por donde el rodeo no pasa, quedó a medio aprender: E2 vale 2,84 frente a 6,23, y su flecha apunta a una estantería. Q-learning aprende bien lo que recorre. Fíjate en la línea del objetivo: si el episodio terminó, no hay «después», y el objetivo es solo la recompensa. Los números exactos no coinciden con el laboratorio, porque numpy usa otro generador de azar que MundoRL, y pueden cambiar con otra versión de numpy; la forma de la curva y el rodeo, sí.

### Las tres perillas: α, γ y ε

Q-learning tiene tres números que hay que elegir antes de entrenar, y cada uno cambia algo distinto. Conviene probarlos uno por uno en la maqueta, con 300 episodios y varias semillas:

- **α, la tasa de aprendizaje.** Con α = 0,01, cada experiencia mueve la tabla un 1 % y, en 300 episodios, la política codiciosa llega al premio apenas el 21 % de las veces. Con α = 1, cada paso reemplaza el valor anterior por lo último que vio; en un piso resbaloso, un solo resbalón cambia la celda de golpe, y la política llega el 68 %. Entre 0,1 y 0,5 está la zona buena.
- **ε, la exploración.** Explorar más casi no cambia la calidad de la tabla en la maqueta, pero sí lo que cuesta aprender: con ε = 0,5, la política aprendida llega el 98 %, pero mientras entrena el robot gana 2,5 por episodio en lugar de 7,2. Con ε = 0 también aprende, porque el piso resbaloso lo desvía por su cuenta; en un mundo sin azar, un agente que nunca explora se queda con lo primero que le funcionó, como el agente codicioso del bandido del capítulo 1.
- **γ, el descuento.** Cambia el problema, no solo la velocidad: con γ = 0,5, el premio, a once pasos, vale desde la base 10 · 0,5¹⁰ ≈ 0,01, y lo que guía al robot es no caer. Con γ = 0,99, los valores crecen y tardan más en asentarse.

> **Laboratorio interactivo: Mueve la tasa de aprendizaje, γ y ε y mira la curva de recompensa por episodio**
>
> Cada combinación entrena 8 corridas de 300 episodios y dibuja la media, frente a la referencia punteada. Prueba α = 0,01 y α = 1, después ε = 0 y ε = 0,5, y por último γ = 0,5. Mira dos cosas a la vez: la curva (lo que gana el robot mientras aprende) y las flechas de la derecha (lo que aprendió). ¿Cuándo es buena la tabla aunque la curva quede baja?
>
> Se usa en la página: https://aaramirez.github.io/aprendizaje-por-refuerzo/07-q-learning.html#07-lab-3

## El acantilado: SARSA camina seguro, Q-learning camina al borde

Ulises Robles, que mantiene el simulador del almacén, propuso una prueba que muestra la diferencia entre los dos algoritmos sin ambigüedad: el **acantilado** (*cliff walking*) del libro de Sutton y Barto, que Gymnasium trae como `CliffWalking-v1`. Es una cuadrícula de 4 × 12 sin azar: el agente sale de la esquina inferior izquierda y debe llegar a la inferior derecha. Cada paso cuesta −1. Entre las dos esquinas, la fila de abajo es un acantilado: caer cuesta −100 y devuelve al inicio.

> **Imagínalo así.** Dos alumnos aprenden a caminar por el borde de un muelle con los ojos vendados una de cada diez veces. El primero piensa: «el camino más corto es por el borde, y si camino bien no me caigo». El segundo piensa: «sé que una de cada diez veces voy a dar un paso a ciegas, así que me alejo del agua». Si nunca más se vendaran los ojos, el primero tendría razón. Mientras sigan vendándoselos, el segundo se moja menos.

El camino más corto va pegado al acantilado: 13 pasos, −13. Con α = 0,5, ε = 0,1 y γ = 1, durante 500 episodios y en promedio de 100 corridas, pasa esto:

- **Q-learning aprende el camino del borde.** Su tabla describe la política codiciosa, que nunca da pasos al azar, y para ella el borde es lo mejor: en las 100 corridas, la ruta aprendida tiene 13 pasos. Pero el robot que entrena sí da pasos al azar, y cada uno que apunta hacia abajo desde el borde lo hace caer. Entre los episodios 401 y 500 gana **−50,0** por episodio de media.
- **SARSA aprende un camino seguro.** Su tabla incluye los pasos al azar que va a dar, así que las casillas pegadas al acantilado valen poco: en tres de cada cuatro corridas aprende a subir hasta la fila de arriba y recorrerla, 17 pasos. Casi no cae y gana **−26,2** por episodio.

*Diagrama: **El acantilado y las dos rutas.** La cuadrícula de 4 × 12, con el inicio abajo a la izquierda, la meta abajo a la derecha y el acantilado (rojo) entre los dos. La línea morada continua es la ruta que aprende Q-learning: sube una fila y va pegada al borde, 13 pasos. La línea verde azulada punteada es la de SARSA: sube hasta la fila de arriba, 17 pasos. La flecha rosa marca un paso al azar desde el borde, que cae al acantilado. Abajo, lo que gana cada uno por episodio mientras explora.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-por-refuerzo/07-q-learning.html#07-diagrama-3))

¿Cuál está bien? Los dos, porque responden preguntas distintas. Si el robot va a explorar siempre, o si en el piso real habrá errores parecidos a los pasos al azar (una rueda que patina, un sensor que falla), la política de SARSA es la prudente. Si el entrenamiento ocurre en el simulador y en el piso el robot actuará sin explorar, la de Q-learning es la mejor. Si ε baja a 0 con el tiempo, los dos terminan en el borde. Entre los dos hay una variante intermedia, **SARSA esperado** (*Expected SARSA*), muy usada en la práctica.

> **Laboratorio interactivo: El acantilado: SARSA y Q-learning lado a lado, con la ruta que aprende cada uno**
>
> Pulsa «Entrenar» y mira las dos rutas ámbar: arriba la de SARSA, abajo la de Q-learning. Sigue las curvas: ¿cuál gana más mientras entrena? Después lleva ε a 0 y entrena de nuevo, y luego a 0,3. Con una sola corrida hay ruido: usa «Otra semilla» para ver si el resultado se repite.
>
> Se usa en la página: https://aaramirez.github.io/aprendizaje-por-refuerzo/07-q-learning.html#07-lab-2

### Práctica (en la terminal): SARSA y Q-learning en el acantilado de Gymnasium

Vas a entrenar los dos algoritmos en `CliffWalking-v1` durante 500 episodios, 20 veces cada uno, y a dibujar en la terminal la ruta que aprende cada uno. Usa la carpeta `refuerzo` con el entorno activado, como en la práctica anterior.

1. Guarda este programa como `acantilado.py`:

```
"""SARSA frente a Q-learning en CliffWalking-v1 (el acantilado de Gymnasium)."""
import numpy as np
import gymnasium as gym

alfa, gamma, epsilon, episodios, corridas = 0.5, 1.0, 0.1, 500, 20

def entrenar(metodo, semilla):
    env = gym.make("CliffWalking-v1")
    rng = np.random.default_rng(semilla)
    Q = np.zeros((env.observation_space.n, env.action_space.n))

    def elegir(s):
        if rng.random() < epsilon:
            return int(rng.integers(4))
        return int(rng.choice(np.flatnonzero(Q[s] == Q[s].max())))

    retornos = []
    for ep in range(episodios):
        s, _ = env.reset(seed=semilla * 1000 + ep)
        a, total = elegir(s), 0
        while True:
            s2, r, terminado, truncado, _ = env.step(a)
            total += r
            a2 = elegir(s2)
            if metodo == "sarsa":
                siguiente = Q[s2, a2]          # la accion que de verdad va a tomar
            else:
                siguiente = Q[s2].max()        # la mejor, la tome o no
            Q[s, a] += alfa * (r + gamma * (0 if terminado else siguiente) - Q[s, a])
            s, a = s2, a2
            if terminado or truncado:
                break
        retornos.append(total)
    return Q, np.array(retornos)

def ruta(Q):
    """Recorre la politica codiciosa desde el inicio (fila 3, columna 0) y dibuja el camino."""
    mapa = [list("." * 12) for _ in range(3)] + [list("S" + "C" * 10 + "G")]
    movs = [(-1, 0), (0, 1), (1, 0), (0, -1)]
    f, c, pasos = 3, 0, 0
    while (f, c) != (3, 11) and pasos < 50:
        df, dc = movs[int(Q[f * 12 + c].argmax())]
        f, c = min(3, max(0, f + df)), min(11, max(0, c + dc))
        pasos += 1
        if mapa[f][c] == ".":
            mapa[f][c] = "o"
    return pasos, "\n".join("".join(fila) for fila in mapa)

for metodo in ("sarsa", "q"):
    resultados = [entrenar(metodo, k) for k in range(1, corridas + 1)]
    ultimos = np.mean([ret[-100:].mean() for _, ret in resultados])
    pasos, dibujo = ruta(resultados[0][0])
    nombre = "SARSA" if metodo == "sarsa" else "Q-learning"
    print(f"{nombre}: recompensa media por episodio (ultimos 100, explorando) = {ultimos:.1f}")
    print(f"Ruta codiciosa de la primera corrida: {pasos} pasos")
    print(dibujo, "\n")
```

2. Córrelo (uno o dos minutos):

```
# Windows
python acantilado.py

# macOS y Linux
python3 acantilado.py
```

3. Compara los dos dibujos: las `o` marcan la ruta, `C` el acantilado, `S` el inicio y `G` la meta.

**Qué observar:** SARSA gana unos −26 por episodio y aprende la ruta de 17 pasos por la fila de arriba (las `o` dan la vuelta lejos del acantilado); Q-learning gana unos −50 y aprende la de 13 pasos, pegada a la fila de las `C`. Son casi exactamente las cifras de MundoRL (−26,2 y −50,0). Es la misma comparación del laboratorio, con el entorno estándar que usan los artículos. Las cifras pueden variar un poco con otra versión de numpy o Gymnasium.

## Doble Q-learning y la sobreestimación

El $\max$ que hace poderoso a Q-learning tiene un costo escondido. Cuando las estimaciones de la tabla tienen ruido, y al principio siempre lo tienen, el máximo de varias estimaciones ruidosas tiende a ser **mayor** que el máximo de los valores verdaderos. Si cinco acciones valen en realidad 0 y cada estimación tiene un error al azar, la más alta de las cinco casi siempre tendrá un error positivo. Q-learning toma esa más alta como si fuera cierta y la propaga hacia atrás. El fenómeno se llama **sesgo de maximización** (*maximization bias*) y produce **sobreestimación** (*overestimation*) de los valores.

> **Imagínalo así.** Diez amigos estiman, cada uno por su cuenta, cuánto cuesta arreglar un auto. Ninguno sabe mucho, así que unos dicen de más y otros de menos. Si preguntas «¿cuál es la estimación más alta?», casi siempre escucharás una cifra exagerada, aunque en promedio acierten. Ahora imagina que eliges al taller más barato según la estimación de un amigo y le preguntas el precio a otro: el error del primero ya no infla la respuesta del segundo.

Sutton y Barto lo muestran con un mundo diminuto. Desde un estado A hay dos acciones: ir a la derecha termina con recompensa 0; ir a la izquierda lleva, también con 0, a un estado B con diez acciones, todas con una recompensa al azar de media −0,1. Ir a la izquierda es malo en promedio. Pero al principio, entre diez acciones de B, alguna tuvo por suerte un resultado positivo, el $\max$ la elige y Q-learning cree que B vale más que 0. En promedio de 1.000 corridas, con ε = 0,1, Q-learning llega a ir a la izquierda el 94 % de las veces hacia el episodio 23, y tarda cientos de episodios en corregirse.

La solución de Hado van Hasselt (2010) es el **doble Q-learning** (*double Q-learning*): mantener **dos tablas**, $Q_1$ y $Q_2$, y en cada paso actualizar una sola, elegida al azar. La tabla que se actualiza elige cuál es la mejor acción en $S'$, y la otra dice cuánto vale:

$$
Q_1(S, A) \leftarrow Q_1(S, A) + \alpha \left[ R + \gamma\, Q_2\!\left(S', \arg\max_{a'} Q_1(S', a')\right) - Q_1(S, A) \right]
$$

Como el ruido de una tabla no tiene que ver con el de la otra, la acción que parece mejor por suerte en $Q_1$ no tiene por qué estar inflada en $Q_2$. Para actuar se usa la suma de las dos. En el mundo diminuto, doble Q-learning apenas pasa del 50 % de los primeros episodios, cuando todo es azar, y baja al 8 % hacia el episodio 300, cerca del 5 % que corresponde a explorar.

> **Laboratorio interactivo: La sobreestimación: Q-learning y doble Q-learning en un mundo de dos estados**
>
> El laboratorio promedia 1.000 corridas de cada algoritmo y dibuja qué fracción elige la izquierda en cada episodio. Mueve el número de acciones de B: con 1 acción, ¿queda algo que sobreestimar? Con 20, ¿cuánto sube el pico de Q-learning?
>
> Se usa en la página: https://aaramirez.github.io/aprendizaje-por-refuerzo/07-q-learning.html#07-lab-4

La sobreestimación no es un detalle de laboratorio. En la maqueta casi no se nota, porque hay pocas acciones y muchas visitas, pero cuando la tabla se reemplaza por una red neuronal que estima valores con error en todas partes, el sesgo crece. El capítulo 8 vuelve sobre esta idea: la mejora llamada **doble DQN** es la misma de van Hasselt aplicada a redes.

## El límite de la tabla: cuando hay millones de estados

La tabla de la maqueta tiene 88 celdas. Ulises hizo la cuenta para el almacén de verdad. Si el piso se divide en una cuadrícula de 60 × 40, hay 2.400 casillas, y una tabla por robot tendría 9.600 celdas: todavía cabe. Pero un robot no puede decidir bien sin saber dónde están los otros once, y el estado conjunto de doce robots tiene 2.400¹² combinaciones, unas 10⁴⁰. Ni toda la memoria del mundo alcanzaría para la tabla, y ni en mil años de simulación se visitaría una fracción de sus celdas.

Es la **maldición de la dimensionalidad** (*curse of dimensionality*) del capítulo 4, ahora con una cara nueva. La programación dinámica sufría porque tenía que **barrer** todos los estados. Q-learning no barre, pero sufre igual porque tiene que **visitar** cada estado varias veces para aprender su fila, y no aprende nada de un estado que nunca vio, aunque sea casi idéntico a uno conocido.

*Diagrama: **Cuántos estados hay.** Barras en escala logarítmica: cada raya vertical es un factor de 10²⁰. La maqueta del almacén (22 casillas) y el acantilado (48) casi no se ven. CartPole, el péndulo del capítulo 8, cortado en diez tramos por cada uno de sus cuatro números, da 10.000 estados. El backgammon tiene unos 10²⁰ y el go, unos 10¹⁷⁰. Una pantalla de Atari no cabe en la escala.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-por-refuerzo/07-q-learning.html#07-diagrama-4))

El problema tiene dos partes:

1. **Memoria.** Una celda por estado no escala. Con estados que son números continuos, como el ángulo de un péndulo, ni siquiera hay una cantidad finita de celdas: habría que cortar cada número en tramos, y los tramos finos multiplican las celdas mientras los gruesos pierden precisión.
2. **Generalización** (*generalization*). La tabla trata cada estado como una isla. Si el robot aprendió que acercarse al foso por la izquierda es peligroso, nada de eso pasa a la casilla de al lado. Una persona generaliza sin pensarlo: dos situaciones parecidas suelen tener valores parecidos.

La salida es reemplazar la tabla por una **función** con pocos parámetros que, dado un estado, devuelva una estimación de $Q$: una suma ponderada de rasgos del estado o, cuando eso no alcanza, una red neuronal. Eso se llama **aproximación de funciones** (*function approximation*), y con ella Q-learning pasa a llamarse DQN. Las redes neuronales se tratan en [Aprendizaje profundo](https://aaramirez.github.io/aprendizaje-profundo/temario.html); el capítulo 8 cuenta qué hace falta para que aprendan con recompensas sin volverse inestables.

> **Un caso real.** En 1993, Justin Boyan y Michael Littman publicaron Q-routing, una forma de enrutar paquetes en una red de computadoras con Q-learning. Cada enrutador guarda, para cada destino y cada vecino, una estimación del tiempo que tardará un paquete en llegar si lo manda por ese vecino: una tabla Q donde los estados son destinos y las acciones son vecinos. Cuando manda un paquete, el vecino le devuelve su propia mejor estimación, y el enrutador corrige su tabla con la misma regla de Watkins. En simulaciones con mucho tráfico, Q-routing aprendió a desviar paquetes por caminos menos congestionados y entregó más rápido que el enrutamiento por el camino más corto, que manda todo por la misma ruta aunque se sature. Con poco tráfico, el camino más corto seguía siendo igual o mejor: la exploración también tiene su costo.

> **En la práctica.** **El rodeo, aprendido explorando.** Noemí le mostró a Teodoro la tabla del laboratorio después de 300 episodios: la política codiciosa toma el rodeo y llega el 98 % de las veces, aunque el robot del simulador seguía dando un paso al azar de cada diez. Teodoro preguntó por qué la curva de entrenamiento queda por debajo de esa cifra. «Porque la curva mide al alumno que todavía tropieza a propósito; la tabla describe al robot que va a salir al piso», respondió Noemí. Yolanda se quedó con el acantilado: para los robots que pasan junto a la rampa, prefiere una política estilo SARSA, que cuenta con que una rueda puede patinar. Ulises cerró con la cuenta de los doce robots y sus 10⁴⁰ estados: la tabla sirve para la maqueta, no para el almacén. El siguiente paso es reemplazarla por una red.

## La idea clave

Q-learning corrige después de cada paso una sola celda de la tabla, $Q(S, A)$, hacia la recompensa recibida más el **mejor** valor de la casilla siguiente, $R + \gamma \max_{a'} Q(S', a')$. Ese $\max$ lo hace *off-policy*: el agente puede explorar con ε-codicioso, o aprender de experiencia ajena, y la tabla igual describe la política codiciosa. En el almacén aprende el rodeo en unos 100 episodios. Junto al acantilado, aprende el camino del borde, que es el mejor si no se explora pero el más caro mientras se explora; SARSA, *on-policy*, aprende uno más seguro. El $\max$ sobre estimaciones ruidosas sobreestima, y el doble Q-learning lo corrige con dos tablas. La tabla no escala ni generaliza: el capítulo siguiente la reemplaza por una red. Aprender el valor de la mejor acción aunque el agente todavía esté explorando.

## Pruébate

### Pruébate

- **¿Qué diferencia hay entre el objetivo de SARSA y el de Q-learning?**
  Respuesta: SARSA usa R + γ·Q(S′, A′), con la acción A′ que el agente de verdad va a tomar (que puede ser al azar). Q-learning usa R + γ·máx Q(S′, a′), el valor de la mejor acción de la tabla, la tome o no.
- **En E1 la tabla vale Q(E1, →) = 1,90. El robot va a la derecha, llega al premio (+10) y el episodio termina. ¿Cuánto vale la celda después, con α = 0,1?**
  Respuesta: 1,90 + 0,1·(10 − 1,90) = 1,90 + 0,81 = 2,71. Como el episodio terminó, el objetivo es solo la recompensa, 10.
- **¿Qué son la política de comportamiento y la política objetivo en Q-learning?**
  Respuesta: La de comportamiento es la que mueve al agente y genera la experiencia: ε-codiciosa. La objetivo es la que la tabla evalúa: la codiciosa pura, que siempre toma la acción de mayor Q.
- **¿Por qué Q-learning gana menos que SARSA en el acantilado mientras entrena, si aprende el camino más corto?**
  Respuesta: Porque su ruta va pegada al acantilado y el agente que entrena sigue dando pasos al azar con probabilidad ε; cada paso al azar hacia abajo lo hace caer (−100). SARSA cuenta con esos pasos y aprende una ruta alejada del borde.
- **¿Por qué el máximo de varias estimaciones ruidosas tiende a sobreestimar?**
  Respuesta: Porque entre varias estimaciones con errores al azar, la más alta suele ser la que tuvo el error positivo más grande. Q-learning toma ese máximo como si fuera el valor real y lo propaga hacia atrás.
- **¿Qué dos problemas tiene una tabla Q cuando el mundo crece?**
  Respuesta: La memoria (una celda por estado y acción: imposible con 10⁴⁰ estados o con estados continuos) y la falta de generalización (lo aprendido en un estado no pasa a los estados parecidos que nunca visitó).

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué son las condiciones de Robbins y Monro sobre la tasa de aprendizaje y por qué la demostración de Watkins y Dayan las necesita?
   Pista: busca «Robbins-Monro step size conditions Q-learning convergence».
2. ¿Qué es Q(λ) de Watkins y por qué corta las trazas de elegibilidad cada vez que el agente toma una acción al azar?
   Pista: busca «Watkins Q(lambda) cut traces exploratory action».
3. ¿Qué es Dyna-Q y cómo combina Q-learning con un modelo del entorno que el agente aprende sobre la marcha?
   Pista: busca «Dyna-Q Sutton 1990 planning».
4. ¿Qué es la exploración de Boltzmann (softmax) y en qué se diferencia de ε-codicioso al elegir acciones?
   Pista: busca «Boltzmann exploration softmax action selection temperature».
5. ¿Qué es el enrutamiento por estado de enlace (OSPF) y por qué las redes reales no usan Q-routing?
   Pista: busca «OSPF link state routing Dijkstra».

## Para saber más

### Para saber más

- [Q-learning](https://link.springer.com/article/10.1007/BF00992698) · el artículo de Watkins y Dayan (1992) con la demostración de convergencia, en inglés
- [Learning from Delayed Rewards](https://www.cs.rhul.ac.uk/~chrisw/thesis.html) · la tesis de Chris Watkins (1989), donde nació Q-learning, en inglés
- [Double Q-learning](https://papers.nips.cc/paper/2010/hash/091d584fced301b442654dd8c23b3fc9-Abstract.html) · el artículo de Hado van Hasselt (2010) sobre la sobreestimación, en inglés
- [Cliff Walking](https://gymnasium.farama.org/environments/toy_text/cliff_walking/) · la documentación del acantilado en Gymnasium, en inglés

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

---

# El puente con RLHF: refuerzo con preferencias humanas

*El mismo PPO que equilibra un péndulo ajusta los asistentes de conversación. Este capítulo muestra cómo: un modelo de lenguaje visto como política, una recompensa aprendida de comparaciones humanas, una penalización para no olvidar el lenguaje y, desde 2024, recompensas que un programa puede verificar.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/aprendizaje-por-refuerzo/11-puente-con-rlhf.html.

## El modelo de lenguaje como política: el texto es la acción

La pregunta de Teodoro Vidal quedó flotando hasta la reunión siguiente. Los supervisores del almacén usan un asistente de texto para consultar el estado de los pedidos y las rutas de los robots, y el folleto del proveedor dice que su modelo «se ajustó con PPO a partir de preferencias humanas». ¿Es el mismo PPO del robot? Noemí Ferrer contestó que sí, línea por línea, y que para verlo había que hacer un solo cambio de mirada: tratar al modelo de lenguaje como una política.

Un **modelo de lenguaje** (*language model*) es una red que, dado un texto, da la probabilidad de cada **token** (*token*) siguiente: un pedazo de palabra, una palabra corta o un signo. Para escribir una respuesta, sortea un token con esas probabilidades, lo agrega al texto y repite, hasta un token especial de fin. Cómo se entrenan estas redes con miles de millones de textos está en [Modelos de IA](https://aaramirez.github.io/modelos-de-ia/temario.html); aquí importa la correspondencia con el refuerzo:

- El **estado** es la pregunta más lo que el modelo ya escribió.
- La **acción** es el siguiente token. Hay tantas acciones posibles como tokens tiene el vocabulario: decenas de miles.
- La **política** es la propia red: $\pi_\theta(\text{token} \mid \text{texto})$, una salida softmax como la del capítulo 9, solo que mucho más grande.
- El **episodio** es la respuesta completa.
- La **recompensa** llega al final, cuando la respuesta está terminada: 0 en cada token y un puntaje para el conjunto.

> **Imagínalo así.** Es como un cocinero que prepara un plato paso a paso, ingrediente por ingrediente, y solo al final un comensal le dice cuánto le gustó. Cada ingrediente es una acción; el plato es el episodio; la nota del comensal, la recompensa. Para mejorar, el cocinero tiene que adivinar cuáles de sus decisiones explican la nota.

Es el problema de asignación de crédito del capítulo 1 en su forma más pura: un puntaje para una secuencia de cientos de acciones. Y la transición es determinista: el estado siguiente es el texto anterior más el token elegido, sin piso resbaloso ni péndulo que se cae. Todo el azar está en la política.

*Diagrama: **El modelo de lenguaje como política.** Arriba, el estado (la pregunta más lo ya escrito) entra a la red, que da la probabilidad de cada token siguiente; se sortea uno, «atajo», que se agrega al texto y forma el estado siguiente (flecha rosa). Abajo, el episodio completo, token a token, y una sola recompensa al final.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-por-refuerzo/11-puente-con-rlhf.html#11-diagrama-1))

¿Por qué hace falta refuerzo? Un modelo entrenado solo para predecir el siguiente token en textos de internet aprende a continuar textos, no a ayudar: ante una pregunta puede responder con otra pregunta, inventar una cita o seguir escribiendo una lista. Se lo puede ajustar con ejemplos de buenas respuestas, pero escribir la respuesta ideal a cada pregunta es caro, y muchas cualidades de una buena respuesta, como el tono o el nivel de detalle justo, son más fáciles de reconocer que de escribir. El refuerzo permite optimizar lo que la gente **reconoce** como bueno.

## Preferencias humanas: comparar dos respuestas

El problema es la recompensa. En CartPole, el entorno daba +1 por cada paso en pie; aquí nadie sabe escribir una fórmula para «buena respuesta». La salida fue preguntarles a las personas, pero no con una nota. Las notas absolutas son ruidosas: un 7 de un evaluador es un 5 de otro, y el mismo evaluador cambia de escala a lo largo del día. En cambio, ante dos respuestas a la misma pregunta, casi todos coinciden más en **cuál prefieren**.

La idea de aprender una recompensa a partir de comparaciones la mostraron en 2017 Paul Christiano y sus colegas de OpenAI y DeepMind. Una figura simulada de MuJoCo aprendió a dar una voltereta hacia atrás sin que nadie escribiera la recompensa: personas miraban pares de videos cortos del agente y marcaban cuál se parecía más a una voltereta. Bastaron unas 900 comparaciones, menos de una hora de trabajo humano. A esa familia de métodos se la llama **refuerzo con retroalimentación humana** (*Reinforcement Learning from Human Feedback*, RLHF).

En 2022, OpenAI publicó **InstructGPT**, el trabajo que llevó la receta a los modelos de lenguaje y que fue la base de ChatGPT. Tiene tres etapas:

1. **Ajuste supervisado** (*supervised fine-tuning*, SFT): personas escribieron respuestas ideales para unas 13.000 preguntas, y el modelo aprendió a imitarlas. El resultado es la **política de referencia** $\pi_{\text{ref}}$.
2. **Modelo de recompensa**: para unas 33.000 preguntas, el modelo dio de 4 a 9 respuestas y las personas las ordenaron de mejor a peor. Con esos órdenes se entrenó una red que puntúa respuestas.
3. **PPO** (*Proximal Policy Optimization*, el algoritmo del capítulo 10): la política escribe, el modelo de recompensa puntúa y PPO ajusta la política, con una penalización para que no se aleje de $\pi_{\text{ref}}$.

*Diagrama: **RLHF en tres etapas.** De izquierda a derecha: el ajuste supervisado produce la política de referencia (azul); las comparaciones humanas entrenan el modelo de recompensa (ámbar); PPO con penalización KL produce el asistente final (morado). La línea punteada indica que la referencia es a la vez el punto de partida de PPO y la vara con que se mide cuánto se alejó.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-por-refuerzo/11-puente-con-rlhf.html#11-diagrama-2))

Unos 40 evaluadores contratados hicieron las demostraciones y las comparaciones. El resultado sorprendió: las personas preferían las respuestas del modelo de 1.300 millones de parámetros ajustado así a las del GPT-3 original, de 175.000 millones, cien veces más grande. Ajustar con preferencias valía más que crecer.

## El modelo de recompensa

El **modelo de recompensa** (*reward model*) es una red que recibe una pregunta y una respuesta y devuelve un número, $r(x, y)$. En la práctica es otro modelo de lenguaje, con la última capa cambiada por una que da un solo valor. Lo interesante es cómo se entrena con comparaciones, porque nadie le dice cuánto debería valer cada respuesta: solo cuál ganó.

Se usa el **modelo de Bradley-Terry** (*Bradley-Terry model*), propuesto por Ralph Bradley y Milton Terry en 1952 para comparar productos por pares en catas. Supone que la probabilidad de que se prefiera la respuesta A a la B depende solo de la diferencia de sus puntajes, a través de la **sigmoide** σ (*sigmoid*), una curva que convierte cualquier número en una probabilidad entre 0 y 1:

$$
P(A \succ B) = \sigma\left(r(A) - r(B)\right) = \frac{1}{1 + e^{-(r(A) - r(B))}}
$$

Entrenar es ajustar la red para que esa probabilidad sea alta en las comparaciones reales: si las personas eligieron A, la pérdida es $-\log \sigma(r(A) - r(B))$. Con números: si el modelo da 2,1 a la respuesta elegida y 0,9 a la otra, la diferencia es 1,2, la probabilidad 0,77 y la pérdida 0,26. Si hubiera dado más puntaje a la perdedora, la pérdida sería grande y la corrección también. Es la misma regresión logística de un clasificador de dos clases, aplicada a la diferencia entre dos puntajes. Y solo importa la diferencia: sumar 10 a todos los puntajes no cambia nada.

*Diagrama: **Aprender de comparaciones.** Arriba, la respuesta elegida y la otra pasan por el mismo modelo de recompensa, que les da 2,1 y 0,9; la sigmoide de la diferencia da 0,77, la probabilidad de que se prefiera la elegida, y la pérdida es su logaritmo con el signo cambiado. Abajo, la sigmoide: convierte cualquier diferencia de puntajes en una probabilidad entre 0 y 1.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-por-refuerzo/11-puente-con-rlhf.html#11-diagrama-3))

El modelo de recompensa aprende lo que dicen las comparaciones, incluidos sus defectos. Si los evaluadores tienen prisa y premian las respuestas largas porque «parecen más completas», el modelo aprende que lo largo suma. Si les gusta que les den la razón, aprende a premiar la adulación. Y una política optimizada contra ese modelo va a explotar esos defectos con la misma tenacidad con que el robot del capítulo 2 empujaba una estantería para cobrar por moverse.

> **Laboratorio interactivo: Un modelo de recompensa de juguete: elige entre pares de respuestas y mira cómo aprende tus preferencias**
>
> Teodoro hace una pregunta sobre el robot 7 y hay 16 respuestas posibles, que combinan cuatro rasgos: exacta o no, con cifra o sin ella, cordial o seca, breve o larga. Elige la que preferirías en cada par y mira los pesos que aprende el modelo. Después pulsa «Que elija Teodoro 20 veces» y compáralo con «Que elija un evaluador apurado 20 veces».
>
> Se usa en la página: https://aaramirez.github.io/aprendizaje-por-refuerzo/11-puente-con-rlhf.html#11-lab-1

Si pulsas una vez «Que elija Teodoro», con esas 20 comparaciones el modelo ya descubre lo principal: que la respuesta sea exacta pesa más que todo lo demás, y ordena como él el 83 % de los pares; con dos veces, 40 comparaciones, el 90 %. Si después sumas 20 comparaciones del evaluador apurado, que premia lo largo y lo amable, el peso de «larga» se vuelve positivo y el acierto cae al 73 %; con 40, al 58 %. El modelo empieza a ordenar mal justo los pares que Teodoro decidiría por la brevedad.

### Práctica (en la terminal): Entrena un modelo de recompensa con comparaciones

Vas a simular evaluadores que comparan pares de respuestas con el modelo de Bradley-Terry y a entrenar un modelo de recompensa lineal con numpy, con datos de Teodoro solo y con una mezcla que incluye evaluadores apurados. Entra a `refuerzo` y activa el entorno; solo hace falta numpy.

1. Guarda este programa como `preferencias.py`:

```
"""Un modelo de recompensa de juguete: aprende, de comparaciones entre pares de respuestas, que respuesta prefieren
las personas (modelo de Bradley-Terry, el mismo que usa RLHF, con una recompensa lineal en cuatro rasgos)."""
import itertools
import numpy as np

RASGOS = ["exacta", "con cifra", "cordial", "larga"]
RESPUESTAS = np.array(list(itertools.product([0, 1], repeat=4)), dtype=float)   # las 16 combinaciones
GUSTO_TEODORO = np.array([2.5, 0.8, 0.1, -1.2])      # lo que de verdad prefiere: exacta, con cifra, breve
GUSTO_APURADO = np.array([0.2, 0.2, 0.8, 2.0])       # un evaluador con prisa: premia lo largo y lo amable

def comparaciones(gusto, n, rng):
    """n pares al azar; la persona elige A con probabilidad sigmoide(r(A) - r(B)) (Bradley-Terry)."""
    i, j = rng.integers(0, 16, n), rng.integers(0, 16, n)
    i, j = i[i != j], j[i != j]
    dif = RESPUESTAS[i] @ gusto - RESPUESTAS[j] @ gusto
    gana_a = rng.random(len(i)) < 1 / (1 + np.exp(-dif))
    ganadora = np.where(gana_a, i, j)
    perdedora = np.where(gana_a, j, i)
    return ganadora, perdedora

def entrenar(ganadora, perdedora, pasos=2000, tasa=0.5):
    """Ajusta los pesos w para que sigmoide(r(ganadora) - r(perdedora)) sea alta: descenso por gradiente."""
    w = np.zeros(4)
    X = RESPUESTAS[ganadora] - RESPUESTAS[perdedora]
    for _ in range(pasos):
        p = 1 / (1 + np.exp(-X @ w))                   # probabilidad que el modelo da a lo que eligio la persona
        w += tasa * X.T @ (1 - p) / len(X)             # gradiente de la log-verosimilitud
    return w

def acierto(w, gusto, rng, n=5000):
    """En pares nuevos, cuantas veces el modelo ordena igual que la persona (sin ruido)."""
    i, j = rng.integers(0, 16, n), rng.integers(0, 16, n)
    ri, rj = RESPUESTAS @ w, RESPUESTAS @ gusto
    distintas = rj[i] != rj[j]
    return np.mean((ri[i] > ri[j])[distintas] == (rj[i] > rj[j])[distintas])

def modelo_mixto(rng):
    """El modelo de recompensa entrenado con 600 comparaciones de Teodoro y 400 de evaluadores apurados."""
    g1, p1 = comparaciones(GUSTO_TEODORO, 600, rng)
    g2, p2 = comparaciones(GUSTO_APURADO, 400, rng)
    return entrenar(np.concatenate([g1, g2]), np.concatenate([p1, p2]))

if __name__ == "__main__":
    rng = np.random.default_rng(42)
    for n in (20, 100, 1000):
        g, p = comparaciones(GUSTO_TEODORO, n, rng)
        w = entrenar(g, p)
        print(f"{n:5d} comparaciones de Teodoro -> pesos {np.round(w, 2) + 0.0}  acierto {acierto(w, GUSTO_TEODORO, rng):.0%}")

    w = modelo_mixto(rng)
    print(f"\n600 de Teodoro + 400 apuradas -> pesos {np.round(w, 2) + 0.0}  acierto {acierto(w, GUSTO_TEODORO, rng):.0%}")
    print("Orden de los rasgos:", ", ".join(RASGOS))
    mejor = RESPUESTAS[np.argmax(RESPUESTAS @ w)]
    print("La respuesta que el modelo puntua mas alto:", ", ".join(r for r, x in zip(RASGOS, mejor) if x) or "ninguno")
```

2. Córrelo:

```
# Windows
python preferencias.py

# macOS y Linux
python3 preferencias.py
```

3. Compara los pesos aprendidos con el gusto verdadero de Teodoro, que está en el programa: 2,5 para exacta, 0,8 para con cifra, 0,1 para cordial y −1,2 para larga.

**Qué observar:** con solo 20 comparaciones, los pesos ya tienen el signo correcto ([1,45 0,48 0,04 −1,02]) y el modelo ordena bien el 97 % de los pares nuevos; con 1.000, [2,39 0,55 0,27 −1,40] y el 100 %. Con la mezcla, el peso de «larga» pasa a +0,29, el acierto cae al 78 % y la respuesta que el modelo puntúa más alto es la exacta, con cifra, cordial **y larga**, justo la que Teodoro no quiere leer. El modelo no se equivocó en las cuentas: aprendió bien lo que le enseñaron, que no era lo que Teodoro quería. Con otra versión de numpy, las cifras exactas pueden variar un poco.

## PPO con penalización KL: mejorar sin olvidar el lenguaje

Con el modelo de recompensa listo, la tercera etapa es el PPO del capítulo 10: la política escribe respuestas a preguntas de entrenamiento, el modelo de recompensa las puntúa, un **crítico** (*critic*) estima el valor de cada texto parcial, la ventaja generalizada (GAE, *Generalized Advantage Estimation*) reparte el crédito entre los tokens y el objetivo recortado actualiza la red. Pero si solo se maximiza el puntaje, pasan dos cosas malas. La política encuentra las debilidades del modelo de recompensa, que solo vio respuestas razonables y puede dar puntajes absurdos a textos raros. Y, en ese camino, puede degradar el lenguaje que aprendió: repetir frases que el modelo premia o caer en un estilo extraño.

El remedio es la **penalización KL** que el artículo de PPO había dejado de lado: un costo proporcional a la **divergencia de Kullback-Leibler** (*Kullback-Leibler divergence*, KL), la medida de cuánto difieren dos políticas del capítulo 10. La recompensa que ve PPO es el puntaje menos un costo por alejarse de la política de referencia:

$$
R(x, y) = r(x, y) - \beta \, \log \frac{\pi_\theta(y \mid x)}{\pi_{\text{ref}}(y \mid x)}
$$

El segundo término, promediado sobre las respuestas, es la KL entre la política y la referencia, y β decide cuánto pesa. En la práctica se cobra token a token: cada token que la política elige con mucha más probabilidad que la referencia paga un poco. InstructGPT usó β = 0,02.

> **Imagínalo así.** Es como pedirle a un traductor experto que adapte un texto al gusto de un cliente. Puede cambiar el tono y el orden de las frases para agradarle, pero si se aleja demasiado del original deja de ser una traducción. La penalización KL es la regla «agrada al cliente sin dejar de traducir».

Esta forma tiene una solución exacta conocida: la mejor política posible es la referencia reponderada, $\pi^*(y) \propto \pi_{\text{ref}}(y)\, e^{r(y)/\beta}$. Con β grande, la exponencial casi no cambia nada y la política se queda en la referencia. Con β chico, la exponencial domina y la política se concentra en las respuestas de mayor puntaje, aunque la referencia las considerara rarísimas. PPO llega a esa política por pasos, porque con modelos de miles de millones de parámetros no se puede calcular la fórmula para todas las respuestas posibles.

> **Laboratorio interactivo: Mueve el peso de la penalización KL y mira cómo la política se aleja o se queda cerca del modelo original**
>
> La política elige una de las 16 respuestas de juguete. A la izquierda, cómo cambian el puntaje del modelo de recompensa (ámbar) y el gusto verdadero de Teodoro (verde) a medida que la política se aleja de la referencia. A la derecha, las respuestas más probables antes y después del ajuste. Mueve β de 50 a 0,02.
>
> La política elige una de las 16 respuestas de juguete a la pregunta de Teodoro. Se ajusta para maximizar el puntaje del modelo de recompensa menos β por cuánto se aleja de la política de referencia, el modelo antes del ajuste. El modelo de recompensa es el que se entrenó con comparaciones de Teodoro y de evaluadores apurados: le gustan un poco las respuestas largas.
>
> Se usa en la página: https://aaramirez.github.io/aprendizaje-por-refuerzo/11-puente-con-rlhf.html#11-lab-2

Con β = 50, la política es casi la referencia: KL 0, puntaje del modelo 1,14 y gusto de Teodoro 1,19. Con β = 0,5, se aleja una KL de 0,43 y el gusto de Teodoro sube a 2,06: aprendió que conviene ser exacta y dar la cifra. Hacia β = 0,2 el gusto de Teodoro toca su máximo, 2,25, y de ahí en adelante baja un poco (2,20 con β = 0,02) mientras el puntaje del modelo sigue subiendo: la política se concentra en la respuesta larga que el modelo sobrevalora, lejos de la favorita de Teodoro, que vale 3,4. Ese patrón tiene nombre, **sobreoptimización del modelo de recompensa** (*reward model overoptimization*), y en 2022 Leo Gao, John Schulman y Jacob Hilton lo midieron en modelos de lenguaje: más allá de cierta KL, el puntaje del modelo sigue subiendo y la calidad real baja.

### Práctica (en la terminal): Ajusta una política con penalización KL

Vas a ajustar una política sobre las 16 respuestas con gradiente de política, usando como recompensa el modelo mixto de la práctica anterior menos β por la KL con la referencia, para cinco valores de β. Guarda el programa en la misma carpeta que `preferencias.py`, porque lo importa.

1. Guarda este programa como `kl.py`:

```
"""RLHF de juguete: ajusta una politica sobre las 16 respuestas para maximizar el modelo de recompensa
menos beta por la divergencia KL con la politica de referencia (el modelo antes del ajuste).
Usa preferencias.py (guardalo en la misma carpeta)."""
import numpy as np
from preferencias import RESPUESTAS, RASGOS, GUSTO_TEODORO, modelo_mixto

rng = np.random.default_rng(42)
w = modelo_mixto(rng)                                   # el modelo de recompensa, con su sesgo por lo largo
r_modelo = RESPUESTAS @ w                               # lo que el ajuste puede ver
r_teodoro = RESPUESTAS @ GUSTO_TEODORO                  # lo que de verdad importa (el ajuste no lo ve)
logit_ref = RESPUESTAS @ np.array([0.4, -0.3, 0.5, 0.4])   # la politica de referencia
pi_ref = np.exp(logit_ref) / np.exp(logit_ref).sum()
print("Modelo de recompensa: pesos", np.round(w, 2) + 0.0, "para", ", ".join(RASGOS))

def ajustar(beta, pasos=3000, lote=64, tasa=0.1):
    """Gradiente de politica con muestras: la recompensa de cada respuesta es r - beta * log(pi / pi_ref)."""
    theta = logit_ref.copy()
    for _ in range(pasos):
        pi = np.exp(theta - theta.max()); pi /= pi.sum()
        a = rng.choice(16, size=lote, p=pi)
        R = r_modelo[a] - beta * np.log(pi[a] / pi_ref[a])          # recompensa con la penalizacion KL
        ventaja = R - R.mean()                                       # linea base: el promedio del lote
        grad = np.zeros(16)
        for k, v in zip(a, ventaja):                                 # grad log pi(k) = uno_en_k - pi
            grad -= v * pi
            grad[k] += v
        theta += tasa * grad / lote
    pi = np.exp(theta - theta.max())
    return pi / pi.sum()

print(f"\n{'beta':>6} {'KL':>6} {'r modelo':>9} {'Teodoro':>8}  respuesta mas probable")
for beta in (10, 1, 0.5, 0.2, 0.1):
    pi = ajustar(beta)
    kl = np.sum(pi * np.log(pi / pi_ref))
    k = np.argmax(pi)
    cerrada = pi_ref * np.exp(r_modelo / beta); cerrada /= cerrada.sum()  # el optimo exacto, para comparar
    nombre = ", ".join(r for r, x in zip(RASGOS, RESPUESTAS[k]) if x) or "(ninguno)"
    print(f"{beta:6.2f} {kl:6.2f} {pi @ r_modelo:9.2f} {pi @ r_teodoro:8.2f}  {nombre} ({pi[k]:.0%}; "
          f"forma cerrada {cerrada[k]:.0%})")
print(f"\nReferencia sin ajustar: r modelo {pi_ref @ r_modelo:.2f}, Teodoro {pi_ref @ r_teodoro:.2f}")
```

2. Córrelo (tarda unos segundos):

```
# Windows
python kl.py

# macOS y Linux
python3 kl.py
```

3. En cada fila, compara la probabilidad que logró el gradiente de política con la de la forma cerrada.

**Qué observar:** el modelo de recompensa de esta corrida tiene pesos [1,14 0,41 0,21 0,25]: premia un poco lo largo. Con β = 10, la política casi no se mueve (KL 0,00, Teodoro 1,25). Al bajar β, la KL crece (0,15, 0,41, 1,09, 2,13) y el puntaje del modelo sube sin parar, de 1,17 a 1,98; el gusto de Teodoro sube hasta 2,20 y ahí se detiene, porque la respuesta favorita de la política es la larga. Con β grande, el gradiente de política llega casi exacto a la forma cerrada; con β = 0,1, se pasa (96 % frente a 86 %): con muestras ruidosas y un paso fijo, ronda el óptimo sin clavarlo. Con otra versión de numpy, las cifras cambian un poco.

## Recompensas verificables: matemática y código, la base de los modelos de razonamiento

El modelo de recompensa es el punto débil de RLHF: es caro de entrenar, hereda los sesgos de quienes comparan y se puede explotar. Pero hay tareas en que la recompensa no necesita opiniones, porque **se puede comprobar**: un problema de matemática tiene una respuesta final que coincide o no; un programa pasa sus pruebas o no. A esto se le llama refuerzo con **recompensas verificables** (*Reinforcement Learning with Verifiable Rewards*, RLVR): la recompensa la da un programa, sin red de por medio y sin sesgo de estilo.

Desde septiembre de 2024, cuando OpenAI presentó o1, los llamados **modelos de razonamiento** (*reasoning models*) se entrenan así, a gran escala. El modelo escribe un razonamiento largo antes de responder, y solo se premia que la respuesta final sea correcta. Nadie le enseña cómo razonar; el refuerzo sube la probabilidad de las cadenas de pensamiento que terminaron bien. En enero de 2025, DeepSeek-R1 publicó los detalles de una receta abierta: con recompensas por acertar y por respetar un formato, el modelo aprendió solo a escribir razonamientos más largos, a verificar sus pasos y a volver atrás cuando algo no cuadraba.

DeepSeek usó una variante de PPO llamada **GRPO** (*Group Relative Policy Optimization*, optimización de políticas relativa al grupo), presentada en 2024. Para cada problema, la política genera un grupo de respuestas, por ejemplo 8; el verificador da 1 a las correctas y 0 a las incorrectas, y la ventaja de cada respuesta es su recompensa menos la media del grupo, dividida por el desvío. Si 3 de 8 acertaron, las correctas reciben una ventaja de +1,29 y las incorrectas, de −0,77. El promedio del grupo hace de **línea base** (*baseline*), como en el capítulo 9, y así no hace falta un crítico, que en un modelo de lenguaje es otra red enorme. El resto es PPO: el cociente recortado y, a veces, una penalización KL.

*Diagrama: **Recompensas verificables con GRPO.** A la izquierda, un problema con respuesta comprobable. La política genera 8 respuestas; el verificador marca las 3 correctas con 1 y las demás con 0. La ventaja de cada una se calcula contra su propio grupo: +1,29 para las correctas y −0,77 para las incorrectas. Así se sube la probabilidad de lo que acertó sin un modelo de recompensa ni un crítico.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-por-refuerzo/11-puente-con-rlhf.html#11-diagrama-4))

Las recompensas verificables no resuelven todo. Solo sirven donde hay una forma de verificar, y un verificador mal escrito se puede engañar igual que un modelo de recompensa: un programa que pasa las pruebas porque detecta los casos de prueba, no porque resuelva el problema. El capítulo 12 vuelve sobre esos atajos.

> **Un caso real.** En marzo de 2022, el trabajo de InstructGPT mostró que el ajuste con preferencias cambiaba lo que la gente sentía al usar el modelo: las personas preferían las respuestas del modelo ajustado a las del original en alrededor del 85 % de las comparaciones, inventaba menos datos en tareas donde se le pedía no hacerlo y seguía mejor las instrucciones. En noviembre de ese año, OpenAI lanzó ChatGPT, entrenado con la misma receta en tres etapas. En dos meses tenía unos 100 millones de usuarios. Lo que separó a un modelo que continúa textos de un asistente fue, en buena parte, PPO con un modelo de recompensa y una penalización KL.

> **En la práctica.** **El robot y el asistente.** Noemí le mostró a Teodoro los dos laboratorios. Él eligió respuestas durante un rato y vio cómo el modelo aprendía que prefiere lo breve y exacto. Después Noemí activó al evaluador apurado, y Teodoro vio subir el peso de «larga». «O sea que si el proveedor contrató gente apurada para comparar, el asistente me va a escribir párrafos». Puede pasar, dijo Noemí, y el segundo laboratorio muestra el otro lado: cuanto más se exprime el modelo de recompensa, más se nota su sesgo. Ulises preguntó si el asistente podría aprender con recompensas verificables. Para algunas preguntas sí: «¿cuántos pedidos salieron ayer del muelle 3?» tiene una respuesta que se puede comprobar contra la base de datos. Para «explícame por qué el robot tomó el rodeo», no hay verificador; hace falta preguntarle a una persona. Yolanda dejó la frase del día: «Entonces el robot y el asistente tienen el mismo problema: aprenden lo que se les premia».

## DPO, el ajuste con instrucciones y el resto del alineamiento están en Modelos de IA

Este capítulo cubrió la parte de refuerzo de RLHF. El resto del ajuste de modelos de lenguaje está en [Modelos de IA](https://aaramirez.github.io/modelos-de-ia/temario.html): el ajuste con instrucciones (la primera etapa, a fondo), **DPO** (*Direct Preference Optimization*, optimización directa de preferencias), que aprovecha la forma cerrada de la política óptima para aprender de las comparaciones sin modelo de recompensa ni PPO, y el alineamiento en general. Los sesgos de quienes evalúan y sus efectos en las personas están en [IA responsable](https://aaramirez.github.io/ia-responsable/temario.html).

## La idea clave

Un modelo de lenguaje es una política: el estado es el texto escrito hasta ahora, la acción es el siguiente token y la respuesta completa es un episodio con una sola recompensa al final. Como nadie sabe escribir una fórmula para «buena respuesta», RLHF la aprende de comparaciones humanas con el modelo de Bradley-Terry, y después ajusta la política con PPO. La penalización KL la mantiene cerca del modelo original, para que no olvide el lenguaje ni explote los defectos del modelo de recompensa, que hereda los sesgos de quienes comparan. Donde la respuesta se puede comprobar, como en matemática y código, un programa reemplaza al modelo de recompensa: es la base de los modelos de razonamiento. La preferencia humana convertida en recompensa: la misma maquinaria de PPO, ahora sobre texto.

## Pruébate

### Pruébate

- **En un modelo de lenguaje visto como política, ¿qué son el estado, la acción y el episodio?**
  Respuesta: El estado es la pregunta más lo que el modelo ya escribió; la acción, el siguiente token; el episodio, la respuesta completa, hasta el token de fin.
- **¿Por qué RLHF pide comparaciones entre dos respuestas en lugar de notas del 1 al 10?**
  Respuesta: Porque las notas absolutas son ruidosas y cada evaluador usa su propia escala, mientras que al comparar dos respuestas a la misma pregunta las personas coinciden mucho más.
- **El modelo de recompensa da 3,0 a la respuesta elegida y 3,0 a la otra. ¿Qué probabilidad asigna Bradley-Terry a la elección y qué pasa con la pérdida?**
  Respuesta: La diferencia es 0, así que σ(0) = 0,5: el modelo no distingue entre las dos. La pérdida, −log 0,5 ≈ 0,69, empuja a subir el puntaje de la elegida y bajar el de la otra.
- **¿Para qué sirve la penalización KL en la etapa de PPO?**
  Respuesta: Para que la política no se aleje demasiado del modelo de referencia: así no olvida el lenguaje ni explota los defectos del modelo de recompensa, que solo es confiable cerca de las respuestas que vio.
- **¿Qué cambia en GRPO respecto de PPO?**
  Respuesta: La ventaja se calcula comparando cada respuesta con las demás del grupo generado para la misma pregunta (recompensa menos la media, dividida por el desvío), en lugar de usar un crítico.
- **Da un ejemplo de tarea con recompensa verificable y uno sin ella.**
  Respuesta: Con recompensa verificable: un problema de matemática con respuesta numérica, o un programa que debe pasar pruebas. Sin ella: explicar por qué el robot tomó el rodeo o escribir un resumen agradable de leer.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo funciona la tokenización por pares de bytes (BPE), que decide dónde se corta un texto en tokens?
   Pista: busca «byte pair encoding tokenizer».
2. ¿Qué hizo PPO-ptx en InstructGPT y qué problema resolvía mezclar gradientes del preentrenamiento?
   Pista: busca «InstructGPT PPO-ptx alignment tax».
3. ¿Qué es la IA constitucional y cómo reemplaza parte de las comparaciones humanas por comparaciones hechas por otro modelo (RLAIF)?
   Pista: busca «Constitutional AI RLAIF Bai 2022».
4. ¿Qué es el muestreo «el mejor de n» (*best-of-n*) y cómo se compara con RLHF para mejorar respuestas usando un modelo de recompensa?
   Pista: busca «best-of-n sampling reward model vs RLHF».
5. ¿Cómo se usan los modelos de recompensa de proceso, que puntúan cada paso de un razonamiento y no solo la respuesta final?
   Pista: busca «process reward model let's verify step by step».

## Para saber más

### Para saber más

- [Training language models to follow instructions with human feedback](https://arxiv.org/abs/2203.02155) · el artículo de InstructGPT (2022), en inglés
- [Deep reinforcement learning from human preferences](https://arxiv.org/abs/1706.03741) · el artículo de Christiano y otros (2017), en inglés
- [Scaling Laws for Reward Model Overoptimization](https://arxiv.org/abs/2210.10760) · la sobreoptimización medida (2022), en inglés
- [DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning](https://arxiv.org/abs/2501.12948) · recompensas verificables y GRPO (2025), en inglés
- [Direct Preference Optimization](https://arxiv.org/abs/2305.18290) · el artículo de DPO (2023), que Modelos de IA desarrolla, en inglés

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
