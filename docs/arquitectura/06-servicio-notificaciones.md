# 06 · Servicio de Notificaciones

## Responsabilidad

Enviar emails transaccionales. No decide **cuándo** hay que avisar: reacciona a eventos.

## Eventos que escucha (todos del núcleo)

| Evento | Email |
|---|---|
| `PedidoConfirmado` | Confirmación con el resumen: cartas, estado de cada una, total, envío y dirección |
| `PedidoEnviado` | Aviso de envío con número y enlace de seguimiento |
| `PedidoCancelado` | Cancelación |
| `PedidoReembolsado` | Reembolso |
| `UsuarioRegistrado` (opcional) | Bienvenida |

No publica eventos.

## Los eventos llevan todo lo necesario

Los eventos que consume incluyen:
- email y nombre
- **idioma**
- líneas del pedido
- totales y moneda
- dirección y seguimiento, cuando aplica

Notificaciones no consulta nada a nadie. A este patrón se le llama *event-carried state transfer*, y gracias a él el servicio es totalmente independiente.

## Idiomas

Al ser internacional, como mínimo plantillas en **español e inglés**, elegidas según el idioma del evento.

## Datos (DynamoDB)

| Tabla / entidad | Contenido |
|---|---|
| Eventos procesados | id del evento, con caducidad automática. Evita enviar el mismo email dos veces. |
| Registro de envíos | A quién, qué plantilla, cuándo y resultado. Sirve para mostrarlo en el admin. |

## Lo que puede fallar

| Situación | Cómo se resuelve |
|---|---|
| SES rechaza o limita los envíos | Reintento desde SQS y después la DLQ |
| SES en modo sandbox | Solo envía a direcciones verificadas. Para un portfolio basta con verificar las tuyas de prueba. |
| Rebotes y quejas (opcional) | Configuration set de SES + SNS para marcar los emails como no válidos |

## Recursos AWS

- Cola SQS que recibe del bus, con DLQ
- Lambda que procesa por lotes con fallos parciales
- SES con plantillas (y dominio verificado, opcional)
- DynamoDB

## Skills útiles

`aws-lambda`, `aws-serverless-architecture`.
