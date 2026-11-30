# Ondo · starter kit

Punto de partida para construir, con un asistente de IA, el agente conversacional de atención al cliente de Ondo, una tienda online ficticia de bicicletas eléctricas.

Aquí no hay código, ni especificaciones, ni `AGENTS.md`. Solo está lo que tendría un equipo el primer día: la nota en la que el cliente cuenta qué quiere.

| Fichero | Qué es |
|---|---|
| `encargo.md` | La nota de Ondo: quiénes son, qué les pasa, qué quieren, qué les preocupa y su información de cara al cliente |
| `.gitignore` | Para que `.env`, el entorno virtual y los datos generados no se suban nunca |

## El recorrido

Con el asistente (el chat de VS Code, Codex o Claude Code), y con los prompts de la guía del ejercicio:

1. Del encargo a las preguntas: qué falta, qué se contradice y qué habría que inventar.
2. Las respuestas: decides tú los huecos.
3. De la intención a las especificaciones, en `specs/`.
4. Revisión de las especificaciones.
5. El stack: qué librerías instalar y por qué.
6. `AGENTS.md`, con las convenciones de [agents.md](https://agents.md/).
7. El plan de construcción, en `PLAN.md`.
8. Construir tarea a tarea, con los tests primero.

## Cómo empezar

```bash
git clone -b starter-kit https://github.com/alamasfu10/ondo-agente.git ondo-starter-kit
cd ondo-starter-kit
git checkout -b mi-agente
```

Abre la carpeta en tu editor y sigue la guía. Haz un commit antes de cada prompt que cambie ficheros, para poder volver atrás.

La rama `starter-kit-solucion` tiene una solución de referencia (respuestas, specs, `AGENTS.md` y plan). Mírala al terminar, no antes.
