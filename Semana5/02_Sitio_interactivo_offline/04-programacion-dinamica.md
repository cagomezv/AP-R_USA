---
titulo: "Programación dinámica: evaluar y mejorar políticas"
curso: "Aprendizaje por refuerzo"
posicion: "Capítulo 04 de 12"
url: https://aaramirez.github.io/aprendizaje-por-refuerzo/04-programacion-dinamica.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
