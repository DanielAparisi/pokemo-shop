# 08 · Repositorio y requisitos

## Estructura del repositorio (monorepo)

```
pokemo-shop/
├── apps/
│   └── web/                  # Núcleo Next.js 16 (escaparate + admin)
│       └── módulos: catalog, inventory, cart, orders, shipping, users
├── services/
│   ├── payments/             # Servicio de Pagos (Lambdas + su infraestructura)
│   ├── images/               # Servicio de Imágenes
│   └── notifications/        # Servicio de Notificaciones
├── packages/
│   ├── events/               # Contratos de eventos compartidos (nombres + esquemas)
│   └── config/               # Configuración común (TypeScript, ESLint)
├── infra/                    # CDK: stacks compartidos (bus de eventos, Cognito, BD)
└── docs/
    ├── arquitectura/         # Esta documentación
    └── adr/                  # Decisiones de arquitectura (por qué B, por qué Postgres…)
```

**Ojo:** ahora Next.js está en la raíz del proyecto. Pasar a monorepo implica moverlo a `apps/web/`. Haz ese movimiento **antes** de empezar a construir, no a mitad del proyecto.

## Cuentas necesarias

| Cuenta | Para qué |
|---|---|
| AWS | Toda la infraestructura. Crea una alerta de presupuesto (por ejemplo 10 €) el primer día. |
| Stripe | Pagos en modo test |
| TCGdex (tcgdex.net) | Fuente principal de expansiones y cartas; no necesita clave |
| Pokémon TCG API (pokemontcg.io) | Opcional: clave gratuita para precios de referencia |
| Dominio (opcional) | Para la demo pública y para verificar el dominio en SES |

## Configuración de AWS

- **Región fija**, por ejemplo `eu-west-1` (Irlanda) o `eu-south-2` (España).
- **SES en modo sandbox**: solo envía a direcciones verificadas. Es suficiente para un portfolio.
- **CDK bootstrap** una vez por cuenta y región.

## Herramientas

- Node.js 22
- Docker (Postgres en local)
- AWS CLI con un perfil configurado
- AWS CDK
- Stripe CLI (para recibir webhooks en local)

## Entornos

| Entorno | Uso |
|---|---|
| Local | Next.js + Postgres en Docker; Stripe CLI para webhooks |
| `dev` | Recursos AWS de desarrollo (Cognito, bus, servicios) |
| `prod` | La demo pública del portfolio |

## Coste aproximado (dev / demo)

| Pieza | Coste |
|---|---|
| Lambda, DynamoDB bajo demanda, SQS, EventBridge, SES, S3 | Capa gratuita o céntimos con poco volumen |
| CloudFront | Capa gratuita con poco tráfico |
| Aurora Serverless v2 | Lo que más pesa. Configúrala para bajar a cero cuando no se use. |
| WAF (si se añade) | Coste fijo mensual; opcional para un portfolio |

Si el presupuesto es muy ajustado, el núcleo puede usar Postgres en Neon en vez de Aurora sin cambiar el resto de la arquitectura.
