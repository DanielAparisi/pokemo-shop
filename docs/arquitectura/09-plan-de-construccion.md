# 09 · Plan de construcción

Estrategia **local primero**: el catálogo se construye en local, sin coste de AWS. AWS entra cuando hace falta de verdad: el login y el primer servicio. Cada fase termina con algo que funciona y se puede enseñar.

## Fases

| Fase | Dónde | Qué se construye | Resultado | Skills útiles |
|---|---|---|---|---|
| 1 · Cimientos locales | Local | Monorepo (`apps/web`), Postgres en Docker, migraciones, variables de entorno, contratos de eventos en `packages/events`, tabla outbox | El proyecto arranca en local con su base de datos | `nextjs16-react19` |
| 2 · Catálogo | Local | Importador de expansiones y cartas desde TCGdex (ver [10 · APIs](10-apis.md)), escaparate con búsqueda y filtros | Se puede navegar por el catálogo | `nextjs16-react19`, `tailwind-design-system` |
| 3 · Inventario y admin | Local | Alta de ejemplares y producto sellado, todavía sin fotos propias ni login real | La tienda tiene stock | `nextjs16-react19` |
| 4 · Login | AWS `dev` | User Pool de Cognito, login de clientes y grupo `admin` | El admin queda protegido y los clientes tienen cuenta | `aws-cognito-auth` |
| 5 · Bus y servicio de Imágenes | AWS `dev` | CDK con el stack compartido (bus de eventos), servicio de Imágenes, publicador del outbox | Primer servicio independiente; los ejemplares tienen fotos | `aws-serverless-architecture`, `aws-s3-storage`, `aws-lambda` |
| 6 · Carrito y reservas | Local + AWS `dev` | Carrito, reservas de 30 minutos, tarea de reservas caducadas | Se puede preparar una compra | `nextjs16-react19` |
| 7 · Servicio de Pagos | AWS `dev` + Stripe CLI | Stripe Checkout, webhooks, eventos de pago, reembolsos | Se puede comprar de principio a fin (modo test) | `aws-lambda`, `aws-serverless-architecture` |
| 8 · Envíos internacionales | Local + AWS `dev` | Zonas, tarifas, Stripe Tax, datos de aduanas | Checkout internacional completo | `nextjs16-react19` |
| 9 · Servicio de Notificaciones | AWS `dev` | Emails en español e inglés con SES | El cliente recibe sus emails | `aws-lambda` |
| 10 · Paso a AWS y demo | AWS `prod` | Aurora Serverless v2, núcleo desplegado (Amplify Hosting o SST), monitorización, diagrama y ADRs | Demo pública lista para el portfolio | `aws-serverless-architecture`, `archify` |

## Qué funciona en local y qué no

| Pieza | Local | AWS |
|---|---|---|
| Next.js (núcleo) | `npm run dev` | Amplify Hosting o SST (fase 10) |
| PostgreSQL | Docker, **misma versión mayor que Aurora** | Aurora Serverless v2 (fase 10); solo cambia la URL de conexión |
| Importador de cartas | Contra el Postgres de Docker | La misma lógica, como tarea desde el admin o tarea programada |
| Cognito | No se puede ejecutar en local (solo con herramientas de pago) | User Pool de `dev` desde la fase 4 (gratis con pocos usuarios) |
| S3, Lambda, SQS, EventBridge, SES | Se podrían simular con LocalStack, pero añade complejidad y no se comporta igual en todo | AWS `dev` de verdad, cuesta céntimos con poco uso |
| Stripe | Stripe CLI reenvía los webhooks a tu máquina | Webhook apuntando al servicio de Pagos |

## Reglas para que el paso a AWS sea solo cambiar configuración

1. **Toda conexión externa por variable de entorno**: URL de la base de datos, ids de Cognito, URLs de las APIs de los servicios. Nunca "localhost" ni nombres de recursos AWS escritos en el código.
2. **Migraciones desde el primer día**: el mismo historial crea las tablas en Docker y luego en Aurora. Nunca tablas creadas a mano.
3. **Postgres estándar**: conexión normal y sin funciones que Aurora no soporte.
4. **Eventos al outbox desde el principio**, aunque en local nadie los consuma. Al conectar EventBridge en la fase 5, el núcleo ya los tiene.

## Orden de los servicios

1. **Imágenes** primero (fase 5): es el más sencillo y sirve para estrenar el bus, las colas y CDK.
2. **Pagos** después (fase 7): es el más crítico.
3. **Notificaciones** al final (fase 9): depende de que existan los eventos del núcleo.

## Antes de empezar la fase 1

- [ ] Cerrar el catálogo de eventos con los campos de cada uno.
- [ ] Cerrar el modelo de datos.
- [ ] Escribir las primeras decisiones de arquitectura (ADR): por qué B, por qué Postgres, por qué EventBridge, por qué local primero.
- [ ] Elegir la versión de Postgres compatible con Aurora Serverless v2.
- [ ] Probar la API de TCGdex y comprobar sus condiciones de uso actuales.
- [ ] Comprobar si Amplify Hosting soporta Next.js 16 con Cache Components, o elegir SST/OpenNext (se necesita en la fase 10).
- [ ] Mover Next.js a `apps/web/`.
