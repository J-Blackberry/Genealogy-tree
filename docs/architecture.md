# Arquitectura

## Estilo

Aplicación web **full-stack en un solo deploy**: Next.js (App Router) sirve UI y API. No hay microservicios ni API pública versionada en el MVP.

## Stack propuesto

| Capa | Elección |
|------|----------|
| UI + API | Next.js (App Router) |
| Auth | Auth.js (NextAuth) + Google OAuth 2.0 |
| Datos | PostgreSQL + Prisma |
| Hosting (fase posterior) | Vercel + Postgres gestionado |

## Diagrama lógico

```mermaid
flowchart LR
  Browser --> NextApp
  NextApp --> AuthJs
  AuthJs --> GoogleOAuth
  NextApp --> Prisma
  Prisma --> Postgres
```

## Capas

1. **UI (App Router):** páginas de login, onboarding de árbol, vista del árbol, ficha de persona. Rutas de árbol protegidas (sin sesión → login).
2. **Auth.js:** flujo OAuth con Google; sesión de servidor (cookie httpOnly). El `User` de dominio se sincroniza por `googleSub`.
3. **Route Handlers / Server Actions:** operaciones de árbol, persona y vínculo. Cada una carga sesión y aplica autorización.
4. **Prisma:** mapeo del modelo de dominio a PostgreSQL. Validación de invariantes (mismo árbol, no auto-vínculo, ciclo `PARENT_OF`) en la capa de aplicación antes de persistir.

## Autenticación

- Proveedor: Google OAuth 2.0 (authorization code).
- Sesión: servidor; el navegador no guarda access tokens de Google para llamar a nuestra API.
- Identidad estable: `googleSub`, no el email (el email puede cambiar).

## Autorización

Regla única del MVP:

`tree.ownerId === session.user.id`

Toda query y mutación de `FamilyTree`, `Person` o `Relationship` filtra o comprueba el dueño. No hay IDs de árbol en URLs públicas sin esa comprobación.

## Datos

- PostgreSQL almacena el grafo como tablas (`Person`, `Relationship`).
- La visualización es una **proyección** en el cliente a partir de un payload `{ people, relationships }`.
- No se usa base de datos de grafos en el MVP.

## API

Solo **API interna** (Route Handlers del mismo origen). CORS abierto y clientes terceros quedan fuera de alcance.

## Despliegue lógico (cuando exista código)

- App Next.js en un hosting Node/serverless.
- Postgres aparte (managed).
- Variables: `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `AUTH_SECRET`, `DATABASE_URL`.
- Esta fase de diseño **no** crea el proyecto de Google Cloud ni el schema Prisma.

## Metodología

Se deben aplicar los principios S.O.L.I.D de arquitectura para el desarrollo de la solución.

## Estructura de código prevista (fase 2)

Indicativa; no se genera ahora:

```
src/app/          # rutas UI y handlers
src/auth/         # Auth.js
src/domain/       # reglas e invariantes
src/db/           # Prisma client
```
