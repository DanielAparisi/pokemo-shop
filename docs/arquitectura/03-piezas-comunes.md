# 03 · Piezas comunes

## Bus de eventos (EventBridge)

- **Un bus propio por entorno**: `pokemo-shop-dev` y `pokemo-shop-prod`, en lugar del bus por defecto de AWS.
- **Origen del evento** según quién lo publica: `shop.core`, `shop.payments`, `shop.images`.
- **Tipo del evento**: su nombre (`PagoConfirmado`, `PedidoEnviado`…).
- **Sobre común a todos los eventos**:
  - id único del evento
  - nombre
  - versión
  - fecha
  - id de correlación (para seguir una compra entera en los logs)
  - datos
- **Cada consumidor recibe los eventos en su propia cola SQS**, no directamente en la Lambda. Así hay reintentos, una cola de errores (DLQ) y visibilidad de lo pendiente.
- **Archivo del bus activado**, para poder reproducir eventos pasados al depurar.

## Catálogo de eventos

| Evento | Lo publica | Lo consumen | Para qué |
|---|---|---|---|
| `PagoConfirmado` | Pagos | Núcleo | Marcar el pedido como pagado y los ejemplares como vendidos |
| `PagoFallido` | Pagos | Núcleo | Cancelar el pedido y liberar las reservas |
| `PagoExpirado` | Pagos | Núcleo | Cancelar el pedido y liberar las reservas |
| `ReembolsoCompletado` | Pagos | Núcleo | Marcar el pedido como reembolsado y devolver el stock |
| `ReembolsoSolicitado` | Núcleo | Pagos | Ejecutar el reembolso en Stripe |
| `PedidoConfirmado` | Núcleo | Notificaciones | Email de confirmación |
| `PedidoEnviado` | Núcleo | Notificaciones | Email con el seguimiento |
| `PedidoCancelado` | Núcleo | Notificaciones | Email de cancelación |
| `PedidoReembolsado` | Núcleo | Notificaciones | Email de reembolso |
| `UsuarioRegistrado` (opcional) | Núcleo | Notificaciones | Email de bienvenida |
| `EjemplarEliminado` / `ProductoEliminado` | Núcleo | Imágenes | Borrar las fotos asociadas |
| `ImagenProcesada` | Imágenes | Núcleo | Asociar las URLs de la foto al ejemplar o producto |
| `ImagenRechazada` | Imágenes | Núcleo | Avisar en el admin de que hay que repetir la subida |

**Reglas de los eventos:**
- Los datos llevan ids, salvo en los eventos para Notificaciones. Esos llevan todo lo necesario para el email (ver [06](06-servicio-notificaciones.md)).
- Los consumidores son **idempotentes**: procesar dos veces el mismo evento no tiene efecto. Para eso usan el id del evento.
- Cambiar un evento sin compatibilidad hacia atrás exige **subir su versión**.

## Llamadas directas

| Quién llama | A quién | Para qué |
|---|---|---|
| Núcleo | Pagos | Crear la sesión de Stripe Checkout (el cliente espera la URL) y consultar el estado de un pago |
| Núcleo | Imágenes | Pedir permiso de subida (el admin espera la URL firmada) |

Ambas van en **API Gateway con autenticación IAM**. Solo el rol del servidor del núcleo puede llamarlas. Nunca se llaman desde el navegador.

## Publicar eventos sin perderlos: patrón outbox

**Problema:** si el núcleo guarda un cambio en Postgres y luego falla al publicar el evento, el sistema queda inconsistente.

**Solución:**
1. El evento se guarda en la tabla `outbox` **en la misma transacción** que el cambio de datos.
2. Un proceso aparte lo publica en EventBridge y lo marca como enviado. Puede ser una Lambda programada cada minuto, o el propio núcleo justo después de guardar, con la Lambda como respaldo.
3. Si la publicación falla, se reintenta en la siguiente pasada. Los consumidores idempotentes absorben los duplicados.

## Seguridad

- Cada servicio tiene **su propio rol IAM con permisos mínimos**.
- Los secretos (claves de Stripe) van en **Secrets Manager**, nunca en el código ni en variables `NEXT_PUBLIC_*`.
- **Ningún servicio lee la base de datos de otro.**
- Buckets de S3 privados; las imágenes se sirven solo por CloudFront.

## Despliegue

- Infraestructura como código con **AWS CDK** (TypeScript).
- **Un stack compartido**: bus de eventos, Cognito y base de datos. Publica sus identificadores (ARN) en **SSM Parameter Store**.
- **Un stack por servicio**, que se despliega por separado y lee los identificadores compartidos de SSM.
- Entornos `dev` y `prod`.

## Monitorización

- Logs en JSON con el **id de correlación** en todos los servicios.
- Trazas de X-Ray activadas.
- **Alarmas**:
  - mensajes en cualquier DLQ
  - errores de Lambda
  - webhooks de Stripe con fallo de firma
  - eventos pendientes en el outbox durante más de X minutos
- Un panel de CloudWatch con una fila por servicio.
- Retención de logs definida (por ejemplo 30 días).

## Pruebas

- **Pruebas de contrato**: cada evento tiene un esquema compartido en `packages/events`. El que publica y el que consume validan contra el mismo esquema, y si alguien cambia un evento sin subir la versión, los tests fallan.
- Pruebas de cada Lambda con eventos de ejemplo.
- Una prueba de punta a punta de la compra completa en `dev`, con Stripe en modo test.

## Skills útiles

`aws-serverless-architecture`, `aws-lambda`.
