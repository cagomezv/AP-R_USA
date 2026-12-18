---
titulo: "El puente con RLHF: refuerzo con preferencias humanas"
curso: "Aprendizaje por refuerzo"
posicion: "Capítulo 11 de 12"
url: https://aaramirez.github.io/aprendizaje-por-refuerzo/11-puente-con-rlhf.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
