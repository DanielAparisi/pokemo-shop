---
name: aws-s3-storage
description: >-
  Almacenamiento de ficheros con Amazon S3 desde Next.js y Lambda: subidas con presigned URLs
  (PUT/POST), descargas privadas, imágenes de producto, CloudFront + OAC, CORS, políticas de bucket,
  lifecycle, eventos S3 y SDK v3 (@aws-sdk/client-s3). Úsala cuando el usuario mencione S3, "subir
  imágenes/archivos", buckets, presigned URL, CDN de imágenes, CORS de S3 o hosting estático.
---

# Amazon S3 en Next.js / Lambda

## Reglas de oro

1. **Bucket privado siempre** (Block Public Access ON). Lo público se sirve vía **CloudFront + Origin Access Control (OAC)**.
2. El navegador **no** recibe credenciales AWS: el servidor genera **presigned URLs** de corta duración tras autenticar y autorizar al usuario.
3. Las claves (keys) las decide el servidor, nunca el cliente: `products/<productId>/<uuid>.webp`, `users/<sub>/avatar/<uuid>.jpg`.
4. Usa AWS SDK **v3** modular (`@aws-sdk/client-s3`, `@aws-sdk/s3-request-presigner`, `@aws-sdk/s3-presigned-post`). Nunca `aws-sdk` v2.

## Subida directa con presigned POST (permite limitar tamaño y tipo)

```ts
// app/api/uploads/route.ts  (Route Handler, runtime Node.js)
import { S3Client } from "@aws-sdk/client-s3";
import { createPresignedPost } from "@aws-sdk/s3-presigned-post";
import { randomUUID } from "node:crypto";

const s3 = new S3Client({ region: process.env.AWS_REGION }); // a nivel de módulo
const ALLOWED = ["image/jpeg", "image/png", "image/webp"] as const;

export async function POST(req: Request) {
  const user = await requireUser(/* token de la cookie */); // ver skill aws-cognito-auth
  const { contentType } = await req.json();
  if (!ALLOWED.includes(contentType)) return Response.json({ error: "tipo no permitido" }, { status: 400 });

  const key = `users/${user.sub}/uploads/${randomUUID()}`;
  const post = await createPresignedPost(s3, {
    Bucket: process.env.UPLOADS_BUCKET!,
    Key: key,
    Conditions: [["content-length-range", 1, 5 * 1024 * 1024], ["eq", "$Content-Type", contentType]],
    Fields: { "Content-Type": contentType },
    Expires: 60,
  });
  return Response.json({ ...post, key });
}
```

Cliente: `FormData` con todos los `fields` **primero** y el `file` **al final**, `POST` a `post.url`.

Alternativa más simple (sin límite de tamaño en la firma): `getSignedUrl(s3, new PutObjectCommand({...}), { expiresIn: 60 })` y `fetch(url, { method: "PUT", body: file, headers: { "Content-Type": type } })`.

## Descarga privada

```ts
import { GetObjectCommand } from "@aws-sdk/client-s3";
import { getSignedUrl } from "@aws-sdk/s3-request-presigner";
const url = await getSignedUrl(s3, new GetObjectCommand({ Bucket, Key, ResponseContentDisposition: "attachment" }), { expiresIn: 300 });
```

Comprueba antes que el usuario es dueño de `Key` (prefijo `users/<sub>/`).

## CORS del bucket (necesario para subidas desde el navegador)

```json
[{ "AllowedOrigins": ["http://localhost:3000", "https://tu-dominio.com"],
   "AllowedMethods": ["PUT", "POST", "GET"], "AllowedHeaders": ["*"],
   "ExposeHeaders": ["ETag"], "MaxAgeSeconds": 3000 }]
```

Nunca `"AllowedOrigins": ["*"]` en un bucket con escritura.

## CDK

```ts
const bucket = new s3.Bucket(this, "Uploads", {
  blockPublicAccess: s3.BlockPublicAccess.BLOCK_ALL,
  encryption: s3.BucketEncryption.S3_MANAGED,
  enforceSSL: true,
  versioned: true,
  cors: [{ allowedOrigins: [siteUrl], allowedMethods: [s3.HttpMethods.PUT, s3.HttpMethods.POST], allowedHeaders: ["*"] }],
  lifecycleRules: [
    { prefix: "tmp/", expiration: Duration.days(1) },
    { abortIncompleteMultipartUploadAfter: Duration.days(7) },
  ],
  removalPolicy: RemovalPolicy.RETAIN,
});
const cdn = new cloudfront.Distribution(this, "Cdn", {
  defaultBehavior: { origin: origins.S3BucketOrigin.withOriginAccessControl(bucket), viewerProtocolPolicy: cloudfront.ViewerProtocolPolicy.REDIRECT_TO_HTTPS },
});
bucket.grantPut(uploadUrlFn); // solo lo que necesita
```

## Imágenes en Next.js

- Sirve las imágenes por el dominio de CloudFront y añádelo a `images.remotePatterns` en `next.config.ts` (revisa la doc de `next/image` en `node_modules/next/dist/docs/`).
- Procesado (thumbnails, webp): evento `s3:ObjectCreated:*` en prefijo `uploads/` → Lambda con `sharp` → escribe en prefijo **distinto** (`processed/`) para no crear bucles infinitos.

## Errores frecuentes

- `SignatureDoesNotMatch` → el `Content-Type` del PUT no coincide con el firmado, o reloj desfasado.
- Error CORS en navegador → falta el origen en CORS del bucket, o el preflight no permite el header.
- `AccessDenied` con presigned URL → el rol que firmó no tiene `s3:PutObject`/`GetObject` sobre esa key, o la URL expiró.
- Bucle infinito de Lambda → el trigger y la salida usan el mismo prefijo.
- `403` en CloudFront → falta la bucket policy de OAC (CDK la añade con `withOriginAccessControl`).

Relacionadas: `aws-cognito-auth`, `aws-lambda`, `aws-amplify` (Amplify Storage).
