# 04 · Servicio de Pagos

## Responsabilidad

Todo lo que habla con Stripe. Nadie más del sistema conoce las claves ni la API de Stripe.

**Le pertenece:**
- sesiones de checkout y estados de pago
- registro de los webhooks de Stripe ya procesados
- reembolsos

## API directa (la llama el núcleo)

| Operación | Recibe | Devuelve |
|---|---|---|
| Crear sesión de pago | id del pedido, líneas con precio **calculado por el núcleo desde la base de datos**, moneda, email, país de envío, tarifas de envío permitidas, caducidad (30 min) | URL de Stripe Checkout e id de sesión |
| Consultar estado de pago | id del pedido | Estado actual (para la página de "gracias por tu compra") |

Los precios nunca vienen del navegador: los calcula el núcleo a partir de su base de datos.

## Webhook de Stripe

Es una ruta pública a la que solo llama Stripe. Para cada aviso:

1. **Verifica la firma** de Stripe sobre el cuerpo original de la petición, sin transformarlo antes.
2. Guarda el id del evento de Stripe con escritura condicional, para descartar duplicados.
3. Traduce el evento de Stripe a un evento del sistema y lo publica en el bus.

| Evento de Stripe | Evento que publica Pagos |
|---|---|
| `checkout.session.completed` (pagado) | `PagoConfirmado` |
| `checkout.session.async_payment_succeeded` | `PagoConfirmado` |
| `checkout.session.async_payment_failed` | `PagoFallido` |
| `checkout.session.expired` | `PagoExpirado` |
| Reembolso completado | `ReembolsoCompletado` |

## Eventos

- **Escucha:** `ReembolsoSolicitado`. Llama a Stripe con una **clave de idempotencia** para que un reintento nunca cree dos reembolsos.
- **Publica:** `PagoConfirmado`, `PagoFallido`, `PagoExpirado`, `ReembolsoCompletado`.

## Datos (DynamoDB)

| Tabla / entidad | Contenido |
|---|---|
| Pagos | id del pedido, id de sesión, id de pago en Stripe, importe, moneda, estado, historial de estados |
| Webhooks procesados | id del evento de Stripe, con caducidad automática (TTL) de unos 30 días |

## Envíos internacionales e impuestos

Se configuran en la sesión de pago:
- países permitidos
- tarifas de envío
- Stripe Tax (en modo test)

El núcleo decide qué tarifas ofrecer y Pagos solo las pasa a Stripe.

## Lo que puede fallar

| Situación | Cómo se resuelve |
|---|---|
| Stripe repite un webhook | La tabla de webhooks procesados lo descarta |
| Falla la publicación en EventBridge | La Lambda devuelve error a Stripe y Stripe reintenta durante días |
| Pago confirmado después de que la reserva caducara | El núcleo lo detecta y publica `ReembolsoSolicitado` |
| Falla el reembolso en Stripe | Reintento desde SQS; tras varios intentos va a la DLQ, que tiene una alarma |

## Recursos AWS

- API Gateway (HTTP)
- 3 Lambdas: crear sesión, webhook, reembolsos
- DynamoDB
- Secrets Manager (claves de Stripe y secreto de firma del webhook)
- Cola SQS con DLQ para `ReembolsoSolicitado`

## Desarrollo local

Stripe CLI reenvía los webhooks a tu entorno de desarrollo y permite disparar eventos de prueba.

## Skills útiles

`aws-lambda`, `aws-serverless-architecture`.
