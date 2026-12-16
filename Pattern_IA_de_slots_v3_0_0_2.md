# Pattern: IA de slots con modelo de mundo

Nov 8, 2026 · @Danny – @Radium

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

1. Recibe las reglas del lenguaje.
2. Arma slots vacíos.
3. Los llena con ejemplos reales (libros, revistas).
4. Se prueba mostrando su razonamiento.
5. Un corrector, que puede ser humano o IA (RLHF o RLAF), dice si la respuesta está bien o mal, y Pattern ajusta los slots que fallaron.

Falta definir qué ajusta exactamente la corrección: los valores de los slots, su prioridad o ambos.

## Cómo genera y verifica

Pattern revisa la frase completa antes de responder, y solo llama al modelo de mundo y a la simulación cuando la frase es física y dudosa. Este diseño no está implementado en el prototipo v0.

Un portero barato decide si hace falta simular: la frase pasa si tiene verbos físicos (caer, chocar, romper), si Pattern duda o si la respuesta importa. El modelo de mundo predice qué debería pasar, la simulación (la parte cara) lo verifica con física aproximada y el resultado corrige a Pattern. La cache guarda resultados ya simulados y solo ahorra cómputo, sin cambiar el modelo.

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

**Prueba fácil.** 28 pares armados a mano: una frase normal contra la misma con sujeto y objeto intercambiados ("el perro come el hueso" frente a "el hueso come al perro").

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
- **Originalidad sin revisar.** Es probable que existan trabajos parecidos con otro nombre (neuro-simbólico, inducción de gramáticas, preferencias de selección sobre WordNet), y no se buscó prior art.

## Actualización del 6 de noviembre: el problema abierto

Después de revisar candidatos en papel, queda un solo problema abierto: cómo aprende Pattern las reglas desde texto, sin que alguien las escriba a mano y sin que la probabilidad sea el motor central. Nada de esto se probó con código; son conclusiones de razonamiento.

**Criterio de diseño.** Pattern debe cumplir cuatro cosas a la vez: aprender solo, no depender de la probabilidad como método central, escalar, y ser legible y editable. Se aceptó que puede usar estadística como ayudante, siempre que lo que decida sean reglas visibles.

**Candidatos descartados en papel.**

- **Alumno** (aprender de definiciones): sin más, equivale a copiar un diccionario. Convertir definiciones en reglas exige entender lenguaje natural, que es circular.
- **Compresor** (la regla más corta que explique todo): riesgo de reglas tan amplias que no sirven. Haría falta penalizar también las frases absurdas que deja pasar.
- **Explorador** (aprender en un mundo simulado): lento, caro y potencialmente impreciso.
- **Científico** (proponer reglas y buscar contraejemplos): sigue abierto quién propone las reglas sin ser una red opaca, y no distingue una excepción real de una metáfora o un error.

**Meta mínima propuesta.** Que Pattern sepa usar un verbo, por ejemplo "morder", sin entenderlo del todo: separar frases bien usadas de las mal usadas y decir qué regla aplicó.

## Actualización del 8 de noviembre: el motor y el formato

Todo lo de esta sección es diseño en papel. Nada se probó con código.

### Quinto requisito: portable y sin dependencias

Pattern es un modelo que cualquiera puede descargar, entrenar desde cero y abrir en su computadora. Por eso se descartan las bases de datos y todo lo que exija instalar algo. Los cinco requisitos quedan:

1. Aprender solo.
2. No depender de la probabilidad como método central.
3. Escalar.
4. Ser legible y editable.
5. Ser portable y sin dependencias.

### Qué cambia en el diseño del aprendizaje

Los recursos externos (diccionarios, gramáticas, bases semánticas) no se limitan a WordNet ni a VerbNet. WordNet se usó en el v0 por conveniencia. El diseño es:

- **Recursos estructurados:** producen reglas candidatas, la primera hipótesis.
- **Ejemplos de texto:** refuerzan o debilitan cada regla.

Esto recupera al candidato "Alumno", pero ya no como entender definiciones: un recurso estructurado da la primera hipótesis y el texto actúa de juez. Cada regla guarda cuántos ejemplos la respaldan (`n`) y cuántos la contradicen (`r`).

### El pipeline

```
data -> dataProcess -> rules -> slots -> slots_requirements
```

- **Inicio:** plantillas dadas, como sesgo inductivo inicial (por ejemplo `sujeto verbo objeto`). Son pocas, cientos como mucho, y no son las reglas: son la forma donde caben.
- **Generación:** arma slots vacíos a partir de las plantillas y los recursos. Pendiente de definir.
- **Aprendizaje:** llena los slots y ajusta las reglas con ejemplos. Es el paso difícil y sigue abierto.
- **Salida:** los archivos del modelo.

Plantillas y slots no escalan igual: un humano define cientos de plantillas y la máquina llena millones de slots. Una etapa posterior podría hacer que Pattern proponga plantillas nuevas, marcadas como propuesta hasta que alguien las apruebe.

### Formato del modelo: archivo .pttn

Un solo `.zip` comprimido con DEFLATE (formato estándar, disponible en la librería estándar de Python):

| Parte | Qué contiene | ¿Necesario para correr? |
| --- | --- | --- |
| `manifest.txt` | Versión del formato, hashes y perfil | **Sí** |
| `data/` | Todo lo que se entrenó | No |
| `dataProcess/` | Cómo el modelo entendió esa data | No |
| `model/rules.txt` | Las reglas que aprendió; se genera antes que los slots | No |
| `model/slots.txt` | Los slots finales: cómo entendió el modelo que funcionan esas reglas. Cada slot lleva anotados los IDs de las reglas de las que nació | **Sí** |
| `model/slots_requirements.txt` | Se genera al final a partir de `slots.txt`; lista qué reglas (por ID) necesita cada slot | **Sí** |
| `preferences` | Qué hace el modelo (si tiene modelo de mundo, si revisa la frase completa); propuesto como archivo declarativo, no código ejecutable | **Sí** |

**Archivos necesarios para una corrida.** Técnicamente, un `.pttn` solo necesita cuatro archivos para correr: `preferences`, `slots_requirements`, `slots` y `manifest`. Todo lo demás (`data/`, `dataProcess/` y `rules.txt`) sirve para entrenar, auditar y regenerar, pero no para ejecutar el modelo. El perfil Space 3 (ver abajo) es justamente ese conjunto mínimo.

Ejemplo de líneas:

```
# rules.txt
R12  cae(vidrio) + destino(baldosa) -> rompe   n=40 r=2
R13  morder.suj = animal                        n=12 r=3

# slots.txt
vaso    material=vidrio:0.7  peso=150-400g  [R12]
morder  suj=animal  obj=solido  [R13]
lamer   <morder  obj=liquido|solido  [R13]

# slots_requirements.txt
vaso    R12
morder  R13
lamer   R13
```

Los IDs de `slots_requirements.txt` ya están anotados en `slots.txt`, porque cada slot sale de una regla de `rules.txt`. Por eso los dos archivos funcionan sin `rules.txt` en Space 3. La notación `[R12]` en `slots.txt` es una propuesta mía.

`<morder` significa que el slot hereda de `morder` y solo anota lo que cambia.

Los IDs de reglas no se reutilizan: una regla retirada queda marcada como retirada. Una regla editada a mano se marca con `*`, porque `n` y `r` ya no reflejarían los datos.

### Modo Space

Un flag que genera un archivo nuevo (`pattern.space.pttn`) sin lo que ya no hace falta para correr el modelo. Nunca modifica el archivo completo.

- **Space 1:** quita `data/`.
- **Space 2:** quita también `dataProcess/`.
- **Space 3:** quita también `rules.txt`. Es el mínimo para una corrida: quedan solo `manifest`, `slots`, `slots_requirements` y `preferences`.

Cada nivel corta la cadena un eslabón más arriba, y el `manifest` anota el perfil y los hashes de lo eliminado. Es irreversible: un archivo Space no permite regenerar reglas ni auditar hasta el texto original. Como Space 3 ya contiene los cuatro archivos necesarios, no existe un perfil más pequeño que siga corriendo.

### Preguntas abiertas

1. **Generación:** cómo se arman los slots vacíos a partir de plantillas y recursos.
2. **Aprendizaje:** quién propone y ajusta las reglas sin ser una red opaca. Candidato: subir por una jerarquía de categorías hasta lo más bajo que cubra los ejemplos, y bajar un nivel si la regla deja pasar frases corrompidas (que funcionan como ejemplos negativos gratis).
3. **Recursos:** cómo convertir cada formato (diccionario, gramática, base semántica) en reglas sin escribir a mano un conversor por cada uno. Candidato: un adaptador chico por formato.
4. **Conflictos:** qué pasa cuando dos recursos se contradicen, o cuando un recurso y el texto no coinciden.
5. **Verbo y sustantivo:** si esa distinción se aprende del texto o se da dentro de las plantillas.
6. **Escala:** revisión humana de millones de slots (legible significa poder abrir cualquier slot y ver por qué existe), carga bajo demanda y choques entre reglas.
7. **Gestión de `slots_requirements`:** cómo se mantiene sincronizado cuando se edita una regla o un slot a mano.

## Próximos pasos

1. **Definir la generación y el aprendizaje** (las dos preguntas abiertas centrales).
2. **Probar la meta mínima:** el verbo "morder" con pocos ejemplos, midiendo si separa frases bien y mal usadas y si cita la regla.
3. **Reforzar la prueba del v0.** Unas 1.000 tripletas, 3 semillas por modelo y el transformer entrenado hasta el final de su programa.
4. **Mejorar Pattern.** Resolver el sentido de cada palabra y usar categorías más finas que las 26 de WordNet.
5. **Agregar modelo de mundo y simulación.** Probar con frases sobre objetos que caen y chocan, usando un motor de física 2D.
6. **Buscar prior art.** Revisar gramáticas inducidas, preferencias de selección sobre WordNet y sistemas neuro-simbólicos para saber qué tan original es la idea.

---

NOTA IMPORTANTE: Radium ayudo con la versión 3, se me habia olvidado acreditarlo, y fue el principal causante de malentiender el problema 8, tambien el problema 7 esta resuelto gracias a que si editas rules.txt o slots.txt y corres el programa automáticamente actualizara slots_requirements.txt, eso si, con Space no se puede