# Agentes de IA con Python: de la primera llamada a un equipo de agentes

Ejercicios prácticos para aprender a construir agentes de IA, de menos a más: empiezan con una llamada a un modelo y acaban con un equipo de agentes que diseña, programa y prueba una aplicación.

![Traza de un agente de ventas que usa herramientas y delega el envío en otro agente](modulo_2/images/image-platform.png)

*Traza del módulo 2: un agente coordina a varios vendedores y delega el correo en otro agente.*

## El recorrido

| Módulo | Pregunta que responde | Tecnología |
|---|---|---|
| [1. Fundamentos](modulo_1) | ¿Qué hace falta para que un modelo use herramientas? | APIs de OpenAI, Anthropic, Gemini y Ollama; Gradio |
| [2. Agentes que colaboran](modulo_2) | ¿Cómo se reparten el trabajo varios agentes? | OpenAI Agents SDK |
| [3. Equipos de agentes](modulo_3) | ¿Cómo se organiza un equipo con roles y tareas? | CrewAI |

## Pruébalo sin claves

Esta aplicación de simulación de inversiones la escribió el equipo de agentes del módulo 3. Solo necesitas [uv](https://docs.astral.sh/uv/):

```bash
git clone https://github.com/pichu2707/curso_agent_ia_mcp_analaizer.git
cd curso_agent_ia_mcp_analaizer/modulo_3/engineering_team/output
uv run --no-project --with gradio python app.py
```

Abre la dirección que aparece en la terminal, crea una cuenta y haz una operación.

## Los ejercicios

### Módulo 1. Fundamentos

| Ejercicio | Qué se aprende |
|---|---|
| [1_clase](modulo_1/1_clase.ipynb) | Primera llamada a un modelo: genera una pregunta y la responde |
| [2_clase](modulo_1/2_clase.ipynb) | Comparar varios modelos y usar otro como juez |
| [3_clase](modulo_1/3_clase.ipynb) | Un chat que responde sobre una persona y un evaluador que corrige sus respuestas |
| [4_clase](modulo_1/4_clase.ipynb) | Dar herramientas al chat: guardar contactos y avisar al móvil |
| [app.py](modulo_1/app.py) | Todo lo anterior convertido en aplicación |

### Módulo 2. Agentes que colaboran

| Ejercicio | Qué se aprende |
|---|---|
| [1_clase](modulo_2/1_clase.ipynb) | Crear un agente y seguir su traza |
| [2_clase](modulo_2/2_clase.ipynb) | Agentes en paralelo y agentes usados como herramientas |
| [3_clase](modulo_2/3_clase.ipynb) | Delegar en otro agente, combinar proveedores y poner límites a la entrada |
| [4_clase](modulo_2/4_clase.ipynb) | Investigación en varios pasos con salidas estructuradas |
| [ejercicio](modulo_2/ejercicio) | La investigación convertida en aplicación (ver [limitaciones](#limitaciones-conocidas)) |

### Módulo 3. Equipos de agentes

| Proyecto | Equipo | Resultado |
|---|---|---|
| [coder](modulo_3/coder) | Un programador que escribe y ejecuta su código | [Aproximación de π](modulo_3/coder/output/coder_and_output.txt) |
| [debater](modulo_3/debater) | Un modelo defiende y ataca una moción; otro decide | [A favor](modulo_3/debater/output/propose.md), [en contra](modulo_3/debater/output/oppose.md) y [veredicto](modulo_3/debater/output/decide.md) |
| [stock_pricer](modulo_3/stock_pricer) | Un gestor coordina búsqueda, análisis y selección de empresas | [Informes](modulo_3/stock_pricer/output) |
| [engineering_team](modulo_3/engineering_team) | Responsable técnico, backend, frontend y pruebas | [Diseño, código y tests](modulo_3/engineering_team/output) |
| [financial_researche](modulo_3/financial_researche) | Investigación y redacción | En reparación |

`stock_pricer` es un ejercicio técnico, no una recomendación de inversión.

## Cómo ejecutar el resto

**1. Prepara las claves.** Copia `.template.env` como `.env` y rellena solo las que necesites. El archivo `.env` está excluido de Git.

| Para | Claves |
|---|---|
| Casi todos los ejercicios | `OPENAI_API_KEY` |
| Comparar modelos, `debater` y `engineering_team` | `ANTHROPIC_API_KEY` |
| `modulo_1/3_clase`, `modulo_2/3_clase` y `stock_pricer` | `GEMINI_API_KEY` |
| Avisos al móvil | `PUSHOVER_USER`, `PUSHOVER_TOKEN` |
| Envío de correo en el módulo 2 | `SENDGRID_API_KEY` |
| `stock_pricer` | `SERPER_API_KEY` |
| `modulo_1/3_clase` | `API_GPT` |
| `modulo_2/3_clase` | `DEEPSEEK_API_KEY` |

**2. Módulos 1 y 2** (Python 3.11):

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r modulo_1/requirements.txt anthropic sendgrid
cd modulo_1 && python app.py
```

Los notebooks se abren con Jupyter o VS Code usando ese mismo entorno.

**3. Módulo 3** (Python 3.10 a 3.13). Cada proyecto es independiente, tiene su propio README y lee las claves de un archivo `.env` en su carpeta:

```bash
cd modulo_3/debater
uv run --env-file .env run_crew
```

`coder` y `engineering_team` ejecutan el código que generan dentro de Docker, así que debe estar en marcha.

## Guion para una presentación

1. **Una herramienta** (`modulo_1/app.py`): el modelo deja de solo hablar y empieza a actuar.
2. **Dos posturas** (`debater`): roles distintos y un juez, con los resultados ya guardados.
3. **Un equipo** (`engineering_team`): del encargo a una aplicación que se puede abrir. Funciona sin claves ni conexión con los modelos.

## Limitaciones conocidas

- La aplicación de `modulo_2/ejercicio` planifica las búsquedas, pero no llega a ejecutarlas: el informe se redacta sin consultar la web.
- `financial_researche` no arranca: su código y su configuración describen equipos distintos.
- Son ejercicios de 2025. Algunos modelos pueden haberse retirado y habrá que cambiar su nombre.
- Los ejercicios no incluyen todavía ningún servidor ni cliente MCP.

## ¿Hablamos?

¿Quieres aplicar agentes de IA en tu empresa? Escríbeme a [hola@javilazaro.es](mailto:hola@javilazaro.es?subject=Agentes%20de%20IA%20para%20mi%20empresa) y cuéntame qué te gustaría automatizar.

## Autor y licencia

Javi Lázaro · [javilazaro.es](https://javilazaro.es) · Licencia [Apache 2.0](LICENSE)
