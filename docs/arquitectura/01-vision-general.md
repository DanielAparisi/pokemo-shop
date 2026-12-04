# 01 · Visión general

## Alcance

- **Una sola tienda**: solo hay panel de administración (no hay panel de vendedores ni Stripe Connect).
- **Productos**: cartas Pokémon sueltas (cada una puede ser un ejemplar único con su estado, idioma y edición) y producto sellado (sobres, cajas, ETB, tins).
- **Pagos**: Stripe en modo test.
- **Envíos**: internacionales.

## Por qué la arquitectura B (híbrida)

| Opción | Valoración |
|---|---|
| A · Monolito modular | La más rápida, pero no permite practicar microservicios. |
| **B · Híbrida (elegida)** | El núcleo, donde están las transacciones de stock y pedidos, va junto. Las piezas que de verdad tienen sentido aisladas son servicios independientes que se comunican por eventos. |
| C · Microservicios completos | Demasiada complejidad para una persona: transacciones distribuidas (sagas) solo para no vender dos veces la misma carta. |

## Diagrama general

```
                          Clientes  ·  Admin
                                  │
                      CloudFront (CDN) + dominio
                                  │
      ┌───────────────────────────┴────────────────────────────┐
      │              NÚCLEO: Next.js 16 (monolito modular)      │
      │  Escaparate · Carrito · Checkout · Mi cuenta · Admin    │
      │  Módulos: Catálogo · Inventario · Carrito · Pedidos ·   │
      │           Envíos · Usuarios                             │
      └──┬──────────────┬───────────────┬───────────────────────┘
         │              │               │
     Cognito       PostgreSQL       EventBridge (bus de eventos)
    (login,       (Aurora           │        │         │
     admin)       Serverless)       ▼        ▼         ▼
                          ┌──────────┐ ┌──────────┐ ┌──────────────┐
                          │ PAGOS    │ │ IMÁGENES │ │NOTIFICACIONES│
                          │ Lambda + │ │ S3 +     │ │ Lambda + SQS │
                          │ Stripe   │ │ Lambda   │ │ + SES        │
                          │ webhooks │ │ (sharp)  │ │ (emails)     │
                          │+DynamoDB │ │+CloudFront│└──────────────┘
                          └──────────┘ └──────────┘
```

Además de los eventos, el núcleo hace dos **llamadas directas**: a Pagos para crear la sesión de pago, y a Imágenes para pedir permiso de subida.

## Piezas y responsabilidades

| Pieza | Responsabilidad |
|---|---|
| Núcleo (Next.js 16) | Escaparate, carrito, checkout, cuenta de usuario y panel de admin. Dueño de catálogo, inventario, pedidos y envíos. |
| Cognito | Login de clientes y grupo `admin`. |
| PostgreSQL (Aurora Serverless v2) | Base de datos del núcleo. Transacciones para reservas y pedidos. |
| EventBridge | Bus de eventos entre el núcleo y los servicios. |
| Servicio de Pagos | Todo lo que habla con Stripe. |
| Servicio de Imágenes | Fotos de las cartas: subida, procesado y entrega por CDN. |
| Servicio de Notificaciones | Emails transaccionales. |

## Avisos

- **Marca Pokémon**: no usar el logo oficial, la tipografía ni artes oficiales en la marca de la web. Las fotos de los ejemplares deben ser propias.
- **Alojamiento del núcleo**: comprobar si Amplify Hosting soporta Next.js 16 con Cache Components. Si no, usar SST/OpenNext sobre Lambda + CloudFront. El resto de la arquitectura no cambia.
