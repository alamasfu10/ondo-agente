# Spec · Cascada de voz mínima

Spec de referencia de la práctica del día 3. La tuya no tiene que coincidir: compárala con esta cuando la tengas escrita.

## Objetivo

Una cascada de voz que funciona en el navegador, con Pipecat y sin el grafo de Ondo: el cliente habla, el agente le entiende, piensa una respuesta y contesta con voz. Sirve para ver por dentro cómo pasa un turno por las piezas y en qué se va el tiempo de cada respuesta.

## Cómo se usa

- `python -m practica.cascada_minima` arranca un servidor local. La página está en `http://localhost:7860/client`: se pulsa **Connect**, se acepta el micrófono y se habla.
- `--traza` imprime los frames importantes de cada turno, con su hora.
- `--tiempos` imprime, cada vez que el agente empieza a sonar, cuánto ha tardado cada tramo desde que el cliente dejó de hablar.
- Las dos opciones se pueden usar a la vez. Los observadores ya existen en `canales/observar.py` (`observadores(traza=..., tiempos=...)`): se reutilizan, no se escriben de nuevo.
- El arranque usa el runner de Pipecat con su transporte WebRTC local (`SmallWebRTCTransport`), como `canales/voz.py`: un parser con las dos opciones se pasa a `main` del runner, y el runner llama a una función `bot(runner_args)` por cada conexión.

## Las piezas, en este orden

```
transporte.input() → STT → turno del cliente → LLM → TTS → transporte.output() → turno del agente
```

| Pieza | Qué recibe | Qué hace | Qué empuja |
|---|---|---|---|
| Entrada del transporte | El audio del navegador | Lo trocea en frames de audio | Audio del cliente |
| STT | Audio del cliente | Lo transcribe, en español, con OpenAI | Transcripciones |
| Turno del cliente | Transcripciones y audio | Con el detector de voz Silero, decide cuándo ha terminado de hablar el cliente; añade lo que ha dicho a la conversación | La conversación entera, al LLM |
| LLM | La conversación | Piensa la respuesta con OpenAI, el modelo de `OPENAI_MODEL` y el prompt de sistema de abajo | La respuesta, en trozos de texto |
| TTS | Trozos de texto | Los convierte en voz con OpenAI, voz `coral` | Audio del agente |
| Salida del transporte | Audio del agente | Lo envía al navegador | Avisos de que el agente empieza y deja de sonar |
| Turno del agente | Lo que el agente ha dicho | Guarda en la conversación lo que llegó a sonar | Nada que importe aguas abajo |

- Los dos turnos (cliente y agente) comparten la misma conversación y se crean juntos, como una pareja de agregadores.
- El turno del agente va el último: así solo guarda lo que llegó a sonar, también cuando el cliente le interrumpe.

## Configuración

Del `.env`, cargado al arrancar:

| Variable | Para qué | Si falta |
|---|---|---|
| `OPENAI_API_KEY` | STT, LLM y TTS | No arranca la conversación |
| `OPENAI_MODEL` | Modelo del LLM | `gpt-4.1-mini` |

Las métricas de la tubería están activadas, porque `--tiempos` las necesita.

## Prompt de sistema

Va tal cual, como instrucción de sistema del LLM:

> Eres el asistente de voz de Ondo, una tienda online de bicicletas eléctricas. El cliente te oye, no te lee: contesta con frases cortas, sin listas, sin formato y con los números dichos como se dicen. En esta prueba no tienes acceso a pedidos, citas ni devoluciones: si te los piden, dilo y ofrece ayuda general. Si la conversación acaba de empezar, saluda en una frase y di en qué puedes ayudar.

## La conversación

- Al conectar el cliente, el agente habla primero: se le pide al LLM que conteste a la conversación vacía, y el prompt hace que salude.
- Al desconectar el cliente, la conversación termina y se liberan sus recursos.
- Una conversación por conexión.

## Fuera de esta spec

- El grafo de Ondo, sus herramientas y su estado.
- El fin de turno por significado: aquí decide el detector de voz.
- La frase de espera, el límite de turno y otras voces.
- El teléfono.

## Criterios de aceptación

1. `python -m practica.cascada_minima` arranca sin errores y la terminal muestra la dirección `http://localhost:7860/client`.
2. Al pulsar **Connect**, el agente saluda en una frase sin que el cliente diga nada.
3. A una pregunta hablada contesta con voz, en español, con frases cortas y sin formato.
4. El fichero tiene una sola tubería con siete piezas, en el orden de arriba.
5. Con `--traza`, en un turno aparecen, en este orden: el detector deja de oír al cliente, la transcripción, la conversación entera hacia el LLM, el inicio de la respuesta, el primer trozo de texto y el agente empezando a sonar.
6. Con `--tiempos`, cada respuesta imprime los tramos (detector, STT, turno, LLM, juntar frase, TTS) y el total.
7. Si el cliente habla mientras el agente contesta, el agente se calla (en la traza aparece una interrupción).
8. `python -m pytest` sigue pasando y ningún fichero fuera de `practica/` cambia.
