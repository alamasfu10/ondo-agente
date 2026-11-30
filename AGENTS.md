# AGENTS.md

## Project overview

- Agente conversacional de atención al cliente de Ondo, una tienda online ficticia de bicicletas eléctricas. Atiende por chat (consola y Telegram) y por voz en el navegador.
- El encargo del cliente está en `encargo.md` y las respuestas a sus huecos, en `respuestas.md`. Lo que tiene que hacer el agente está en `specs/`: es la fuente de verdad.
- El orden de construcción está en `PLAN.md`. Trabaja una tarea cada vez.
- Estructura:
  - `scripts/`: generador de datos simulados.
  - `data/`: datos simulados y base de conocimiento. `data/estado/` guarda lo que crea el agente y no va a git.
  - `ondo_mcp/`: servidor MCP con las herramientas de `specs/herramientas.md`.
  - `agente/`: estado, llamadas al modelo, flujo del turno y un fichero por flujo en `agente/flujos/`.
  - `canales/`: consola, Telegram y voz.
  - `evaluacion/`: escenarios, cliente simulado, comprobaciones, juez y suite.
  - `tests/`: un fichero por pieza.

## Setup commands

- Python 3.11 o superior, con entorno virtual en `.venv/`.
- Crear el entorno: `python3 -m venv .venv` (Windows: `py -m venv .venv`).
- Instalar: `.venv/bin/python -m pip install -r requirements.txt` (Windows: `.venv\Scripts\python -m pip install -r requirements.txt`).
- Ejecuta Python siempre desde `.venv`, aunque la terminal no lo tenga activado.
- Configuración: copia `.env.example` como `.env`. Cada punto de entrada la carga al arrancar con `load_dotenv()`.
- Variables: `OPENAI_API_KEY`, `OPENAI_MODEL` (por defecto `gpt-4.1-mini`), `ONDO_HOY`, `ONDO_AHORA`, `ONDO_ESTADO` y `TELEGRAM_BOT_TOKEN`.

## Build and test commands

- Tests: `.venv/bin/python -m pytest`
- Generar datos: `.venv/bin/python scripts/generar_datos.py`
- Servidor MCP: `.venv/bin/python -m ondo_mcp.server`
- Consola: `.venv/bin/python -m canales.consola --traza`
- Telegram: `.venv/bin/python -m canales.telegram_bot`
- Voz: `.venv/bin/python -m canales.voz`
- Evaluación: `.venv/bin/python -m evaluacion.suite` (o `--solo <id>`)

Los comandos aparecen a medida que se construye cada pieza. Ejecuta los tests antes de dar una tarea por terminada.

## Code style guidelines

- Las decisiones con consecuencias van en código, no en el prompt: qué dato falta, qué herramienta se llama, cuándo se confirma y cuándo se pasa a una persona. El modelo interpreta y redacta; nada más (`specs/arquitectura.md`).
- Lo que devuelve el modelo se valida contra un esquema. Nunca se parsea texto libre.
- Las reglas de negocio (plazos, importes, horario, número de intentos) son constantes con nombre y salen de `specs/politicas.md`.
- Las herramientas devuelven un diccionario y nunca lanzan una excepción hacia el agente (`specs/herramientas.md`).
- Nombres de funciones, variables y comentarios en español, como en las specs. Código y nombres de librerías, en inglés.
- Usa solo las librerías de `requirements.txt`. Si dudas de una firma, búscala en `.venv/lib/python*/site-packages/` antes de suponerla.

## Testing instructions

- Tests primero: escribe los tests de la tarea, comprueba que fallan por la razón esperada y después implementa lo mínimo para que pasen.
- Un test por regla o por conversación de ejemplo de la spec, con un comentario que cite la spec y la regla.
- Los tests no usan red ni clave: el modelo y las herramientas se sustituyen por versiones falsas que devuelven datos fijos. `ONDO_HOY` y `ONDO_AHORA` se fijan en los tests.
- La evaluación de `evaluacion/` sí usa el modelo real y no forma parte de `pytest`.
- No cambies un test ni lo que espera un escenario para que pase. Si crees que está mal, dilo.

## Working with specs

- Antes de cada tarea, lee las specs que cita `PLAN.md`.
- Si una spec no dice algo que necesitas, o dos specs se contradicen, para y pregunta, citando el fichero y la frase. No lo decidas tú.
- No añadas nada que ninguna spec pida.
- Al terminar una tarea, resume en pocas líneas qué ficheros has cambiado, qué regla cubre cada test y qué dudas te quedan.

## Security considerations

- Las claves van en `.env`, que no se sube a git. Nunca las imprimas ni las escribas en un fichero que sí se suba.
- Nunca se dan datos de un pedido a quien no es su titular (`specs/flujos/pedido.md`).
- Una acción con efecto (reservar, devolver) solo se ejecuta tras un sí claro del cliente.
- Los datos son simulados. No uses datos reales de personas.

## Commit instructions

- Un commit antes de empezar cada tarea, para poder volver atrás: `git add -A && git commit -m "Antes de la tarea N"`.
- Un commit al terminarla, con los tests en verde.
