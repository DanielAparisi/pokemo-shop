---
name: aws-serverless-architecture
description: >-
  Diseño de arquitecturas serverless en AWS (API Gateway, Lambda, DynamoDB, S3, Cognito, SQS, SNS,
  EventBridge, Step Functions, CloudFront) e infraestructura como código con AWS CDK o SAM. Úsala
  cuando el usuario pida "arquitectura serverless", diseñar un backend en AWS, elegir servicios,
  modelar DynamoDB, colas/eventos, desplegar con CDK/SAM, costes, entornos dev/prod, o revisar
  una arquitectura AWS existente.
---

# Arquitectura serverless en AWS

## Proceso

1. **Requisitos primero**: casos de uso, volumen esperado (req/s, picos), latencia, datos (relaciones, patrones de acceso), quién es el usuario (anónimo / Cognito), presupuesto.
2. **Elegir el patrón** (tabla abajo) y dibujar el flujo antes de escribir IaC. Para el diagrama usa la skill `archify` si está disponible.
3. **IaC desde el día 1**: AWS CDK (TypeScript, preferido en este repo JS/TS) o SAM. Nada creado a mano en consola salvo pruebas.
4. **Entornos** separados (`dev`, `prod`), idealmente en cuentas distintas; nombres y config por stage.
5. Seguridad, observabilidad y costes (checklists abajo) antes de dar por terminado.

## Patrones de referencia

| Necesidad | Patrón |
|---|---|
| API REST/JSON para la web | **API Gateway HTTP API** → Lambda → DynamoDB. Authorizer JWT de Cognito integrado. |
| Frontend Next.js | Amplify Hosting (SSR gestionado) **o** OpenNext/SST sobre Lambda + CloudFront. Estáticos en S3 + CloudFront. |
| Subida de ficheros | Presigned URL desde Lambda → el navegador sube directo a S3 → evento S3 → Lambda de procesado. |
| Trabajo lento / desacoplar | API → **SQS** → Lambda consumidora (con DLQ). Responder 202 al cliente. |
| Fan-out de eventos de dominio | **EventBridge** (bus propio) con reglas por tipo de evento; o SNS → varias SQS. |
| Flujos con pasos, reintentos, esperas (p. ej. checkout/pedido) | **Step Functions** (Express para alto volumen corto, Standard para largo/auditable). |
| Tareas programadas | EventBridge Scheduler → Lambda. |
| Tiempo real | API Gateway WebSocket o AppSync subscriptions. |
| Datos relacionales complejos | Aurora Serverless v2 / RDS Proxy (no DynamoDB). |

## DynamoDB: modelar por patrones de acceso

- Lista primero las consultas ("pedidos de un usuario ordenados por fecha", "producto por id").
- Claves genéricas `PK`/`SK` (single-table) o una tabla por agregado si el equipo prefiere simplicidad; ambas válidas, decide y documenta.
- Ejemplo tienda: `PK=USER#<id> SK=ORDER#<isoDate>#<orderId>`; `PK=PRODUCT#<id> SK=META`; GSI1 `GSI1PK=CATEGORY#<cat> GSI1SK=PRICE#<padded>`.
- Billing `PAY_PER_REQUEST` al empezar. Activar Point-in-Time Recovery. `ConditionExpression` para evitar sobrescrituras e idempotencia.
- Nunca `Scan` en rutas calientes.

## Esqueleto CDK

```ts
// infra/lib/api-stack.ts
const table = new dynamodb.TableV2(this, "Table", {
  partitionKey: { name: "PK", type: dynamodb.AttributeType.STRING },
  sortKey: { name: "SK", type: dynamodb.AttributeType.STRING },
  billing: dynamodb.Billing.onDemand(),
  pointInTimeRecoverySpecification: { pointInTimeRecoveryEnabled: true },
  removalPolicy: stage === "prod" ? RemovalPolicy.RETAIN : RemovalPolicy.DESTROY,
});

const fn = new NodejsFunction(this, "OrdersFn", {
  entry: "functions/orders/handler.ts",
  runtime: lambda.Runtime.NODEJS_22_X,
  architecture: lambda.Architecture.ARM_64,
  memorySize: 512,
  timeout: Duration.seconds(10),
  environment: { TABLE_NAME: table.tableName },
});
table.grantReadWriteData(fn); // mínimo privilegio vía grants

const api = new apigwv2.HttpApi(this, "Api", {
  corsPreflight: { allowOrigins: [siteUrl], allowMethods: [apigwv2.CorsHttpMethod.ANY], allowHeaders: ["authorization", "content-type"] },
});
api.addRoutes({
  path: "/orders", methods: [apigwv2.HttpMethod.GET, apigwv2.HttpMethod.POST],
  integration: new HttpLambdaIntegration("Orders", fn),
  authorizer: new HttpUserPoolAuthorizer("Cognito", userPool, { userPoolClients: [client] }),
});
```

Comandos: `npx cdk bootstrap` (una vez por cuenta/región), `npx cdk diff`, `npx cdk deploy --context stage=dev`. **Muestra el `cdk diff` y pide confirmación al usuario antes de cualquier `deploy` o `destroy`**: crea recursos reales con coste.

## Checklist de seguridad

- [ ] IAM con mínimo privilegio (usar `grant*` de CDK, sin `*` en acciones/recursos).
- [ ] Secretos en **Secrets Manager / SSM Parameter Store**, nunca en código ni en variables en claro del repo.
- [ ] Endpoints protegidos con authorizer (Cognito JWT) y validación de input (zod) en cada Lambda.
- [ ] S3 con Block Public Access; contenido público solo vía CloudFront + OAC.
- [ ] WAF en CloudFront/API si es público; throttling en API Gateway.
- [ ] Cifrado en reposo (por defecto) y TLS en tránsito.

## Observabilidad

- Logs estructurados JSON (Powertools for AWS Lambda: Logger, Tracer, Metrics), retención de logs definida (p. ej. 30 días).
- Alarmas CloudWatch: errores Lambda, throttles, `ApproximateAgeOfOldestMessage` en SQS, mensajes en DLQ, 5xx de API.
- X-Ray / tracing activado en Lambda y API.

## Costes

- Lambda en ARM64, memoria ajustada (Lambda Power Tuning), timeouts cortos.
- HTTP API (más barato que REST API) salvo que se necesiten features de REST API (usage plans, request validation nativa).
- DynamoDB on-demand al principio; TTL para datos temporales (carritos, sesiones).
- Configura **AWS Budgets** con alerta al crear la cuenta.
- Evita NAT Gateway si no hace falta VPC (coste fijo alto).

Relacionadas: `aws-lambda`, `aws-cognito-auth`, `aws-s3-storage`, `aws-amplify`.
