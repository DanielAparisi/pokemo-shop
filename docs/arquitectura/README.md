# Arquitectura de pokemo-shop

Tienda online de cartas Pokémon (cartas sueltas y producto sellado). Proyecto de portfolio.

## Índice

| Parte | Contenido |
|---|---|
| [01 · Visión general](01-vision-general.md) | Alcance, decisiones y diagrama general |
| [02 · Núcleo](02-nucleo.md) | Monolito modular Next.js: módulos, modelo de datos, reservas y envíos |
| [03 · Piezas comunes](03-piezas-comunes.md) | Bus de eventos, catálogo de eventos, outbox, seguridad, despliegue, monitorización y pruebas |
| [04 · Servicio de Pagos](04-servicio-pagos.md) | Stripe Checkout, webhooks y reembolsos |
| [05 · Servicio de Imágenes](05-servicio-imagenes.md) | Subida, procesado y entrega de fotos |
| [06 · Servicio de Notificaciones](06-servicio-notificaciones.md) | Emails transaccionales |
| [07 · Flujo de compra](07-flujo-compra.md) | Una compra de principio a fin y sus casos de error |
| [08 · Repositorio y requisitos](08-repositorio-y-requisitos.md) | Estructura del monorepo, cuentas, herramientas, entornos y coste |
| [09 · Plan de construcción](09-plan-de-construccion.md) | Fases en orden "local primero" y qué funciona en local |
| [10 · APIs](10-apis.md) | APIs de la tienda (Server Actions, Route Handlers, APIs internas) y API externa de cartas (TCGdex) |

## Decisiones tomadas

| Decisión | Elección |
|---|---|
| Modelo de negocio | Una sola tienda (sin marketplace) |
| Productos | Solo cartas Pokémon: sueltas (TCG) y producto sellado |
| Objetivo | Portfolio / aprendizaje (Stripe en modo test) |
| Envíos | Internacionales |
| Arquitectura | **B: híbrida**. Núcleo en monolito modular más 3 servicios independientes (Pagos, Imágenes, Notificaciones) |
| Base de datos del núcleo | PostgreSQL (Aurora Serverless v2) |
| CMS | Ninguno por ahora |
| Datos de cartas | Importados desde TCGdex (multilingüe) a la base de datos propia |
| Desarrollo | Local primero (Postgres en Docker); AWS a partir del login y el primer servicio |

## Regla de comunicación

Lo que el usuario está esperando en pantalla va con **llamada directa**. Lo que puede ocurrir después va con **eventos**.
