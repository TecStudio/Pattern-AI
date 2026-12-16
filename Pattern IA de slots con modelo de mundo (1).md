# Pattern: IA de slots con modelo de mundo

Nov 6, 2026 · @Danny

## Resumen

Pattern es una IA de slots: arma estructuras con huecos a partir de un diccionario y reglas del lenguaje, las llena con ejemplos reales y revisa la frase completa antes de responder. Es un concepto propio, a medio camino entre la IA simbólica clásica y un transformer.

Su prototipo v0 aprendió de un solo corpus (Brown, 1,16 millones de palabras) más WordNet. En la prueba difícil acertó el 65 % de los pares que decidió, contra 56 % de un transformer de 1,2 M de parámetros entrenado con el mismo corpus y 76 % de distilgpt2 (82 M, entrenado con texto de internet). La ventaja sobre el transformer pequeño se repite en las dos pruebas, pero la muestra es chica y falta repetirla con más semillas.

## La idea

Pattern es un subtipo de IA simbólica que aprende solo: recibe las reglas de un lenguaje (diccionarios, semántica, sintaxis), las convierte en slots vacíos y los llena al encontrar patrones en ejemplos reales.

Tres rasgos lo distinguen:

- **No necesita que alguien escriba las reglas a mano.** Las extrae de recursos que ya existen (diccionarios, gramáticas, bases semánticas) y de textos reales como libros y revistas.
- **Revisa la frase completa.** No genera token por token sin volver atrás: arma la respuesta, comprueba que cumple sus reglas y, si no, la corrige.
- **Se puede leer por dentro.** Cada decisión sale de slots concretos, así que se ve qué regla falló.

Pattern no es IA simbólica pura, porque aprende, ni un transformer, porque no predice el siguiente token con probabilidades sobre millones de parámetros. Es un híbrido con estructura explícita.

## Cómo aprende

Pattern aprende en cinco pasos, y el ciclo de prueba y corrección se repite hasta que acierta.

&#91;embedded content: ciclo de aprendizaje · 5 pasos, 1 ciclo\]

Recibe las reglas del lenguaje, arma slots vacíos, los llena con ejemplos reales (libros, revistas) y se prueba mostrando su razonamiento. Un corrector (resaltado), que puede ser humano o IA (RLHF o RLAF), dice si la respuesta está bien o mal, y Pattern ajusta los slots que fallaron. Falta definir qué ajusta exactamente la corrección: los valores de los slots, su prioridad o ambos.

## Cómo genera y verifica

Pattern revisa la frase completa antes de responder, y solo llama al modelo de mundo y a la simulación cuando la frase es física y dudosa. Este diseño no está implementado en el prototipo v0.

&#91;embedded content: flujo de generación y verificación · 6 cajas, 1 decisión\]

Un portero barato decide si hace falta simular: la frase pasa si tiene verbos físicos (caer, chocar, romper), si Pattern duda o si la respuesta importa. El modelo de mundo predice qué debería pasar, la simulación (resaltada, la parte cara) lo verifica con física aproximada y el resultado corrige a Pattern. La cache guarda resultados ya simulados y solo ahorra cómputo, sin cambiar el modelo.

El mayor hueco pendiente es convertir una frase en una escena con números, porque casi nunca trae peso, altura o material. La propuesta es trabajar con rangos: cada palabra trae valores por defecto, se sortean los datos que faltan y la simulación corre muchas veces para obtener un grado de plausibilidad en vez de un sí o un no.

## La unidad de Pattern: el slot

La unidad de Pattern es el slot, una ranura de una estructura que se llena al analizar el lenguaje. Un transformer se mide en parámetros, números sueltos que nadie lee por separado; un slot carga estructura, valores y probabilidades, y se puede abrir y leer.

Un slot tiene tres capas:

1. **Slot:** la ranura en sí. Por ejemplo, "caer" tiene *qué cae*, *desde dónde* y *dónde aterriza*.
2. **Valor por defecto:** lo que suele ir en la ranura. Por ejemplo, "vaso" suele ser de vidrio (70 %), pesar de 150 a 400 g y caer desde una mesa.
3. **Restricción:** la regla que conecta slots, como "si cae vidrio sobre baldosa, probablemente se rompe".

Los valores del ejemplo son ilustrativos, no medidos. Por esto un modelo no se compara parámetro a parámetro: un millón de slots y un millón de parámetros no son equivalentes. Si hace falta precisión, se miden por separado los slots, los valores por defecto y las restricciones.

## Pattern frente a la IA simbólica clásica y a un transformer

Pattern conserva de la simbólica la explicabilidad y la poca necesidad de datos, y toma del transformer la capacidad de aprender solo. Las celdas marcadas como hipótesis no se midieron.

|  | Simbólica clásica | Pattern | Transformer |
| --- | --- | --- | --- |
| Cómo aprende | No aprende, reglas a mano | Arma slots solos y los afina con ejemplos | Probabilidades sobre mucho texto |
| Datos que necesita | Casi ninguno | Pocos | Enormes |
| Explicable | Totalmente | Sí, por slot | Caja negra |
| Se corrige con | Reescribir reglas | Feedback bien o mal (RLHF o RLAF) | Reentrenar o RLHF |
| Unidad | Regla | Slot | Parámetro |
| Fluidez | Rígida | Media (hipótesis) | Alta |
| Velocidad | Rápida | Más lenta (hipótesis) | Rápida en GPU |
| Falla cuando | Aparece algo no previsto | Datos malos o semántica compleja | Inventa con seguridad |

## Prototipo v0 y diseño de las pruebas

El prototipo v0 implementa solo la parte de slots, sin modelo de mundo, simulación ni corrector. Aprendió en 11 segundos con 1 CPU.

**Cómo se armó.** Se usó WordNet (diccionario semántico público de Princeton) para clasificar cada sustantivo en una categoría general, como persona, animal, comida u objeto. Con el corpus Brown se extrajeron tripletas sujeto, verbo y objeto, y para cada verbo se guardó qué categorías suelen ocupar sus slots de sujeto y de objeto. Una frase puntúa alto si sus palabras encajan en esos slots. Se usó siempre el primer sentido de cada palabra en WordNet, una simplificación gruesa.

**Modelos comparados.**

- Pattern v0: Brown más WordNet.
- Transformer pequeño: 1,2 M de parámetros, entrenado desde cero solo con Brown (1.200 pasos).
- Transformer pequeño con WordNet: igual, pero cada palabra lleva el embedding de su categoría WordNet, el mismo conocimiento que usa Pattern. Misma semilla y mismo orden de datos.
- distilgpt2: 82 M de parámetros, preentrenado con texto de internet. Es solo de referencia.

**Prueba fácil.** 28 pares que armé a mano: una frase normal contra la misma con sujeto y objeto intercambiados ("el perro come el hueso" frente a "el hueso come al perro").

**Prueba difícil.** 194 pares automáticos: tripletas reales de la parte final de Brown (otro género, ficción), que ningún modelo vio al entrenar, contra la misma frase con una palabra cambiada al azar. La palabra nueva tiene el mismo largo en tokens y no aparece antes con ese verbo. Salieron 99 tripletas, 97 con objeto cambiado y 97 con sujeto cambiado.

## Resultados

Pattern superó a los dos transformers pequeños con el mismo corpus en las dos pruebas, y quedó por debajo de distilgpt2. El azar es 50 %.

| Modelo | Datos | Prueba fácil (28 pares) | Prueba difícil (194 pares) | IC 95 % difícil |
| --- | --- | --- | --- | --- |
| Pattern v0 | Brown + WordNet | 25/28 | 98/150 = 65,3 % | 57 a 72 % |
| Transformer pequeño (1,2 M) | Brown | 20/28 | 109/194 = 56,2 % | 49 a 63 % |
| Transformer pequeño + WordNet | Brown + WordNet | 18/28 | 104/194 = 53,6 % | 47 a 60 % |
| distilgpt2 (82 M) | Internet | 28/28 | 147/194 = 75,8 % | 69 a 81 % |

Pattern decidió 150 de los 194 pares y se abstuvo en 44 (23 %), por verbos no vistos o palabras ausentes de WordNet. Contando esas abstenciones como acierto al 50 %, queda en 61,9 %.

En el mismo subconjunto de 150 pares, Pattern obtiene 65,3 %, el transformer con Brown 58,7 % y el transformer con WordNet 54,0 %. Pattern acierta en exclusiva 43 pares contra 33 del transformer con Brown (p cercano a 0,3, no significativo) y contra 26 del transformer con WordNet (p cercano a 0,05, sin corregir por comparaciones múltiples).

Darle WordNet al transformer bajó su perplejidad de validación de 102 a 88, pero no mejoró su juicio de plausibilidad. Con el objeto cambiado, Pattern queda muy por encima (66 % frente a 44 % del transformer con WordNet en el mismo subconjunto). Con el sujeto cambiado, empatan en 64 %.

## Limitaciones

Los resultados sugieren que la idea funciona para plausibilidad de frases simples, pero no prueban que Pattern sea mejor que un transformer.

- **Muestra chica.** La prueba difícil tiene 99 tripletas y un solo transformer por configuración, con una semilla.
- **Transformer a medias.** Se entrenó 1.200 de 1.600 pasos programados (el proceso se detuvo), con un modelo de 1,2 M de parámetros.
- **Ruido en los pares.** Un cambio de palabra al azar a veces deja una frase igual de plausible, y algunas tripletas de Brown vienen mal extraídas. Ningún modelo puede llegar al 100 %.
- **Tarea estrecha.** Solo se midió quién hace qué con qué, en inglés. No prueba que sirva para lenguaje general.
- **Falta casi todo el diseño.** El prototipo no tiene modelo de mundo, simulación, portero, cache ni corrector externo.
- **Semántica sin resolver.** Pattern usa el primer sentido de cada palabra en WordNet y no tiene anclaje al mundo físico. Los verbos abstractos no se pueden simular.
- **Datos malos.** Con pocos datos y sin probabilidades, una regla aprendida de un ejemplo raro pesa más que en un transformer.
- **Originalidad sin revisar.** Es probable que existan trabajos parecidos con otro nombre (neuro-simbólico, inducción de gramáticas), y no se buscó prior art.

## Actualización del 6 de noviembre: el problema abierto

Después de revisar candidatos en papel, queda un solo problema abierto: cómo aprende Pattern las reglas desde texto, sin que alguien las escriba a mano y sin que la probabilidad sea el motor central. Nada de esto se probó con código; son conclusiones de razonamiento.

**Criterio de diseño.** Pattern debe cumplir cuatro cosas a la vez: aprender solo, no depender de la probabilidad como método central, escalar, y ser legible y editable. Se aceptó que puede usar estadística como ayudante, siempre que lo que decida sean reglas visibles.

**Candidatos descartados en papel.**

- **Alumno** (aprender de definiciones sencillas): sin más, equivale a copiar un diccionario. Convertir definiciones en reglas exige entender lenguaje natural, que es circular.
- **Compresor** (la regla más corta que explique todo): riesgo de reglas tan amplias que no sirven. Haría falta penalizar también las frases absurdas que deja pasar.
- **Explorador** (aprender en un mundo simulado): lento, caro y potencialmente impreciso.
- **Científico** (proponer reglas y buscar contraejemplos): sigue abierto quién propone las reglas sin ser una red opaca, y no distingue una excepción real de una metáfora o un error.

**Lo que se resolvió.** El formato para guardar lo aprendido ya existe: un JSON con un esquema que obligue a que cada regla tenga una forma válida. Eso cubre que lo aprendido se desarme y deje de ser legible.

**Lo que queda.** El motor que llena ese formato. Combinar definiciones (primera hipótesis) con pocos ejemplos (confirmar o corregir) coincide con el diseño original de Pattern, así que no es una idea nueva. La parte sin definir sigue siendo el paso de definición a regla sin escribirla a mano.

**Meta mínima propuesta.** Que Pattern sepa usar un verbo, por ejemplo "morder", sin entenderlo del todo: separar frases bien usadas de las mal usadas y decir qué regla aplicó.

## Próximos pasos

El paso con más valor sigue siendo repetir la comparación con más datos y más semillas, y ahora hay que sumar el problema abierto de la actualización anterior.

1. **Reforzar la prueba.** Unas 1.000 tripletas, 3 semillas por modelo y el transformer entrenado hasta el final de su programa.
2. **Mejorar Pattern.** Resolver el sentido de cada palabra y usar categorías más finas que las 26 de WordNet, para evitar empates como en el verbo "manejar".
3. **Agregar modelo de mundo y simulación.** Probar con frases sobre objetos que caen y chocan, usando un motor de física 2D, y medir si detecta frases absurdas mejor que un transformer pequeño.
4. **Definir cómo descubre los slots.** Decidir si se dan en un formato inicial o se infieren de los ejemplos, que es más ambicioso.
5. **Buscar prior art.** Revisar gramáticas inducidas y sistemas neuro-simbólicos para saber qué tan original es la idea.
