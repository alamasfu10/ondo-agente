# PLAN · Orden de construcción del agente de Ondo

Once tareas. Cada una se hace en una conversación nueva con el asistente, con un commit antes y otro después, y con los tests primero (`AGENTS.md`, «Testing instructions»).

El orden va de lo que no depende del modelo a los canales: primero los datos y las herramientas, después el cerebro del turno, luego cada flujo, la evaluación y, al final, Telegram y la voz. Quien empieza por la voz depura dos cosas a la vez.

Los números de tarea solo existen en este fichero. Las specs no los nombran.

## Tarea 1 · Datos simulados

- Specs: `datos.md`, `politicas.md`.
- Se construye: el generador de datos con semilla fija (catálogo, talleres, clientes, pedidos, casos con nombre y base de conocimiento) y la lectura de fechas relativas con `ONDO_HOY`.
- Tests primero: los de «Cómo se comprueba» de `datos.md`.
- Hecho cuando: el generador da los mismos ficheros dos veces seguidas y los tests pasan.

## Tarea 2 · Servidor MCP

- Specs: `herramientas.md`, `politicas.md`.
- Se construye: el servidor MCP con las ocho herramientas, la carpeta de estado (`ONDO_ESTADO`) y el horario con `ONDO_AHORA`.
- Tests primero: cada respuesta y cada error de la spec, sin red; `buscar_conocimiento` con embeddings falsos.
- Hecho cuando: los tests pasan y el servidor arranca y espera por stdio.

## Tarea 3 · Primer turno y consola

- Specs: `arquitectura.md`, `estado.md`, `intenciones.md`, `conversacion.md`, `canales.md` («Consola»).
- Se construye: el estado, interpretar con salida estructurada, la lista de palabras de peligro, redactar para chat y para voz, el acceso a las herramientas, un turno mínimo (interpretar, saludar, redactar), la entrada única al agente y la consola con traza.
- Tests primero, con un modelo falso: «quemado» fuerza seguridad, el idioma se guarda, redactar recibe el borrador y no añade nada.
- Hecho cuando: los tests pasan y, con la clave, la consola saluda, dice que es una IA y responde en el idioma del cliente.

## Tarea 4 · Ruta completa: identificar, reparar y escalar

- Specs: `arquitectura.md`, `escalado.md`, `politicas.md` («Atención al cliente», «Seguridad»).
- Se construye: la ruta en el orden de la spec y los nodos identificar, reparar, escalar y ya_escalado.
- Tests primero: cada disparador de escalado, los tres intentos de reparar, que con un caso abierto la seguridad no abre otro, que el canal llega al caso y que ya_escalado en voz no pide escribir.
- Hecho cuando: los tests pasan y, en la consola, «quiero hablar con una persona» abre un caso y una batería que huele a quemado da las instrucciones y abre un caso urgente.

## Tarea 5 · Flujo de pedido

- Specs: `flujos/pedido.md`.
- Tests primero: uno por regla y por conversación de ejemplo, con herramientas falsas.
- Hecho cuando: los tests pasan; en la consola, Lucía (C001) consulta su pedido y Andrés (C008) no consigue ningún dato de OND-10231.

## Tarea 6 · Flujo de cita

- Specs: `flujos/cita.md`, `politicas.md` («Talleres y citas»).
- Tests primero: elegir hueco, ninguno me va bien, no entender la elección, confirmar, respuesta ambigua que no reserva, hueco ocupado al reservar y ciudad sin taller.
- Hecho cuando: los tests pasan; en la consola, Hugo (C026) reserva una revisión en Madrid.

## Tarea 7 · Flujo de devolución

- Specs: `flujos/devolucion.md`, `politicas.md` («Devoluciones»).
- Tests primero: una comprobación por caso y por ejemplo (Javier, Marta, Pau, Iván, Sergio y un producto con daños).
- Hecho cuando: los tests pasan; en la consola, Javier devuelve OND-10233 y Marta pasa a una persona.

## Tarea 8 · Dudas generales

- Specs: `flujos/informacion.md`.
- Tests primero, sin red: con fragmentos responde con ellos; sin fragmentos ofrece una persona.
- Hecho cuando: los tests pasan; en la consola, la garantía de la batería sale con sus cifras y «¿enviáis a Alemania?» ofrece una persona.

## Tarea 9 · Evaluación

- Specs: `evaluacion.md`.
- Se construye: escenarios, cliente simulado, comprobaciones, juez y suite.
- Hecho cuando: la suite se ejecuta de principio a fin. Se anotan los escenarios que pasan y el porcentaje del juez: es la cifra de partida. Si un escenario falla, se explica por qué; no se cambia lo que espera.

## Tarea 10 · Telegram

- Specs: `canales.md` («Telegram»).
- Hecho cuando: hay una conversación real con el bot, con botones, sin tocar el flujo del agente.

## Tarea 11 · Voz en el navegador

- Specs: `canales.md` («Voz en el navegador»), `conversacion.md` («En voz»).
- Hecho cuando: hay una conversación por voz en el navegador, con la frase de espera y la interrupción funcionando, sin tocar el flujo del agente.

## Revisión al final de cada tarea

En modo Ask: comparar lo hecho con las specs que cita la tarea y decir qué regla no se cumple o no tiene test, citando la spec.
