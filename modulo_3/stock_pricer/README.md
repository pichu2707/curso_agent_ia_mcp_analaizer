# Stock Pricer: un equipo jerárquico que investiga empresas en las noticias

## Qué es y qué problema resuelve

Este ejercicio usa CrewAI para automatizar una pequeña investigación: buscar empresas que aparezcan en las noticias de un sector, analizarlas, escoger una y avisar al usuario. El sector está fijado en `Tecnología` en [`main.py`](src/stock_pricer/main.py).

Es un ejercicio técnico sobre coordinación de agentes. **No es asesoramiento de inversión**, y sus resultados no deben usarse para tomar decisiones con dinero. A pesar del nombre del proyecto, no calcula precios de acciones.

## El equipo

Los agentes están en [`agents.yaml`](src/stock_pricer/config/agents.yaml):

- **Buscador de empresas en tendencia** (`gpt-4o-mini`, de OpenAI): busca noticias con `SerperDevTool`, una herramienta de búsqueda en Google.
- **Investigador financiero** (`gpt-4o-mini`): analiza las empresas, con la misma herramienta de búsqueda.
- **Seleccionador** (`gemini-2.5-flash-lite`, de Google): elige una empresa y dispone de una herramienta propia que envía notificaciones al móvil mediante Pushover.
- **Mánager** (`gpt-4o`): coordina y delega el trabajo.

## Cómo colaboran

El proceso es **jerárquico**: en lugar de limitarse a una cadena fija, un agente mánager reparte las tareas y puede delegar en los demás. Las tareas de [`tasks.yaml`](src/stock_pricer/config/tasks.yaml) son tres:

1. `find_trending_companies` devuelve una lista estructurada de empresas, con nombre, símbolo bursátil y motivo.
2. `research_trending_companies` recibe esa lista y entrega un informe estructurado con posición de mercado, perspectivas y potencial.
3. `pick_best_company` recibe la investigación, envía una notificación y redacta la decisión.

Las salidas estructuradas se definen con Pydantic en [`crew.py`](src/stock_pricer/crew.py): son modelos que obligan a la respuesta a tener unos campos concretos.

El equipo tiene además memoria de largo plazo, de corto plazo y de entidades, guardada en la carpeta `memory/`. La idea es recordar ejecuciones anteriores, por ejemplo para no repetir empresas.

## Qué ocurrió en la ejecución guardada

La [lista de empresas](<output/trending_companies_Tecnolog%C3%ADa.json>) contiene tres nombres: SiliconCatalyst.UK, ChatGPT y Telefonica. Dos figuran con el símbolo «N/A».

El [informe de investigación](<output/research_report_Tecnolog%C3%ADa.json>) solo analiza una: SiliconCatalyst.UK. La tarea pide un análisis de cada empresa, pero el modelo de datos `TrendingCompanyReserach` tiene sitio para una sola.

La [decisión final](<output/selected_company_Tecnolog%C3%ADa.json>) escoge «ChatGPT (OpenAI)». ChatGPT es un producto, no una empresa cotizada. El documento comenta las otras dos candidatas, aunque el informe estructurado guardado no recoge datos sobre ellas, y no aporta cifras financieras. Aunque el archivo termina en `.json`, su contenido es texto en Markdown.

La base de datos de memoria conserva evaluaciones de las tareas, con puntuaciones entre 7 y 9, y sugerencias como incluir métricas financieras. Esas notas automáticas no garantizan que el resultado sea correcto. Los archivos guardados tampoco permiten saber si la notificación llegó.

## Qué funciona bien y qué limitaciones tiene

El recorrido completo produce los tres archivos, combina modelos de dos proveedores, usa búsqueda web y muestra cómo conectar una herramienta propia.

Las limitaciones son importantes. El investigador solo puede devolver una empresa. El ganador no es una sociedad en la que se pueda invertir. No se verifica ninguna fuente ni se guardan enlaces. En la herramienta de notificaciones, [`push_tool.py`](src/stock_pricer/tools/push_tool.py), el atributo está escrito como `args_schemas` en lugar de `args_schema`, por lo que el esquema definido no se asigna como se pretendía. Además, la herramienta responde que el aviso se envió sin comprobar la respuesta del servicio.

## Qué enseña

Es un buen punto de partida para hablar de procesos jerárquicos, del papel de un mánager, de la memoria entre ejecuciones y de las salidas estructuradas. La lección principal es que una respuesta con el formato correcto puede estar incompleta o partir de una premisa equivocada: el esquema de datos condiciona lo que el agente puede decir, y hace falta validar el contenido, no solo la forma.

## Cómo ejecutarlo

Necesitas Python 3.10 o superior (inferior a 3.14), [uv](https://docs.astral.sh/uv/) y estas variables: `OPENAI_API_KEY`, `GEMINI_API_KEY`, `SERPER_API_KEY`, `PUSHOVER_USER` y `PUSHOVER_TOKEN`. No necesita Docker.

```bash
cd modulo_3/stock_pricer
cp .template.env .env   # y rellena las variables
uv run --env-file .env run_crew
```

La ejecución sobrescribe los archivos de `output/` y modifica la memoria de `memory/`, que influye en ejecuciones posteriores. Haz una copia de ambas carpetas si quieres conservarlas.
