# Respuestas · lo que el encargo no decía

Huecos, contradicciones y decisiones abiertas del encargo, con la respuesta que se tomó. Las que pedían criterio de negocio se marcan «decidido con Ondo»; las técnicas, «decidido por el equipo». Cada respuesta acaba en una spec.

## Huecos de negocio

| Pregunta | Respuesta | Spec |
|---|---|---|
| ¿Qué es «horario de oficina»? | Lunes a viernes, de 9:00 a 19:00, hora de Madrid. Sin festivos. Decidido con Ondo | `politicas.md` |
| ¿Qué se le dice al cliente sobre cuándo le atenderán? | Urgente: le llaman con prioridad, a cualquier hora. Normal en horario: en los próximos minutos. Normal fuera de horario: el siguiente día laborable desde las 9:00. Decidido con Ondo | `politicas.md`, `escalado.md` |
| ¿A partir de qué importe es una «bicicleta cara»? | Pedidos de más de 1.500 €: la devolución la revisa una persona. Decidido con Ondo | `politicas.md`, `flujos/devolucion.md` |
| «Si un producto llega roto»: ¿cómo lo sabe el asistente? | Por el motivo que da el cliente al devolver (golpe, roto, caída, rayado): pasa a una persona. Decidido con Ondo | `flujos/devolucion.md` |
| ¿Cuántas veces se intenta entender al cliente antes de pasarle? | Tres mensajes seguidos sin entenderle. Antes, se reformula y se ofrecen opciones. Decidido con Ondo | `politicas.md`, `escalado.md` |
| ¿Cómo se sabe quién es el titular de un pedido? | El cliente se identifica con el email de la compra antes de cualquier gestión sobre sus pedidos. Decidido con Ondo | `arquitectura.md`, `flujos/pedido.md` |
| ¿En qué idioma responde? | En el del mensaje del cliente, entre español, inglés, francés, italiano y portugués, aunque su ficha diga otro. Decidido con Ondo | `conversacion.md` |
| ¿Qué huecos de taller se ofrecen? | Los de los próximos 14 días, de tres en tres. Decidido con Ondo | `politicas.md`, `flujos/cita.md` |
| ¿Se puede pedir una persona en cualquier momento? | Sí, a la primera y sin intentar retenerle. Decidido con Ondo | `escalado.md` |
| ¿Qué se hace con una duda que la información de Ondo no responde? | Se dice que no hay información fiable y se ofrece una persona. Decidido con Ondo | `flujos/informacion.md` |

## Contradicciones

| Dónde | Contradicción | Respuesta |
|---|---|---|
| Anexo 1 frente a Anexo 4 | Envío gratis a partir de 100 € o de 120 € | 100 €: manda la política de la web; Ondo corrige su centro de ayuda. Decidido con Ondo |
| «Qué queremos» frente a Anexo 3 | Reservar cita «en el taller más cercano», pero solo hay siete ciudades | Se ofrece el taller de la ciudad que elija el cliente; sin taller, se enumeran las ciudades con taller o una persona organiza la recogida. Decidido con Ondo |

## Decisiones del equipo

| Pregunta | Respuesta | Spec |
|---|---|---|
| ¿Qué datos simulados se generan? | 30 clientes, unos 40 pedidos y una base de conocimiento redactada con las políticas, con 18 casos con nombre que cubren lo que preocupa a Ondo. Generador con semilla fija | `datos.md` |
| ¿Cómo se fechan los pedidos simulados para que no caduquen? | En días relativos a una fecha de referencia configurable | `datos.md` |
| ¿Quién decide en cada turno? | El código, con un estado explícito. El modelo interpreta y redacta | `arquitectura.md` |
| ¿Cómo accede el agente a los datos? | Por herramientas de un servidor MCP propio, que no deciden la política | `herramientas.md` |
| ¿Cómo responde las dudas? | Con RAG sobre la base de conocimiento, con un umbral mínimo de parecido | `herramientas.md`, `flujos/informacion.md` |
| ¿Cómo se demuestra que funciona? | Tests sin red por pieza y una suite de conversaciones simuladas con comprobaciones y un juez | `evaluacion.md` |
| ¿Qué queda fuera? | Teléfono, llamadas salientes, conservar o borrar conversaciones, grabar con consentimiento y reservas simultáneas del mismo hueco | `producto.md` |
