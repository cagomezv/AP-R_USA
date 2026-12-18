---
titulo: "Valor y política: las ecuaciones de Bellman"
curso: "Aprendizaje por refuerzo"
posicion: "Capítulo 03 de 12"
url: https://aaramirez.github.io/aprendizaje-por-refuerzo/03-valor-y-politica.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
