---
titulo: "Diferencias temporales: TD(0) y SARSA"
curso: "Aprendizaje por refuerzo"
posicion: "Capítulo 06 de 12"
url: https://aaramirez.github.io/aprendizaje-por-refuerzo/06-diferencias-temporales.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
