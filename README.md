# Agente de WhatsApp para consultas de loteos


Sistema en producción para una empresa que comercializa loteos: un agente
de IA atiende por WhatsApp cada consulta que llega desde los anuncios, responde con los datos
reales del loteo, califica al interesado y le pasa al equipo comercial una ficha con temperatura
y resumen. Un panel web muestra las conversaciones, las fichas, el seguimiento de cada consulta
derivada y los números de la pauta.

> Este repositorio es una vitrina: el código pertenece al proyecto y no se publica. Acá están el
> problema, la arquitectura y las decisiones técnicas.

## El problema

La empresa pauta en Meta y recibe muchas consultas por WhatsApp. La mayoría pregunta precio o
ubicación y no vuelve; unas pocas están listas para visitar el loteo. Con un equipo chico, el
cuello de botella no era contestar sino **saber a quién llamar primero**. Ya tenían una respuesta
semiautomática, y el reclamo era concreto: la consulta se enfriaba porque el bot interrogaba
antes de dar información.

De ahí salen las dos reglas que ordenan el sistema:

1. **Primero se responde, después se pregunta.** La calificación va intercalada en la charla,
   nunca como formulario de entrada.
2. **El agente no inventa datos de negocio.** Precio, medidas, financiación y plazos salen de un
   archivo de datos comerciales versionado, no del modelo.

## Qué hace

**Presentación.** La primera consulta recibe la secuencia que definió la empresa: saludo, video
del loteo, texto descriptivo, placas, invitación, pregunta abierta y ubicación en el mapa. La
secuencia tiene lock y buzón en Redis: si el interesado escribe en el medio, el mensaje se aparca
y el agente lo responde al terminar, sin duplicar la presentación.

**Conversación.** Un agente sobre `gpt-5-mini` con un prompt propio y tools:

- `enviar_material`: reenvía el video o una placa cuando lo piden.
- `pasar_al_equipo`: deja la ficha del interesado como nota privada en Chatwoot, etiqueta la
  conversación (`caliente` / `tibio` / `frio`, loteo y zona), guarda los datos de calificación en
  Postgres y avisa al asesor que corresponde.

Deriva en el acto cuando hay interés comercial real (quiere visitar, reservar, que lo llamen, o
pregunta formas de pago, anticipo o escritura) y al cerrar cada conversación. No agenda visitas: el
día y la hora los coordina una persona, con lo que el interesado dijo anotado en la ficha.

**Varios loteos.** Detecta de qué loteo viene cada consulta (el `referral` del anuncio de Meta y lo
que escribe la persona; si nombra otro, gana el texto) y contesta con los datos de ese loteo. Los
loteos se cargan en un archivo y se prenden o apagan sin tocar el motor.

**Mensajes reales, no de laboratorio.**

- Buffer de 90 segundos: una ráfaga de mensajes produce una sola respuesta, leída en orden
  cronológico.
- Audios transcriptos e imágenes descriptas antes de llegar al agente, rotulados como automáticos.
- Respuestas partidas en burbujas cortas con un divisor determinista: no corta oraciones, no deja
  fragmentos sueltos y protege los enlaces.
- Filtro de respuestas automáticas de otras empresas y de mensajes de sistema.
- Kill-switch por conversación: cuando una persona toma el chat, el agente se calla.
- Puede no responder: un acuse después de una despedida queda en silencio.

**Después de derivar.** El asesor recibe el aviso con botones (*Lo llamo yo*, *No atiende*,
*No sirve*). Cada toque mueve el estado de la consulta y el sistema vuelve a preguntar cómo quedó:
contacto, visita, reserva, cierre. Si el interesado escribe de nuevo mientras su consulta está
abierta, el agente no vuelve a empezar la charla: suma lo nuevo a la ficha y responde según el estado del
seguimiento.

**Rescate.** Al que recibió la presentación y no contestó se le escribe una vez dentro de la
ventana de 24 horas de WhatsApp.

## Arquitectura

```mermaid
flowchart LR
    Ads["Anuncios de Meta<br/>(click a WhatsApp)"] --> WA["WhatsApp<br/>Cloud API"]
    WA <--> CW["Chatwoot<br/>bandeja, notas, etiquetas"]
    CW -- webhook --> N8N

    subgraph N8N["n8n: workflow principal"]
        direction TB
        F["Filtros<br/>sistema, bots, kill-switch"] --> B["Buffer 90 s<br/>Redis"]
        B --> P{"¿Primera<br/>consulta?"}
        P -- sí --> SEQ["Secuencia de presentación<br/>video, placas, mapa"]
        P -- no --> AG["Agente<br/>gpt-5-mini + tools"]
        AG --> DIV["Divisor de burbujas<br/>determinista"]
    end

    B -- "audio / imagen" --> OAI["OpenAI<br/>transcripción y visión"]
    AG --> T1["Tool: enviar_material"]
    AG --> T2["Tool: pasar_al_equipo"]
    SEQ --> CW
    DIV --> CW
    T1 --> CW
    T2 -- "nota privada + etiquetas" --> CW
    T2 --> PG[("Postgres<br/>fichas y seguimiento")]
    T2 --> AV["Aviso al asesor<br/>plantilla con botones"]
    AV --> CW
    CRON["Seguimiento programado<br/>recordatorios y retomas"] --> PG
    CRON --> CW
    FU["Rescate<br/>a las 3 h"] --> CW

    PG --> DASH["Panel web<br/>Next.js"]
    CW --> DASH
    MKT["Meta Marketing API<br/>solo lectura"] --> DASH
    DASH -- "API de métricas<br/>sin datos personales" --> HQ["Panel central<br/>de FW Labs"]
```

Todo corre en un servidor dedicado del proyecto, definido en un único `docker-compose`: se rehace
con `git clone && docker compose up`. Solo el proxy publica puertos a internet; n8n, Chatwoot y el
panel escuchan en la red privada.

## Stack

| Capa | Tecnología |
|---|---|
| Canal | WhatsApp Cloud API (oficial de Meta), plantillas aprobadas con botones |
| Bandeja | Chatwoot 4.16 (versión fijada: el envío de media está verificado contra ella) |
| Orquestación | n8n 2.10: workflow principal, tools como sub-workflows, seguimiento, rescate y reset |
| Modelo | OpenAI `gpt-5-mini`; transcripción y visión para audios e imágenes |
| Estado | Redis (buffer, locks, dedupe de avisos) y Postgres (memoria, fichas, seguimiento) |
| Panel | Next.js 16 + React 19, Tailwind, sesión propia; lee Chatwoot, Postgres y Meta Marketing API |
| Infra | Docker Compose, Traefik con TLS, acceso de administración por VPN, backups diarios de las bases |
| Generación | Los workflows se generan con Python desde una fuente versionada; nadie edita n8n a mano |

## Decisiones que importan

- **Workflows generados, no dibujados.** Un generador en Python arma los JSON de n8n desde el
  prompt, los datos comerciales y las reglas. Eso permite testear el grafo antes de desplegar y
  que un deploy sea reproducible.
- **Tests en tres niveles.** Suite determinista de estructura y reglas (divisor, silencio,
  muletillas, gatillos de derivación); nodos ejecutados en la misma imagen de n8n de producción
  contra un Postgres efímero; y conversaciones simuladas contra el modelo real, donde un segundo
  modelo actúa de interesado con personalidad propia (el que regatea, el que pregunta si es un
  bot, el que contesta con monosílabos).
- **Fallar en voz alta.** Si la tool de derivación no puede escribir la ficha devuelve
  `ok: false`, y el agente no le promete al interesado que el equipo lo tiene. Cada escritura
  tiene reintentos y su propio manejo de error, para que una falla no se lleve puestas a las
  otras. Un monitor compara el grafo desplegado contra un contrato y revisa que las fichas se
  sigan escribiendo.
- **Modelo elegido por costo medido.** Se pasó de `gpt-4o` a `gpt-5-mini` después de medir tokens
  por conversación en simulación, con la conducta validada contra los mismos escenarios.
- **La API de métricas es pull y sin datos personales.** El panel corre en el servidor del
  proyecto y no guarda credenciales de FW Labs: el panel central pide conteos y promedios, nunca
  mensajes, nombres ni teléfonos.

## Qué cambió

- Cada consulta recibe respuesta con la información del loteo, también de noche y en fin de
  semana, con un tiempo de respuesta parejo.
- El equipo deja de leer todas las conversaciones: recibe solo las derivadas, con temperatura,
  resumen, lo que la persona preguntó y lo que quedó sin responder.
- Lo que pasa después del aviso queda registrado: el seguimiento por botones convierte un WhatsApp
  suelto en un embudo que se puede medir.
- Sumar un loteo nuevo es cargar su ficha y su material, no reconstruir el agente.


## Mi rol

Diseño, construcción y operación completa, solo: relevamiento con la empresa, prompt y reglas del
agente, generador de workflows, panel, infraestructura del servidor, deploys y monitoreo. Cada
ajuste sale de leer conversaciones reales y se prueba en simulación antes de llegar a producción.

Faustino Watschinger · [FW Labs](https://fwlabsllc.com)

## Capturas

Panel corriendo en local contra una bandeja simulada y un Postgres efímero: los contactos, los
números y los loteos son de prueba, y la marca está neutralizada.

**Conversaciones**: cada consulta con temperatura, loteo y zona, y el interruptor del agente.

![Conversaciones](assets/panel-conversaciones.png)

**Seguimiento**: el embudo de las consultas derivadas, alimentado por los botones del asesor.

![Seguimiento](assets/panel-seguimiento.png)

**Números**: consultas, temperatura y reparto por loteo en el período elegido.

![Números](assets/panel-numeros.png)

**Derivaciones**: quién recibe los avisos de cada loteo.

![Derivaciones](assets/panel-derivaciones.png)

