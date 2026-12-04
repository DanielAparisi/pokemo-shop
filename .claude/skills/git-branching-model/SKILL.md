---
name: git-branching-model
description: >-
  Modelo de ramas de git de pokemo-shop: ramas main y develop, ramas de trabajo (feature, fix,
  hotfix, infra, docs, chore), nombres, mensajes de commit (Conventional Commits con scopes del
  proyecto), pull requests, estrategia de merge, versiones y relación con los entornos dev/prod.
  Úsala SIEMPRE antes de crear una rama, hacer commit, abrir una PR, fusionar, etiquetar una
  versión o cuando el usuario pregunte "en qué rama", "cómo llamo la rama", "cómo hago el commit"
  o "cómo publico una versión".
---

# Modelo de ramas de pokemo-shop

Modelo **Git Flow simplificado** (sin ramas `release/*`): dos ramas permanentes que coinciden con los entornos, y ramas de trabajo cortas.

```
main      ●───────────────────●──────────────●───────────►  prod  (demo pública)
           \                 /  v0.2.0      / v0.2.1
develop     ●──●─────●──────●──────────●───●─────────────►  dev   (AWS dev)
                \   / \    /            \ /
feature/...      ●─●   ●──●   hotfix/... ●  (sale de main, vuelve a main y develop)
```

## Ramas permanentes

| Rama | Qué contiene | Entorno | Quién escribe en ella |
|---|---|---|---|
| `main` | Lo que está publicado. Cada merge es una versión etiquetada. | `prod` (demo del portfolio) | **Solo** merges desde `develop` o `hotfix/*` |
| `develop` | Integración: lo terminado que aún no se ha publicado | AWS `dev` | **Solo** merges de ramas de trabajo |

**Nunca se hace commit directo en `main` ni en `develop`.** Ninguna de las dos admite `push --force`.

## Ramas de trabajo

| Prefijo | Para qué | Sale de | Vuelve a |
|---|---|---|---|
| `feature/` | Funcionalidad nueva | `develop` | `develop` |
| `fix/` | Error encontrado en `develop` | `develop` | `develop` |
| `hotfix/` | Error urgente en `main` (producción) | `main` | `main` **y** `develop` |
| `infra/` | CDK, AWS, CI/CD | `develop` | `develop` |
| `docs/` | Solo documentación | `develop` | `develop` |
| `chore/` | Dependencias, configuración, limpieza, refactor sin cambio de funcionalidad | `develop` | `develop` |

### Nombre de la rama

`<prefijo>/<scope>-<descripcion-corta>` en minúsculas, kebab-case, sin tildes ni ñ.

| Scope | Parte del sistema |
|---|---|
| `core` | Núcleo Next.js (si conviene, más concreto: `catalog`, `inventory`, `cart`, `orders`, `shipping`, `users`) |
| `payments` | Servicio de Pagos |
| `images` | Servicio de Imágenes |
| `notifications` | Servicio de Notificaciones |
| `events` | Contratos de eventos (`packages/events`) |
| `infra` | Stacks compartidos de CDK |
| `docs` | Documentación |

Ejemplos: `feature/catalog-tcgdex-import`, `feature/payments-stripe-webhook`, `fix/cart-reservation-expiry`, `hotfix/payments-signature-check`, `infra/shared-event-bus`, `docs/arquitectura-apis`, `chore/deps-next-16-6`.

### Reglas de las ramas de trabajo

- **Cortas**: una rama = una cosa. Idealmente menos de 3 días de trabajo. Si crece, se parte en varias.
- **Al día**: antes de abrir la PR, `rebase` sobre `develop` actualizado (ver skill `git-terminal`).
- **Una rama solo la toca su autor**: es la única situación donde se permite `push --force-with-lease`.
- **Se borra** en local y en remoto al fusionarse.

## Commits: Conventional Commits

```
<tipo>(<scope>): <descripción en imperativo, minúscula, sin punto final>

[cuerpo opcional: el porqué, no el qué]

[pie opcional: BREAKING CHANGE: ..., Refs #12]
```

| Tipo | Cuándo |
|---|---|
| `feat` | Funcionalidad nueva |
| `fix` | Corrección de error |
| `docs` | Documentación |
| `refactor` | Cambio de código sin cambiar comportamiento |
| `test` | Tests |
| `chore` | Dependencias, configuración, tareas varias |
| `build` / `ci` | Empaquetado, pipelines |
| `perf` | Rendimiento |

Ejemplos:
- `feat(catalog): importar expansiones desde TCGdex`
- `fix(cart): liberar reservas caducadas tras 30 minutos`
- `feat(events)!: añadir version 2 de PagoConfirmado` (el `!` marca cambio incompatible)
- `docs(arquitectura): añadir plan local primero`

Reglas:
- Los scopes son los mismos que los de las ramas.
- Commits pequeños y que compilen. Nada de "wip", "cambios" o "arreglos" en lo que se fusiona: limpiarlo antes de la PR.
- Nunca commitear secretos (`.env`, claves de Stripe o AWS).

## Pull requests

- Toda rama de trabajo entra por **PR**, aunque trabajes solo: es tu registro de cambios y lo que se ve en el portfolio.
- **Título de la PR** = mensaje de commit convencional (será el commit final al hacer squash).
- **Descripción**: qué cambia, por qué, cómo se ha probado, y capturas si toca UI.
- **Antes de fusionar**: lint, tipos y build pasan, y la rama está al día con su destino.

## Estrategia de merge

| Desde → hacia | Tipo de merge | Por qué |
|---|---|---|
| `feature/*`, `fix/*`, `infra/*`, `docs/*`, `chore/*` → `develop` | **Squash merge** | Un commit limpio por cambio en `develop` |
| `develop` → `main` | **Merge commit** (`--no-ff`) + **etiqueta de versión** | Cada publicación queda marcada en el historial |
| `hotfix/*` → `main` | **Merge commit** + etiqueta de parche | |
| `main` → `develop` (tras un hotfix) | **Merge commit** | Para que `develop` no pierda el arreglo |

## Versiones (SemVer)

`vMAYOR.MENOR.PARCHE` en etiquetas anotadas sobre `main`.

- Mientras el proyecto se construye: `v0.x.y`. **Cada fase terminada del plan** (`docs/arquitectura/09-plan-de-construccion.md`) es una versión menor: fase 2 → `v0.2.0`, fase 3 → `v0.3.0`, etc.
- Un hotfix sube el parche: `v0.3.0` → `v0.3.1`.
- `v1.0.0` = demo pública completa (fase 10).

## Protección de ramas en GitHub (recomendado)

En `main` y `develop`:
- Exigir PR para fusionar (sin push directo).
- Exigir que pasen los checks de CI (cuando existan).
- Bloquear el force push y el borrado de la rama.
- En `develop`, permitir solo squash; en `main`, solo merge commit.

## Flujo resumido

1. `develop` actualizado → crear `feature/<scope>-<algo>`.
2. Commits convencionales pequeños.
3. `rebase` sobre `develop`, push, abrir PR hacia `develop`.
4. Squash merge, borrar la rama.
5. Al cerrar una fase: PR `develop` → `main`, merge commit, etiqueta `v0.N.0`.
6. Error en producción: `hotfix/*` desde `main` → PR a `main` → etiqueta de parche → fusionar `main` en `develop`.

Los comandos concretos de cada paso están en la skill `git-terminal`.
