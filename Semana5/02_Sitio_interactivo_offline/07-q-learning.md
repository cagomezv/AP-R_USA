---
titulo: "Q-learning"
curso: "Aprendizaje por refuerzo"
posicion: "Capítulo 07 de 12"
url: https://aaramirez.github.io/aprendizaje-por-refuerzo/07-q-learning.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
