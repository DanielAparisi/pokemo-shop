---
name: aws-lambda
description: >-
  Escribir, probar, desplegar y depurar funciones AWS Lambda en TypeScript/Node.js: handlers para API
  Gateway, SQS, S3, EventBridge y triggers de Cognito, AWS SDK v3, Powertools, empaquetado con
  esbuild/NodejsFunction, cold starts, timeouts, idempotencia, DLQ y logs en CloudWatch. Úsala
  cuando el usuario mencione Lambda, "función serverless", handler, cold start, o errores de
  ejecución en Lambda.
---

# AWS Lambda (TypeScript / Node.js)

## Plantilla de handler (API Gateway HTTP API)

```ts
// functions/orders/handler.ts
import type { APIGatewayProxyHandlerV2WithJWTAuthorizer } from "aws-lambda";
import { DynamoDBClient } from "@aws-sdk/client-dynamodb";
import { DynamoDBDocumentClient, PutCommand } from "@aws-sdk/lib-dynamodb";
import { Logger } from "@aws-lambda-powertools/logger";
import { z } from "zod";

// Fuera del handler: se reutiliza entre invocaciones (menos cold start)
const logger = new Logger({ serviceName: "orders" });
const ddb = DynamoDBDocumentClient.from(new DynamoDBClient({}));
const TABLE = process.env.TABLE_NAME!;

const Body = z.object({ items: z.array(z.object({ productId: z.string(), qty: z.number().int().positive() })).min(1) });

export const handler: APIGatewayProxyHandlerV2WithJWTAuthorizer = async (event) => {
  const userId = event.requestContext.authorizer.jwt.claims.sub as string; // ya verificado por el authorizer
  const parsed = Body.safeParse(JSON.parse(event.body ?? "{}"));
  if (!parsed.success) return json(400, { error: parsed.error.flatten() });

  const orderId = crypto.randomUUID();
  await ddb.send(new PutCommand({
    TableName: TABLE,
    Item: { PK: `USER#${userId}`, SK: `ORDER#${new Date().toISOString()}#${orderId}`, ...parsed.data },
    ConditionExpression: "attribute_not_exists(PK)",
  }));
  logger.info("order created", { orderId });
  return json(201, { orderId });
};

const json = (statusCode: number, body: unknown) => ({
  statusCode, headers: { "content-type": "application/json" }, body: JSON.stringify(body),
});
```

## Reglas

- **Runtime**: Node.js 22.x (o el más reciente soportado), **arm64**. ESM o CJS, pero consistente.
- **SDK v3** modular; el runtime incluye uno, pero empaqueta tu versión si dependes de features nuevas.
- **Clientes y config fuera del handler**; nada de estado mutable por usuario en variables globales.
- **Validar input** (zod) en cada handler; nunca confiar en `event.body`.
- **Errores**: en APIs devolver códigos HTTP claros; en consumidores de colas **lanzar** para que se reintente (y DLQ tras N intentos).
- **Timeout** del Lambda < timeout del que lo invoca (API Gateway HTTP: 30 s). Visibility timeout de SQS ≥ 6× timeout del Lambda.
- **Idempotencia**: los eventos pueden llegar más de una vez (SQS, EventBridge, S3). Usa `ConditionExpression` o Powertools Idempotency.
- **Secretos**: Secrets Manager / SSM con caché (Powertools Parameters), no en variables de entorno en claro si son sensibles.
- **Logs**: Powertools Logger (JSON), nunca loguear tokens, contraseñas ni datos personales completos.

## Otros tipos de evento

```ts
// SQS con fallos parciales (activar reportBatchItemFailures en el event source)
import type { SQSEvent, SQSBatchResponse } from "aws-lambda";
export const handler = async (event: SQSEvent): Promise<SQSBatchResponse> => {
  const batchItemFailures: { itemIdentifier: string }[] = [];
  for (const r of event.Records) {
    try { await process(JSON.parse(r.body)); }
    catch (e) { batchItemFailures.push({ itemIdentifier: r.messageId }); }
  }
  return { batchItemFailures };
};
```

- **S3**: `S3Handler`; la key viene URL-encoded → `decodeURIComponent(key.replace(/\+/g, " "))`.
- **Cognito triggers** (`PostConfirmationTriggerHandler`, `PreTokenGenerationTriggerHandler`…): **devolver siempre `event`**; tiempo límite de 5 s impuesto por Cognito.
- **EventBridge**: `EventBridgeHandler<"OrderPlaced", Detail, void>`.

## Empaquetado y despliegue (CDK)

```ts
new NodejsFunction(this, "OrdersFn", {
  entry: "functions/orders/handler.ts",
  runtime: lambda.Runtime.NODEJS_22_X,
  architecture: lambda.Architecture.ARM_64,
  memorySize: 512,
  timeout: Duration.seconds(10),
  logGroup: new logs.LogGroup(this, "OrdersLogs", { retention: logs.RetentionDays.ONE_MONTH }),
  tracing: lambda.Tracing.ACTIVE,
  bundling: { minify: true, sourceMap: true, externalModules: [] },
  environment: { TABLE_NAME: table.tableName, NODE_OPTIONS: "--enable-source-maps" },
});
```

`sharp` y otros binarios nativos: instalarlos para `linux-arm64` (`nodeModules: ["sharp"]` + `forceDockerBundling`) o usar una Layer.

## Probar

- **Unit tests**: el handler es una función; llámala con un evento de ejemplo (`@types/aws-lambda` para tipos) y mockea el SDK con `aws-sdk-client-mock`.
- **Local**: `sam local invoke -e event.json` (con plantilla SAM o `cdk synth`), o ejecutar el handler con `tsx`.
- **Remoto** (sólo con permiso del usuario, ejecuta código real): `aws lambda invoke --function-name X --payload fileb://event.json out.json`.

## Depurar

| Síntoma | Causa habitual |
|---|---|
| `Task timed out after X seconds` | Llamada externa colgada, falta `await`, o Lambda en VPC sin NAT/endpoint. |
| `Runtime.ImportModuleError` | Handler mal referenciado (`file.export`), ESM/CJS mezclado, módulo no empaquetado. |
| `AccessDeniedException` | Falta permiso IAM: añade el `grant*` concreto, no `*`. |
| Cold starts altos | Bundle grande (minifica, quita deps), demasiada init; considera provisioned concurrency solo si hace falta. |
| Reprocesado infinito en SQS | El handler lanza siempre → configura DLQ y `maxReceiveCount`. |
| `502` desde API Gateway | La respuesta no tiene el formato `{ statusCode, body }` o `body` no es string. |

Logs: `aws logs tail /aws/lambda/<nombre> --follow`.

Relacionadas: `aws-serverless-architecture`, `aws-cognito-auth` (triggers), `aws-s3-storage` (eventos S3).
