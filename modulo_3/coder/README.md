# Coder: un agente que escribe código para aproximar pi

## Qué es y qué problema resuelve

Este proyecto es un ejercicio con CrewAI, una biblioteca de Python para organizar agentes basados en modelos de lenguaje. Muestra el caso más sencillo posible: un solo agente que recibe un encargo de programación en lenguaje natural, escribe el código en Python y entrega también el resultado de ejecutarlo.

El encargo está fijado en [`main.py`](src/coder/main.py): calcular los primeros 10 000 términos de la serie 1 - 1/3 + 1/5 - 1/7 + ... y multiplicar el total por 4. Es la conocida serie de Leibniz, que converge hacia pi.

## El equipo

El equipo tiene un único miembro, llamado `coder`. En [`agents.yaml`](src/coder/config/agents.yaml) se le describe como desarrollador experto en Python y arquitecto de sistemas. Su objetivo le pide planificar cómo funcionará el código, escribirlo, ejecutarlo y comprobar la salida. Usa el modelo `gpt-4o-mini` de OpenAI.

No tiene herramientas propias declaradas, pero en [`crew.py`](src/coder/crew.py) se le permite ejecutar código con `allow_code_execution=True` en modo `safe`, que utiliza Docker para aislar la ejecución. Se le fija además un máximo de 300 segundos y de 5 reintentos.

## Cómo trabaja

El proceso es secuencial y tiene una sola tarea, `coding_task`, definida en [`tasks.yaml`](src/coder/config/tasks.yaml). La tarea recibe el encargo a través de la variable `{assignment}`, pide como resultado un archivo de texto con el código y su salida, y lo guarda en `output/coder_and_output.txt`. No hay salidas estructuradas ni memoria.

El recorrido es corto: el programa carga el encargo, CrewAI se lo entrega al agente junto con su descripción, el agente genera la respuesta y esta se escribe en disco.

## Qué ocurrió en la ejecución guardada

El archivo [`output/coder_and_output.txt`](output/coder_and_output.txt) contiene una función llamada `calculate_series`, que recorre los términos con un bucle, alterna el signo y devuelve la suma multiplicada por 4. Debajo aparece la salida:

> Salida del código: 3.1414926535900345

El valor real de pi es 3,14159265358979... Coinciden las tres primeras cifras decimales (3,141) y la cuarta ya es distinta. La diferencia es de aproximadamente 0,0001, es decir, 1/10 000, justo el inverso del número de términos sumados.

El archivo guardado permite ver el código y la cifra, pero no demuestra por sí solo cómo se ejecutó dentro de Docker ni cuántos intentos hicieron falta.

## Por qué la serie converge tan despacio

Los términos de la serie alternan entre sumar y restar, así que la suma parcial va saltando por encima y por debajo de pi. El problema es que cada término es muy poco menor que el anterior: se reducen en proporción a 1/n, no de forma exponencial. Después de 10 000 términos, lo que queda por sumar sigue teniendo un efecto del orden de una diezmilésima. Para ganar una cifra decimal más hacen falta, aproximadamente, diez veces más términos. Es un buen ejemplo de un programa correcto que aplica un método poco eficiente.

## Qué funciona bien y qué limitaciones tiene

El agente resolvió el encargo con un código breve, legible y con un resultado coherente con la teoría. La configuración también es fácil de entender, porque cabe en dos archivos pequeños.

Las limitaciones son claras. El problema es muy conocido, de modo que no pone a prueba la capacidad del modelo ante algo nuevo. No hay un segundo agente que revise el código ni pruebas automáticas que validen la respuesta. La salida incluye marcas de Markdown aunque se guarda como texto. Y el agente no comenta la precisión obtenida ni propone un método más rápido, porque nadie se lo pidió.

## Qué enseña

Este ejercicio permite hablar de varias ideas: la diferencia entre generar código y ejecutarlo; la conveniencia de ejecutar en un entorno aislado el código escrito por un modelo; cómo el enunciado de la tarea determina lo que se entrega; y que un resultado correcto no implica que el método sea el mejor. También invita a preguntarse cuándo hace falta un agente y cuándo bastaría una sola llamada al modelo.

## Cómo ejecutarlo

Necesitas Python 3.10 o superior (inferior a 3.14), [uv](https://docs.astral.sh/uv/), Docker en marcha y una clave de OpenAI en la variable `OPENAI_API_KEY`.

Desde la raíz del repositorio:

```bash
cd modulo_3/coder
cp .template.env .env   # y rellena OPENAI_API_KEY
uv run --env-file .env run_crew
```

Ten en cuenta que la ejecución sobrescribe el contenido de `output/`. Si quieres conservar el resultado guardado, haz una copia antes.
