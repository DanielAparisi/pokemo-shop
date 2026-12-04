---
name: nextjs16-react19
description: >-
  Buenas prácticas para Next.js 16 (App Router, Cache Components, "use cache", proxy.ts, Server
  Actions, Route Handlers, params/searchParams asíncronos, next/image, metadata) y React 19.2
  (Server/Client Components, Actions, useActionState, useOptimistic, use, Suspense, Activity,
  useEffectEvent). Úsala SIEMPRE que se escriba, revise, depure o refactorice código de páginas,
  layouts, componentes, data fetching, caché, formularios, navegación o configuración de Next.js
  en este proyecto, o cuando el usuario pregunte "cómo se hace X en Next/React".
---

# Next.js 16 + React 19 (este proyecto)

Stack: **Next.js 16.5, React 19.3, TypeScript, Tailwind v4, Turbopack**. `next.config.ts` tiene
**`cacheComponents: true`** y **`partialPrefetching: true`**: todo lo de abajo asume eso.

> Next.js 16 cambia APIs respecto a lo que "sabes". Ante cualquier duda, **lee la doc local**
> antes de escribir código: `node_modules/next/dist/docs/` (`app/getting-started/*`,
> `app/api-reference/*`, `app/guides/upgrading/version-16.md`). Los errores del dev overlay
> enlazan a `docs/messages/*.md` con la solución.

## Lo que cambió en Next.js 16 (no escribir código de la versión 14/15)

| Antes | Ahora (16) |
|---|---|
| `middleware.ts` / `export function middleware` | **`proxy.ts`** / `export function proxy` (runtime Node.js, sin edge) |
| `params.slug`, `cookies().get()` síncronos | **Siempre `await`**: `await params`, `await searchParams`, `await cookies()`, `await headers()`, `await draftMode()` |
| `export const dynamic`, `revalidate`, `fetchCache`, `experimental_ppr` | Con Cache Components: **`'use cache'` + `cacheLife` + `cacheTag`**; lo no cacheado es dinámico por defecto. No exportes `runtime` (no soportado con Cache Components). |
| `unstable_cache`, `unstable_cacheLife`, `unstable_cacheTag` | `'use cache'`, `cacheLife`, `cacheTag` de `next/cache` (estables) |
| `revalidateTag('x')` | `revalidateTag('x', 'max')` (requiere perfil) o **`updateTag('x')`** en Server Actions para leer tus propios cambios al instante |
| `router.refresh()` tras una acción | `refresh()` de `next/cache` dentro de la Server Action |
| `next lint` | `npx eslint` (el script `lint` ya lo hace); `next build` no lintea |
| `images.domains`, `next/legacy/image` | `images.remotePatterns`, `next/image` |
| Parallel routes sin `default.tsx` | Cada slot necesita `default.tsx` |
| Webpack por defecto | **Turbopack** por defecto (dev y build); config en `turbopack` de `next.config.ts` |
| `experimental.reactCompiler` | `reactCompiler: true` (estable, no activado aquí; requiere `babel-plugin-react-compiler`) |

Tipos de props: ejecuta `npx next typegen` y usa los helpers globales:

```tsx
export default async function Page(props: PageProps<"/products/[slug]">) {
  const { slug } = await props.params;
  const { page = "1" } = await props.searchParams;
}
// LayoutProps<"/shop">, RouteContext<"/api/products/[id]"> para Route Handlers
```

## Server vs Client Components

- **Por defecto todo es Server Component.** Datos, secretos, acceso a BD/AWS: en servidor.
- `"use client"` solo en las **hojas interactivas** (estado, efectos, eventos, APIs del navegador). No lo pongas en layouts ni páginas enteras.
- Patrón: la página (server) obtiene datos y pasa props serializables a un componente cliente pequeño. Los Server Components pueden pasarse como `children` a un Client Component.
- No importes código de servidor en el cliente: usa `import "server-only"` en módulos con secretos (`lib/db.ts`, `lib/aws/*`).
- Variables `NEXT_PUBLIC_*` acaban en el bundle del navegador: nunca secretos ahí.

## Datos y caché (Cache Components)

1. **Dinámico por defecto.** Si un componente lee datos sin cachear o APIs de request (`cookies`, `headers`, `searchParams`, `params` no prerenderizados), **envuélvelo en `<Suspense fallback>`**. Si no, el overlay muestra "blocking-route".
2. **Cachea explícitamente** lo que pueda compartirse, y empareja siempre con `cacheLife`:

```ts
// lib/data/products.ts
import "server-only";
import { cacheLife, cacheTag } from "next/cache";

export async function getProducts(category: string) {
  "use cache";
  cacheLife("hours");
  cacheTag("products", `category-${category}`);
  return db.products.findMany({ where: { category } });
}
```

3. Los argumentos y variables capturadas forman la clave de caché. **No** leas `cookies()`/`headers()` dentro de una función `'use cache'`: léelos fuera y pasa el valor como argumento.
4. `Math.random()`, `Date.now()`, `crypto.randomUUID()` en render requieren tratamiento explícito con Cache Components (ver "Random values and timestamps" en `docs/app/getting-started/caching.md`).
5. `params` dinámicos: `generateStaticParams` para prerenderizar los conocidos (p. ej. productos destacados).
6. Paraleliza peticiones independientes con `Promise.all`; evita cascadas de `await`.
7. Con `cacheComponents`, React `<Activity>` **mantiene montadas** las rutas recientes al navegar: el estado persiste y los efectos se limpian/recrean. Cuidado con diálogos o dropdowns abiertos (ver `docs/app/guides/preserving-ui-state.md`).

## Mutaciones: Server Actions + React 19

```ts
// app/cart/actions.ts
"use server";
import { updateTag } from "next/cache";
import { z } from "zod";

const AddItem = z.object({ productId: z.string(), qty: z.coerce.number().int().min(1).max(10) });

export async function addToCart(_prev: State, formData: FormData): Promise<State> {
  const user = await requireUser();                 // autenticar SIEMPRE: una action es un endpoint público
  const parsed = AddItem.safeParse(Object.fromEntries(formData));
  if (!parsed.success) return { error: "Datos no válidos" };
  await cart.add(user.id, parsed.data);
  updateTag(`cart-${user.id}`);                      // el usuario ve su cambio al instante
  return { ok: true };
}
```

```tsx
"use client";
import { useActionState, useOptimistic } from "react";
import { useFormStatus } from "react-dom";

export function AddToCart({ productId }: { productId: string }) {
  const [state, action, pending] = useActionState(addToCart, {});
  return (
    <form action={action}>
      <input type="hidden" name="productId" value={productId} />
      <input name="qty" type="number" defaultValue={1} />
      <button disabled={pending}>{pending ? "Añadiendo…" : "Añadir"}</button>
      {state.error && <p role="alert">{state.error}</p>}
    </form>
  );
}
```

- Server Actions = mutaciones desde tu UI. **Route Handlers** (`app/api/**/route.ts`) = webhooks, clientes externos, subidas, respuestas no-HTML.
- Valida (zod) y autoriza en cada action; nunca confíes en campos ocultos.
- `useOptimistic` para feedback inmediato (carrito, likes); `useFormStatus` en botones hijos del `<form>`.
- `redirect()` y `notFound()` lanzan: no los metas dentro de `try/catch` que los capture.

## React 19.2: usar y evitar

- **Usa**: `use(promise)` para leer en cliente una promesa creada en servidor (con Suspense), `ref` como prop normal (adiós `forwardRef`), `<Context>` como provider (adiós `.Provider`), `useEffectEvent` para lógica de efectos que lee el último estado sin re-suscribirse, metadatos `<title>`/`<link>` en componentes cuando no basta la Metadata API.
- **Evita**: `useEffect` para cargar datos (hazlo en servidor), `useEffect` para derivar estado (calcúlalo en render), `useMemo`/`useCallback` por defecto (solo si hay un problema medido o si no hay React Compiler y es necesario), estado global para datos del servidor.
- Keys estables (ids, nunca el índice si la lista cambia).

## Estructura y convenciones

```
app/
  layout.tsx            # html/body, fuentes (next/font), providers mínimos
  page.tsx
  loading.tsx           # Suspense del segmento
  error.tsx             # "use client"; recibe error + reset
  not-found.tsx
  (shop)/products/[slug]/page.tsx
  api/.../route.ts
components/             # UI reutilizable (ui/ primitivas, features/ por dominio)
lib/                    # data/, auth/, aws/ — server-only donde toque
proxy.ts                # solo checks rápidos (redirects, cookies de sesión); nada de fetch lento
```

- `<Link>` para navegación interna; `next/image` con `width/height` o `fill` + `sizes`; `next/font` para fuentes.
- Metadata con `export const metadata` o `generateMetadata` (props asíncronas). OG images: `params` e `id` son **promesas**.
- Accesibilidad: HTML semántico, `label` en inputs, foco visible, `alt` en imágenes.

## Checklist antes de terminar

- [ ] `await` en todas las APIs de request y en `params`/`searchParams`.
- [ ] Componentes dinámicos dentro de `<Suspense>`; cacheados con `'use cache'` + `cacheLife` (+ `cacheTag` si se invalidan).
- [ ] Mutaciones invalidan con `updateTag`/`revalidateTag(tag, perfil)`.
- [ ] `"use client"` solo donde hace falta; nada de secretos en cliente.
- [ ] Actions y Route Handlers validan input y comprueban auth.
- [ ] `npx tsc --noEmit`, `npm run lint` y `npm run build` pasan; revisa el dev overlay sin warnings.

Relacionadas: `tailwind-design-system` (estilos), `aws-cognito-auth` (auth en `proxy.ts` y actions), `aws-s3-storage` (subidas desde Route Handlers).
