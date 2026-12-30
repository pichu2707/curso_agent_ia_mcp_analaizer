# Debater: dos discursos enfrentados y un juez

## Qué es y qué problema resuelve

Este ejercicio usa CrewAI para simular un debate. Se plantea una moción, se redacta un argumento a favor y otro en contra, y un juez decide cuál resulta más convincente. Sirve para explorar las dos caras de una cuestión y para observar cómo un modelo de lenguaje evalúa texto generado por otro.

La moción está fijada en [`main.py`](src/debater/main.py): «Hay necesidad de crear leyes estrictas para regular los LLMs». LLM son las siglas en inglés de los grandes modelos de lenguaje.

## El equipo

Hay dos agentes, definidos en [`agents.yaml`](src/debater/config/agents.yaml).

El primero, `debater`, es un orador que presenta argumentos claros y concisos. Usa `gpt-4o-mini` de OpenAI. Un detalle importante es que el mismo agente defiende las dos posturas: primero argumenta a favor y después en contra.

El segundo, `judge`, es un juez imparcial que debe decidir basándose únicamente en la lógica y la calidad de los argumentos, sin tener en cuenta sus propias opiniones. Usa un modelo de otro proveedor, `claude-3-7-sonnet-latest` de Anthropic.

Ninguno de los dos tiene herramientas, así que no buscan información: argumentan con lo que el modelo ya sabe.

## Cómo colaboran

El proceso es secuencial, con tres tareas definidas en [`tasks.yaml`](src/debater/config/tasks.yaml):

1. `propose`: el orador redacta el argumento a favor y se guarda en `output/propose.md`.
2. `oppose`: el mismo orador redacta el argumento en contra, en `output/oppose.md`.
3. `decide`: el juez evalúa ambos y escribe su veredicto en `output/decide.md`.

Las tareas no declaran de forma explícita un campo `context` que indique qué salidas recibe cada una. Según el comportamiento por defecto de CrewAI en los procesos secuenciales, las tareas posteriores reciben como contexto las salidas anteriores, y así es como el juez conocería los dos argumentos. El código de este proyecto no lo configura por sí mismo. No hay salidas estructuradas ni memoria.

## Qué ocurrió en la ejecución guardada

El [argumento a favor](output/propose.md) se centra en los riesgos: desinformación, manipulación de la opinión pública y sesgos. Sostiene que una regulación estricta obligaría a las empresas a ser transparentes y responsables.

El [argumento en contra](output/oppose.md) advierte de que las leyes rígidas «pueden sofocar la innovación», señala que los legisladores pueden carecer de conocimientos técnicos y propone como alternativa la autorregulación de la industria y la educación.

El [veredicto](output/decide.md) da la razón a la postura a favor. El juez considera que la parte contraria no explica cómo se mitigarían los riesgos sin regulación, y que su propuesta «carece de mecanismos concretos para garantizar el cumplimiento». También reconoce como legítima la preocupación por la falta de conocimiento técnico, pero concluye que eso aconseja regular con asesoramiento, no dejar de regular.

Este veredicto es el resultado de una ejecución concreta. No es una respuesta objetiva sobre si hay que regular, y otra ejecución podría llegar a una conclusión distinta.

## Qué funciona bien y qué limitaciones tiene

El flujo es corto y fácil de seguir, deja tres archivos que se pueden leer en orden y produce un veredicto razonado. Separar el modelo que argumenta del modelo que juzga es una buena decisión de diseño.

Entre las limitaciones, no hay turnos de réplica: cada postura habla una sola vez. Los argumentos son bastante generales, sin datos ni fuentes. Al escribir las dos partes el mismo modelo, el debate tiene poca variedad de estilo. Además, el proyecto no comprueba si el juez favorece la postura que se presenta primero o el texto más largo; para saberlo habría que repetir el debate cambiando el orden.

En el código hay una curiosidad: [`crew.py`](src/debater/crew.py) declara las rutas de configuración como anotaciones de tipo y con otros nombres (`agents` y `tasks`), de modo que, previsiblemente, funciona porque CrewAI usa por defecto las rutas habituales.

## Qué enseña

Permite conversar sobre la evaluación de modelos con otros modelos, los posibles sesgos de un juez automático, la diferencia entre persuadir y tener razón, y el efecto de asignar un modelo distinto a cada papel. También plantea qué habría que añadir para que fuera un debate de verdad: réplicas, búsqueda de evidencias o varios jueces.

## Cómo ejecutarlo

Necesitas Python 3.10 o superior (inferior a 3.14) y [uv](https://docs.astral.sh/uv/). Este proyecto no incluye plantilla de variables de entorno: crea a mano un archivo `.env` en `modulo_3/debater` con `OPENAI_API_KEY` y `ANTHROPIC_API_KEY`.

```bash
cd modulo_3/debater
uv run --env-file .env run_crew
```

El modelo del juez puede haber dejado de estar disponible; si la llamada falla, cambia su nombre en `agents.yaml`. Cada ejecución sobrescribe los archivos de `output/`. Para debatir otro tema, modifica la moción en `main.py`.
