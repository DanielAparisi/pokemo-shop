# 07 · Flujo de compra de principio a fin

## Camino feliz

```
Cliente        Núcleo (Next.js + Postgres)         Pagos              Stripe        Notificaciones
  │ "Pagar"         │                                  │                  │                │
  ├───────────────► │ reserva ejemplares (30 min)      │                  │                │
  │                 │ crea pedido "pendiente_pago"     │                  │                │
  │                 ├── llamada directa: crear sesión ►│                  │                │
  │                 │◄────────────── URL de pago ──────┤── crea sesión ──►│                │
  │◄── redirige ────┤                                  │                  │                │
  ├──────────────── paga en Stripe ──────────────────────────────────────►│                │
  │                 │                                  │◄─── webhook ─────┤                │
  │                 │                                  │ verifica firma,  │                │
  │                 │                                  │ descarta repetidos│               │
  │                 │◄──── evento PagoConfirmado ──────┤                  │                │
  │                 │ ejemplares → "vendido"           │                  │                │
  │                 │ pedido → "pagado"                │                  │                │
  │                 │ outbox: PedidoConfirmado ─────────────────────────────────────────────►│
  │◄──────────────────────────────────────────── email de confirmación ────────────────────┤
```

## Paso a paso

1. El cliente pulsa "Pagar" con su carrito y su dirección.
2. El núcleo, en **una transacción**:
   - reserva los ejemplares y el stock sellado (30 minutos)
   - crea el pedido en `pendiente_pago`
   - calcula precios y tarifas de envío desde su base de datos
3. El núcleo llama a Pagos (**llamada directa**) y recibe la URL de Stripe Checkout.
4. El cliente paga en Stripe.
5. Stripe envía el webhook a Pagos. Pagos verifica la firma, descarta duplicados y publica `PagoConfirmado`.
6. El núcleo consume `PagoConfirmado` y, en una transacción:
   - pasa los ejemplares a vendido
   - pasa el pedido a pagado
   - guarda `PedidoConfirmado` en el outbox
7. El outbox publica `PedidoConfirmado` y Notificaciones envía el email.
8. Más tarde, tú preparas y envías el pedido desde el admin e introduces el seguimiento. El núcleo publica `PedidoEnviado` y Notificaciones envía el email de envío.

## Casos de error

| Caso | Qué pasa |
|---|---|
| El cliente cierra la pestaña sin pagar | Stripe envía `checkout.session.expired` → Pagos publica `PagoExpirado` → el núcleo cancela el pedido y libera las cartas |
| Se pierde el evento de expiración | La tarea programada de reservas caducadas libera las cartas |
| El pago falla (método asíncrono) | `PagoFallido` → el núcleo cancela el pedido y libera las cartas |
| Stripe repite el webhook | Pagos lo descarta con su tabla de webhooks procesados |
| El núcleo recibe `PagoConfirmado` dos veces | El núcleo es idempotente: si el pedido ya está pagado, no hace nada |
| Pago confirmado con la carta ya vendida a otro cliente | El núcleo publica `ReembolsoSolicitado` → Pagos reembolsa → `ReembolsoCompletado` → email de reembolso |
| Notificaciones falla al enviar | Reintento desde SQS y después la DLQ, con una alarma. El pedido no se ve afectado. |

## Reembolso manual desde el admin

```
Admin ─► Núcleo: publica ReembolsoSolicitado ─► Pagos: reembolso en Stripe (con clave de idempotencia)
Stripe ─► webhook ─► Pagos: publica ReembolsoCompletado ─► Núcleo: pedido "reembolsado", devuelve stock
Núcleo ─► outbox: PedidoReembolsado ─► Notificaciones: email de reembolso
```
