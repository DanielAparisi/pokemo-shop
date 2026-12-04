---
name: aws-amplify
description: >-
  AWS Amplify Gen 2 para apps Next.js: Amplify Hosting (SSR, ramas, previews, variables de entorno),
  backend definido en TypeScript (amplify/auth, amplify/data, amplify/storage, amplify/functions),
  sandbox local, y librerías cliente (aws-amplify, @aws-amplify/adapter-nextjs, Amplify UI). Úsala
  cuando el usuario mencione Amplify, desplegar Next.js en AWS, amplify_outputs.json, `npx ampx`,
  Amplify Data/Storage/Auth o el Authenticator de Amplify UI.
---

# AWS Amplify Gen 2 con Next.js

Amplify Gen 2 = backend en código TypeScript (`amplify/`) sobre CDK + Hosting con CI/CD por rama. **No uses la CLI de Gen 1** (`amplify init`, `amplify add auth`): es el modelo antiguo.

## Instalación en un proyecto existente

```bash
npm create amplify@latest        # crea amplify/ y añade dependencias
npm i aws-amplify @aws-amplify/adapter-nextjs @aws-amplify/ui-react
npx ampx sandbox                  # backend personal en la nube; genera amplify_outputs.json
```

`npx ampx sandbox` crea recursos reales en la cuenta AWS del perfil activo: **confírmalo con el usuario antes de lanzarlo** y recuerda `npx ampx sandbox delete` al terminar. Añade `amplify_outputs.json` a `.gitignore` (se genera por entorno).

## Estructura del backend

```
amplify/
  backend.ts            # defineBackend({ auth, data, storage, ...functions })
  auth/resource.ts      # Cognito
  data/resource.ts      # AppSync + DynamoDB
  storage/resource.ts   # S3
  functions/<name>/resource.ts + handler.ts
```

```ts
// amplify/auth/resource.ts
export const auth = defineAuth({ loginWith: { email: true }, groups: ["admin"] });

// amplify/data/resource.ts
const schema = a.schema({
  Product: a.model({
    name: a.string().required(),
    price: a.float().required(),
    imageKey: a.string(),
  }).authorization((allow) => [allow.publicApiKey().to(["read"]), allow.group("admin")]),
  Order: a.model({
    items: a.json().required(),
    total: a.float().required(),
  }).authorization((allow) => [allow.owner()]),
});
export type Schema = ClientSchema<typeof schema>;
export const data = defineData({ schema, authorizationModes: { defaultAuthorizationMode: "userPool", apiKeyAuthorizationMode: { expiresInDays: 30 } } });

// amplify/storage/resource.ts
export const storage = defineStorage({
  name: "shopMedia",
  access: (allow) => ({
    "products/*": [allow.guest.to(["read"]), allow.groups(["admin"]).to(["read", "write", "delete"])],
    "users/{entity_id}/*": [allow.entity("identity").to(["read", "write", "delete"])],
  }),
});
```

Para recursos que Amplify no cubre, usa CDK dentro de `backend.ts` (`backend.createStack("Extra")`) en vez de salir de Amplify.

## Cliente en Next.js (App Router)

```ts
// lib/amplify-server.ts
import { createServerRunner } from "@aws-amplify/adapter-nextjs";
import outputs from "@/amplify_outputs.json";
export const { runWithAmplifyServerContext } = createServerRunner({ config: outputs });
```

```tsx
// app/ConfigureAmplify.tsx
"use client";
import { Amplify } from "aws-amplify";
import outputs from "@/amplify_outputs.json";
Amplify.configure(outputs, { ssr: true });
export default function ConfigureAmplify() { return null; }
```

- Server Components / Route Handlers: `runWithAmplifyServerContext({ nextServerContext: { cookies }, operation: (ctx) => fetchAuthSession(ctx) })`, y para datos `generateServerClientUsingCookies<Schema>({ config: outputs, cookies })`.
- Cliente: `generateClient<Schema>()` → `client.models.Product.list()`, `.create()`, `.observeQuery()`.
- Proteger rutas: en Next.js 16 el fichero es **`proxy.ts`** (antes `middleware.ts`); lee `node_modules/next/dist/docs/` antes de escribirlo y verifica la versión soportada por `@aws-amplify/adapter-nextjs`.
- UI de login rápida: `<Authenticator>` de `@aws-amplify/ui-react` (importa `@aws-amplify/ui-react/styles.css`, o estiliza con Tailwind).

## Hosting

- Conecta el repo en la consola de Amplify; cada rama = entorno (`main` → prod, `dev` → dev). Previews de PR opcionales.
- Build: Amplify detecta Next.js SSR. Fichero `amplify.yml` si necesitas personalizar (`npx ampx pipeline-deploy --branch $AWS_BRANCH --app-id $AWS_APP_ID` en la fase backend).
- Variables de entorno y **secretos**: `npx ampx sandbox secret set NOMBRE` / secrets en consola → `secret("NOMBRE")` en el backend. Las `NEXT_PUBLIC_*` acaban en el bundle del navegador: nunca pongas secretos ahí.
- Comprueba que la versión de Next.js del proyecto (16.x) está soportada por Amplify Hosting antes de desplegar; si no, alternativa: OpenNext/SST (ver `aws-serverless-architecture`).

## Errores frecuentes

- `Amplify has not been configured` → falta `Amplify.configure` en el cliente o `{ ssr: true }`.
- `Unauthorized` en Data → la regla `authorization` del modelo no cubre ese modo (API key vs userPool) o falta `authMode` en la llamada.
- `amplify_outputs.json` no encontrado en el build → falta la fase backend en `amplify.yml` o el sandbox no se ha ejecutado.
- Cambios de schema que borran tablas: revisa el diff del deploy; usa `RemovalPolicy.RETAIN` en prod para tablas críticas.

Relacionadas: `aws-cognito-auth`, `aws-s3-storage`, `aws-lambda`, `aws-serverless-architecture`.
