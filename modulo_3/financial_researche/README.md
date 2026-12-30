# Financial Researche: un proyecto que no funciona, y por qué

## Estado actual

**Este proyecto no se puede ejecutar tal como está.** El código y la configuración describen dos equipos distintos. Se conserva porque el fallo es instructivo. No hay ninguna salida guardada, así que no existen resultados que mostrar.

## Qué se pretendía hacer

La configuración, escrita en inglés, plantea un equipo para redactar artículos largos sobre plataformas de apuestas deportivas con criptomonedas, destinados a una publicación web.

En [`agents.yaml`](src/financial_researche/config/agents.yaml) hay dos agentes:

- `researcher`, con el modelo `gpt-4o` de OpenAI, encargado de recopilar plataformas, licencias, comisiones, mercados de apuestas y reputación para un deporte concreto, indicado con la variable `{sport}`.
- `writer`, con el modelo `gemini-2.5-flash-lite` de Google, encargado de convertir esos datos en un artículo en Markdown de unas 8500 palabras.

En [`tasks.yaml`](src/financial_researche/config/tasks.yaml) hay dos tareas, `research_task` y `writer_task`, pensadas para ir una detrás de otra: la segunda recibe la primera como contexto. El artículo debía copiar la estructura de un documento de referencia llamado `gambling-football.md`, que no está en el repositorio.

## Qué describe el código

El archivo [`crew.py`](src/financial_researche/crew.py) corresponde a otra idea: un selector de acciones. Define una clase `StockPicker` con los agentes `trending_company_finder`, `financial_research` y `stock_picker`, más un mánager; declara tres tareas sobre empresas en tendencia, un proceso jerárquico, búsqueda web con `SerperDevTool` y modelos de datos para empresas. Se parece mucho al proyecto [Stock Pricer](../stock_pricer/README.md).

## Por qué falla

Según la lectura del código, hay varios problemas encadenados:

1. [`main.py`](src/financial_researche/main.py) importa `financial_researche.src.financial_researche.crew`, una ruta que no corresponde al paquete instalado, y además importa `stock_pricer.crew`, que pertenece a otro proyecto y no figura entre las dependencias.
2. `crew.py` busca en la configuración agentes y tareas que no existen. Los nombres de los archivos YAML no coinciden con los que pide el código.
3. `main.py` envía las variables `sector` y `current_date`, mientras que los textos de la configuración esperan `sport`.
4. Falta el documento de referencia del que depende el artículo.

El primer error que aparecería es el de importación, y taparía todos los demás hasta que se corrigiese.

## Qué habría que arreglar

Primero hay que decidir qué equipo se quiere. Para recuperar el generador de artículos:

- Reescribir `crew.py` con los agentes `researcher` y `writer` y las tareas `research_task` y `writer_task`, en un proceso secuencial.
- Corregir las importaciones de `main.py` para usar solo `financial_researche.crew`.
- Pasar la variable `sport` al iniciar el equipo.
- Añadir el documento `gambling-football.md` y asegurarse de que los agentes puedan leerlo, ya que mencionar un nombre de archivo en las instrucciones no les da su contenido.
- Dar al investigador una herramienta de búsqueda, porque se le pide información actual.
- Revisar la extensión pedida y prever una verificación humana de los datos sobre licencias y plataformas.

El archivo `requirements.txt` incluye además una ruta local de Windows, de modo que es preferible instalar las dependencias a partir de `pyproject.toml` con uv.

## Qué enseña

En CrewAI, la configuración y el código están separados pero unidos por los nombres. Si se copia un proyecto como plantilla y solo se cambia una de las dos mitades, el resultado parece completo a primera vista y no lo está. La variable de entrada, los nombres de agentes y tareas, las importaciones y los archivos de referencia forman un contrato que conviene comprobar.

También muestra la utilidad de ejecutar un proyecto de principio a fin antes de darlo por terminado, y de añadir una prueba mínima que cargue el equipo sin llamar a ningún modelo: detectaría estos desajustes sin coste.

## Cómo ejecutarlo una vez corregido

Los pasos serían los habituales:

```bash
cd modulo_3/financial_researche
cp .template.env .env
uv run --env-file .env run_crew
```

Con la configuración actual harían falta `OPENAI_API_KEY` y `GEMINI_API_KEY`, además de `SERPER_API_KEY` si se usa la búsqueda web. Hoy estos comandos terminan en error.
