---
titulo: "Tabla de contenido"
curso: "Aprendizaje por refuerzo"
url: https://aaramirez.github.io/aprendizaje-por-refuerzo/temario.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
