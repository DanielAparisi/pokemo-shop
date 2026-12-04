---
name: aws-cognito-auth
description: >-
  Autenticación y autorización con Amazon Cognito (User Pools, Identity Pools, Hosted UI / Managed
  Login, OAuth2/OIDC, JWT) en apps Next.js. Úsala cuando el usuario quiera login, registro, sesión,
  "iniciar sesión", "auth", proteger rutas, verificar tokens JWT de Cognito, grupos/roles de
  usuario, login social (Google, Apple), MFA, o dar a usuarios acceso temporal a AWS (S3, etc.).
---

# Amazon Cognito: autenticación en Next.js

## Conceptos clave (elige bien antes de escribir código)

| Pieza | Para qué sirve |
|---|---|
| **User Pool** | Directorio de usuarios: registro, login, MFA, emite **ID token**, **access token** y **refresh token** (JWT). |
| **App client** | Configuración del cliente dentro del User Pool. Para una web pública: **sin client secret** + PKCE. |
| **Managed Login / Hosted UI** | Pantallas de login alojadas por Cognito (OAuth2 Authorization Code + PKCE). Opción más segura y rápida. |
| **Identity Pool** | Cambia un token de Cognito por **credenciales AWS temporales** (STS) con un rol IAM. Solo si el navegador debe llamar a AWS directamente (p. ej. subir a S3 sin pasar por tu backend). |
| **Grupos** | Llegan en el claim `cognito:groups`; úsalos para roles (`admin`, `customer`). |

Regla: **ID token** = quién es el usuario (para la UI). **Access token** = para autorizar llamadas a tus APIs (API Gateway, Lambdas, Route Handlers).

## Flujo recomendado en este proyecto (Next.js 16, App Router)

1. Login con Managed Login (Authorization Code + PKCE) o con `aws-amplify/auth` (`signIn`, `signUp`, `confirmSignUp`, `signOut`, `fetchAuthSession`).
2. Guardar la sesión en **cookies httpOnly, Secure, SameSite=Lax** (nunca en `localStorage`). Con Amplify en SSR usar `@aws-amplify/adapter-nextjs` (`createServerRunner`, `runWithAmplifyServerContext`) que gestiona cookies.
3. Proteger rutas en **`proxy.ts`** (en Next.js 16 `middleware.ts` está deprecado y renombrado a `proxy`; consulta `node_modules/next/dist/docs/` antes de escribirlo).
4. Verificar SIEMPRE el JWT en servidor (Route Handlers, Server Actions, Lambdas) antes de confiar en él.

### Verificar JWT en servidor

```ts
// lib/auth/verify.ts
import { CognitoJwtVerifier } from "aws-jwt-verify";

const verifier = CognitoJwtVerifier.create({
  userPoolId: process.env.COGNITO_USER_POOL_ID!,
  clientId: process.env.COGNITO_CLIENT_ID!,
  tokenUse: "access", // "id" si verificas el ID token
});

export async function requireUser(token: string | undefined, group?: string) {
  if (!token) throw new Error("UNAUTHENTICATED");
  const payload = await verifier.verify(token); // valida firma (JWKS cacheado), exp, iss, client_id, token_use
  if (group && !(payload["cognito:groups"] ?? []).includes(group)) throw new Error("FORBIDDEN");
  return payload;
}
```

`aws-jwt-verify` cachea el JWKS; crea el verifier **una vez a nivel de módulo**.

### Amplify Auth en el cliente (si se usa Amplify)

```ts
import { Amplify } from "aws-amplify";
import { signIn, fetchAuthSession } from "aws-amplify/auth";

Amplify.configure({
  Auth: { Cognito: { userPoolId: "...", userPoolClientId: "...", loginWith: { email: true } } },
}, { ssr: true });

const { nextStep } = await signIn({ username: email, password });
// nextStep.signInStep puede pedir MFA, cambio de contraseña, confirmar registro…
const { tokens } = await fetchAuthSession();
```

Gestiona todos los `nextStep.signInStep` (`CONFIRM_SIGN_UP`, `CONFIRM_SIGN_IN_WITH_TOTP_CODE`, `CONFIRM_SIGN_IN_WITH_NEW_PASSWORD_REQUIRED`, `DONE`…).

## Infraestructura (CDK, TypeScript)

```ts
const pool = new cognito.UserPool(this, "Users", {
  selfSignUpEnabled: true,
  signInAliases: { email: true },
  autoVerify: { email: true },
  passwordPolicy: { minLength: 12, requireSymbols: false },
  mfa: cognito.Mfa.OPTIONAL,
  mfaSecondFactor: { otp: true, sms: false },
  accountRecovery: cognito.AccountRecovery.EMAIL_ONLY,
  removalPolicy: RemovalPolicy.RETAIN, // nunca borres usuarios por un deploy
});
const client = pool.addClient("Web", {
  generateSecret: false,
  authFlows: { userSrp: true },
  oAuth: { flows: { authorizationCodeGrant: true }, callbackUrls: ["http://localhost:3000/api/auth/callback"] },
});
new cognito.CfnUserPoolGroup(this, "Admins", { userPoolId: pool.userPoolId, groupName: "admin" });
```

Triggers útiles (Lambdas): `PreSignUp` (validar/auto-confirmar), `PostConfirmation` (crear perfil en DynamoDB, añadir a grupo), `PreTokenGeneration` (añadir claims).

## Checklist de seguridad

- [ ] App client público sin secret; PKCE activado.
- [ ] Tokens en cookies httpOnly; nada de tokens en `localStorage` ni en logs.
- [ ] Verificación de firma + `token_use` + `client_id` en cada endpoint protegido. Nunca decodificar sin verificar (`jwt-decode` NO es verificación).
- [ ] Autorización por grupos en servidor, no solo ocultando botones en la UI.
- [ ] `PreventUserExistenceErrors` activado en el app client (no revelar si un email existe).
- [ ] Callback/logout URLs explícitas por entorno (local, preview, prod).
- [ ] Rol IAM del Identity Pool con mínimo privilegio (p. ej. S3 solo `private/${cognito-identity.amazonaws.com:sub}/*`).
- [ ] User Pool con `RemovalPolicy.RETAIN` y deletion protection en prod.

## Errores frecuentes

- `NotAuthorizedException` al usar un app client **con** secret desde el navegador → crea un client sin secret.
- Token "inválido" en el backend → estás verificando un ID token como `access` o al revés.
- Grupos vacíos en el ID token tras añadir al usuario a un grupo → hay que refrescar la sesión (`fetchAuthSession({ forceRefresh: true })`).
- Redirect mismatch en Hosted UI → la URL debe coincidir exactamente (incluida la barra final).

Relacionadas: `aws-amplify` (Amplify Auth/Gen 2), `aws-lambda` (triggers), `aws-s3-storage` (acceso por usuario).
