# Engineering Team: un equipo de agentes que construye un simulador de trading

## Qué es y qué problema resuelve

Este ejercicio usa CrewAI para imitar un pequeño equipo de desarrollo. A partir de unos requisitos escritos en lenguaje natural, cuatro agentes diseñan, programan, construyen una interfaz y escriben pruebas.

El encargo, incluido en [`main.py`](src/engineering_team/main.py), es un sistema sencillo de cuentas para simular compraventa de acciones: crear una cuenta, depositar y retirar dinero, comprar y vender, calcular el valor de la cartera y la ganancia o pérdida respecto al depósito inicial, y consultar posiciones y transacciones. No debe permitir saldos negativos, compras sin fondos ni ventas de acciones que no se poseen. No maneja dinero real.

## El equipo

Los cuatro agentes están definidos en [`agents.yaml`](src/engineering_team/config/agents.yaml):

- **Líder de ingeniería** (`gpt-4o-mini`, de OpenAI): convierte los requisitos en un diseño. Es el único con `memory=True`.
- **Ingeniero backend** (`claude-3-7-sonnet-latest`, de Anthropic): escribe el módulo con la lógica. Puede ejecutar código en Docker.
- **Ingeniero frontend** (mismo modelo de Anthropic): crea una interfaz con Gradio, una biblioteca para hacer aplicaciones web desde Python.
- **Ingeniero de pruebas** (mismo modelo): escribe pruebas unitarias. También puede ejecutar código en Docker.

No tienen herramientas adicionales.

## Cómo colaboran

El proceso es secuencial. En [`tasks.yaml`](src/engineering_team/config/tasks.yaml) se encadenan cuatro tareas, y el campo `context` indica quién recibe qué:

1. `design_task` produce el diseño en `output/design.txt`.
2. `code_task` recibe ese diseño y genera el módulo de Python.
3. `frontend_task` recibe el código y genera `app.py`.
4. `test_task` recibe también el código y genera las pruebas.

El diseño fija un contrato común, los nombres de la clase y sus métodos, y el resto trabaja sobre él. No se usan salidas estructuradas: cada agente entrega texto que se guarda como archivo.

## Qué ocurrió en la ejecución guardada

En la carpeta `output/` hay cuatro archivos:

- [`design.txt`](output/design.txt): un esqueleto de la clase `Account` con sus métodos documentados.
- [`accounts.py`](output/accounts.py): la implementación, con una función `get_share_price` que devuelve precios fijos de prueba (AAPL 150, TSLA 700 y GOOGL 2800).
- [`app.py`](output/app.py): una interfaz con pestañas para la cuenta, los depósitos y retiradas, la compraventa y la información.
- [`test_accounts.py`](output/test_accounts.py): las pruebas unitarias.

Al revisar el proyecto se ejecutaron las pruebas guardadas y pasaron las 17. También se abrió la aplicación con gradio 6.34.0, y se creó una cuenta y se hizo un depósito correctamente.

## Qué funciona bien y qué limitaciones tiene

Lo más destacable es que el resultado se puede usar: las piezas encajan, los errores habituales muestran mensajes comprensibles y las pruebas cubren depósitos, retiradas, compras, ventas y cálculos.

La lectura del código revela huecos que las pruebas no detectan. Al comprar o vender no se comprueba que la cantidad sea positiva, así que una cantidad negativa se aceptaría. Además, la ganancia se calcula restando solo el depósito inicial, de modo que un depósito posterior aparece como beneficio. La interfaz mantiene una única cuenta en memoria, pensada para un solo usuario, y los datos se pierden al cerrarla.

Hay también algo que conviene revisar en la configuración: la ruta de salida del código es `output/{module_name}.py` y `module_name` ya vale `accounts.py`, lo que daría `accounts.py.py`. El archivo guardado se llama `accounts.py`, y no se sabe a qué se debe la diferencia.

## Qué enseña

Sirve para hablar de la división del trabajo entre agentes, del valor de un diseño previo como contrato, de por qué asignar modelos distintos a tareas distintas y de un punto esencial: que las pruebas pasen no significa que el programa esté libre de errores, sobre todo si las escribe el mismo modelo que escribió el código.

## Cómo probar la aplicación sin claves

Solo hace falta [uv](https://docs.astral.sh/uv/), sin ninguna clave de API:

```bash
cd modulo_3/engineering_team/output
uv run --no-project --with gradio python app.py
```

## Cómo ejecutar el equipo completo

Necesitas Python 3.10 o superior (inferior a 3.14), Docker en marcha y las variables `OPENAI_API_KEY` y `ANTHROPIC_API_KEY`.

```bash
cd modulo_3/engineering_team
cp .template.env .env   # y rellena las dos claves
uv run --env-file .env run_crew
```

El modelo de Anthropic configurado puede haber dejado de estar disponible; si falla, cámbialo en `agents.yaml`. La ejecución sobrescribe los archivos de `output/`, así que guarda antes una copia si quieres conservar los actuales.
