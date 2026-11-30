# Ondo · starter kit, solución de referencia

Una solución posible del recorrido que empieza en la rama `starter-kit`: del encargo de Ondo a las especificaciones, el `AGENTS.md` y el plan de construcción. No trae código: el código lo escribe el asistente siguiendo el plan. El kit de clase (rama `dia3`) es una implementación completa de estas mismas specs.

Tu versión no tiene que coincidir. Sirve para comparar qué decidiste distinto y por qué.

| Fichero | Qué es |
|---|---|
| `encargo.md` | La nota de Ondo, igual que en `starter-kit` |
| `respuestas.md` | Los huecos y las contradicciones del encargo, con la respuesta que se tomó y la spec donde acaba cada una |
| `specs/` | Qué tiene que hacer el agente, por dominio |
| `AGENTS.md` | Instrucciones para el asistente, con las secciones habituales de [agents.md](https://agents.md/) |
| `PLAN.md` | Las once tareas de construcción, en orden |
| `requirements.txt` | El stack de referencia: dependencias directas con versiones exactas |
| `.env.example` | Variables de configuración |

## Specs

| Spec | Qué fija |
|---|---|
| `producto.md` | Qué hace el agente, qué no y cómo se mide |
| `conversacion.md` | Cómo habla, en chat y en voz |
| `intenciones.md` | Qué entiende de cada mensaje y los casos frontera |
| `estado.md` | Qué recuerda entre turnos |
| `arquitectura.md` | Quién decide en cada turno y cómo es un turno |
| `politicas.md` | Plazos, importes y horario: la fuente de todas las reglas de negocio |
| `datos.md` | Los datos simulados y los casos con nombre |
| `herramientas.md` | El contrato de las ocho herramientas MCP |
| `flujos/` | Pedido, cita, devolución y dudas generales, con conversaciones de ejemplo |
| `escalado.md` | Cuándo y cómo pasa a una persona |
| `canales.md` | Consola, Telegram y voz |
| `evaluacion.md` | Escenarios y criterios del juez |
