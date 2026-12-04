# 02 · Núcleo (monolito modular en Next.js 16)

## Módulos

| Módulo | Qué hace |
|---|---|
| **Catálogo** | Fichas de cartas (nombre, expansión, número, rareza, tipo, ilustrador) y de producto sellado. Búsqueda y filtros. |
| **Inventario** | Lo que hay realmente a la venta. Una carta suelta es un **ejemplar** con estado (NM, LP, MP…), idioma, acabado (1ª edición, holo, reverse holo) y gradeo (PSA/CGC con nota). El producto sellado tiene stock por unidades. |
| **Carrito** | Carrito de invitado o de usuario. Hace la reserva temporal de ejemplares únicos. |
| **Pedidos** | Ciclo de vida del pedido y publicación de los eventos de pedido. |
| **Envíos** | Zonas internacionales, tarifas, seguimiento y datos de aduanas. |
| **Usuarios** | Perfil, direcciones, idioma preferido e historial. El rol `admin` es un grupo de Cognito. |

**Regla clave:** cada módulo es dueño de sus tablas y los demás solo lo usan a través de sus funciones públicas. Nadie entra en las tablas de otro módulo. Esa frontera es la que permitiría separar un módulo en el futuro.

## Estados del pedido

```
pendiente_pago ──► pagado ──► preparando ──► enviado ──► entregado
      │               │
      ▼               ▼
  cancelado       reembolsado
 (pago expirado
  o fallido)
```

## Modelo de datos (conceptual)

| Entidad | Contenido | Relaciones |
|---|---|---|
| **Expansión** | Nombre, serie, fecha de salida | Tiene muchas Cartas |
| **Carta** (ficha "teórica") | Número, nombre, rareza, tipo, ilustración de referencia | Pertenece a una Expansión; tiene muchos Ejemplares |
| **Ejemplar** (la carta física) | Estado, idioma, acabado, gradeo, precio, fotos propias, situación (disponible / reservado / vendido), caducidad de la reserva | Pertenece a una Carta |
| **Producto sellado** | Tipo (sobre, caja, ETB, tin), precio, stock | Pertenece a una Expansión |
| **Usuario** | Email, nombre, idioma | Tiene Direcciones y Pedidos |
| **Dirección** | Datos postales y país | Pertenece a un Usuario |
| **Pedido** | Estado, totales, moneda, idioma, id de correlación | Tiene Líneas y un Envío |
| **Línea de pedido** | Precio en el momento de la compra, cantidad | Apunta a un Ejemplar **o** a un Producto sellado |
| **Envío** | Zona, tarifa elegida, número de seguimiento, datos de aduanas | Pertenece a un Pedido |
| **Zona de envío** | Países que incluye | Tiene Tarifas |
| **Tarifa** | Rango de valor o peso, tipo (normal, certificado, con seguro), precio | Pertenece a una Zona |
| **Outbox** | Eventos pendientes de publicar | Ver [03 · Piezas comunes](03-piezas-comunes.md) |

**Datos de cartas:** las Expansiones y Cartas se importan de **TCGdex** (multilingüe, con nombres en español e inglés). Tú solo das de alta tus Ejemplares y tu producto sellado. Detalle en [10 · APIs](10-apis.md).

## Problema 1: no vender dos veces la misma carta

1. Al pulsar "Pagar", los ejemplares pasan a **reservado** con caducidad de **30 minutos**, dentro de una transacción de Postgres. Si alguno ya no está disponible, se avisa al cliente.
2. Los 30 minutos coinciden con la duración mínima de una sesión de Stripe Checkout, así que la reserva cubre toda la sesión.
3. Llega `PagoConfirmado` → los ejemplares pasan a **vendido**.
4. Llega `PagoFallido` o `PagoExpirado` → vuelven a **disponible**.
5. Una **tarea programada** (EventBridge Scheduler, cada pocos minutos) libera las reservas caducadas, por si se pierde algún evento.
6. Si un pago se confirma después de liberarse la reserva y la carta ya se ha vendido a otro cliente, el núcleo publica `ReembolsoSolicitado` automáticamente.

El producto sellado sigue la misma lógica, pero restando y sumando unidades de stock.

## Problema 2: envíos internacionales

- **Zonas**: España, Unión Europea, Reino Unido, EE. UU./Canadá y resto del mundo.
- **Tarifas**: por zona y por valor del pedido. Las cartas pesan poco, así que lo que manda es el valor: carta normal, certificado, o con seguro a partir de cierto importe.
- **Impuestos**: Stripe Tax, en modo test.
- **Aduanas**: para envíos fuera de la UE se guardan los datos de la declaración CN22: descripción, valor y país de origen.
- **Integración con transportistas**: no hace falta para un portfolio. El seguimiento se introduce a mano desde el admin.

## Eventos que publica el núcleo

`PedidoConfirmado`, `PedidoEnviado`, `PedidoCancelado`, `PedidoReembolsado`, `ReembolsoSolicitado`, `EjemplarEliminado`, `ProductoEliminado`, `UsuarioRegistrado`.

El detalle de cada evento está en [03 · Piezas comunes](03-piezas-comunes.md).

## Skills útiles

`nextjs16-react19`, `aws-cognito-auth`, `tailwind-design-system`.
