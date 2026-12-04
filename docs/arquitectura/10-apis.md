# 10 · APIs

En este proyecto hay dos tipos de API:

1. **Las de la propia tienda**: cómo hablan el frontend, el núcleo y los servicios.
2. **La API externa de datos de cartas**: de dónde salen las expansiones y cartas del catálogo.

---

## Parte 1 · APIs de la tienda

### El núcleo apenas necesita una API REST

El escaparate y el admin están dentro de la misma app Next.js 16 que tiene los datos, así que no hace falta una API entre frontend y backend.

| Necesidad | Cómo se hace | ¿Es una API HTTP? |
|---|---|---|
| **Leer datos** (catálogo, ficha de carta, mis pedidos) | Los Server Components llaman directamente a las funciones públicas de cada módulo | No: llamada interna, sin HTTP |
| **Modificar datos** (añadir al carrito, pagar, dar de alta un ejemplar) | **Server Actions** | Sí, pero Next.js la crea sola. Hay que validar la entrada y comprobar el login en cada una, como en cualquier endpoint. |
| **Cosas que no son la web** | **Route Handlers** (`app/api/...`) | Sí, API REST normal |

### Route Handlers del núcleo

| Ruta | Para qué | ¿Obligatoria? |
|---|---|---|
| Health check | Que la monitorización compruebe que la app responde | Sí |
| API pública de catálogo (`/api/v1/expansiones`, `/api/v1/cartas`, `/api/v1/cartas/{id}`) | Consultar el catálogo en solo lectura, documentada con OpenAPI | No. Es un extra para el portfolio. |

### APIs internas entre servicios

Van en API Gateway con **autenticación IAM**: solo el rol del servidor del núcleo puede llamarlas, nunca el navegador.

| Servicio | Operación | Recibe | Devuelve |
|---|---|---|---|
| Pagos | Crear sesión de pago | id del pedido, líneas con precios calculados por el núcleo, moneda, email, país, tarifas de envío permitidas, caducidad | URL de Stripe Checkout e id de sesión |
| Pagos | Consultar estado de pago | id del pedido | Estado del pago |
| Imágenes | Pedir permiso de subida | A quién pertenece (tipo e id), tipo de imagen, formato | `imageId` y URL firmada de subida |

### Ruta pública de los servicios

| Servicio | Ruta | Protección |
|---|---|---|
| Pagos | Webhook de Stripe | Verificación de la firma de Stripe |

### Lo que hay que definir para cada API

- [ ] Ruta exacta y método.
- [ ] Campos de la petición y de la respuesta, con sus tipos.
- [ ] Códigos de error y su significado.
- [ ] Versionado en la ruta (`/v1/`).
- [ ] Un fichero **OpenAPI** por servicio, guardado en la carpeta del propio servicio.

---

## Parte 2 · API externa de datos de cartas

Se usa para importar expansiones y cartas al catálogo. Las opciones son:

| | **TCGdex** (tcgdex.net) | **Pokémon TCG API** (pokemontcg.io) |
|---|---|---|
| Idiomas | **Multilingüe, incluido español** | Sobre todo inglés |
| Precios de referencia | Más limitados | Sí (TCGplayer y Cardmarket) |
| Imágenes de cartas | Sí | Sí |
| Clave | No necesita (open source) | Gratuita; con clave hay límites más altos |

**Decisión:** **TCGdex como fuente principal**, porque la tienda es internacional y da los nombres en español y en inglés. Pokémon TCG API es opcional, como complemento para precios de referencia.

**Antes de depender de cualquiera de las dos**, comprobar su estado y sus límites actuales: son proyectos comunitarios y sus condiciones pueden cambiar.

### Estrategia de integración

1. **Importar, no consultar en directo.** Un importador copia expansiones y cartas a **tu** Postgres, y la web lee siempre de tu base de datos. Así no dependes de que la API externa esté disponible ni de sus límites de uso.
2. **El importador vive en el núcleo**, que es el dueño del catálogo. Se lanza de dos formas:
   - desde el admin ("importar expansión X")
   - con una tarea programada semanal que trae las expansiones nuevas
3. **Guardar el id externo** de cada expansión y carta, para actualizar sin duplicar.
4. **Capa adaptadora:** el importador traduce los datos externos a tu modelo de Expansión y Carta. Si se cambia de fuente, solo cambia el adaptador.
5. **Imágenes oficiales:** solo como imagen de referencia de la ficha y **enlazadas desde su origen**, sin copiarlas a tu S3 (por derechos). Las fotos de los ejemplares que vendes son tuyas y van por el [servicio de Imágenes](05-servicio-imagenes.md).
6. **En local primero:** el importador se desarrolla y se prueba contra el Postgres de Docker (ver [09 · Plan de construcción](09-plan-de-construccion.md)).

### Flujo de importación

```
Admin o tarea programada
        │
        ▼
Importador (núcleo) ──► TCGdex API
        │                  │
        │◄── expansiones y cartas (es / en)
        ▼
Adaptador: traduce al modelo propio
        │
        ▼
Postgres: crea o actualiza Expansión y Carta (por id externo)
```

## Skills útiles

`nextjs16-react19` (Server Actions y Route Handlers), `aws-serverless-architecture` y `aws-lambda` (APIs de los servicios).
