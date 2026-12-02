# Decisiones de arquitectura (ADR)

Formato breve: contexto, decisión, consecuencias. Las decisiones se pueden revertir cuando cambie el alcance.

## ADR-001: Next.js + PostgreSQL + Auth.js

**Contexto:** Hace falta una app web con login Google, CRUD de un grafo pequeño y un solo desarrollador al inicio.

**Decisión:** Next.js (App Router) para UI y API, Auth.js con Google OAuth 2.0, PostgreSQL con Prisma. Un deploy. Hosting previsto: Vercel + Postgres gestionado.

**Consecuencias:** Menos piezas que un backend separado. El modelo genealógico cabe en tablas. No hay DB de grafos ni BFF extra. El acoplamiento UI/API es aceptable en el MVP.

## ADR-002: Grafo relacional, no base de grafos

**Contexto:** El dominio es un grafo (personas y vínculos), pero el volumen por usuario es bajo.

**Decisión:** Persistir `Person` y `Relationship` en PostgreSQL. Recorridos (ancestros, ciclos, hermanos derivados) en la aplicación.

**Consecuencias:** Operaciones familiares con SQL/Prisma. Consultas profundas de genealogía a gran escala no están optimizadas; se revisaría si el producto crece.

## ADR-003: Un árbol privado por cuenta

**Contexto:** Compartir, roles e invitaciones complican autorización y privacidad.

**Decisión:** El MVP es un árbol por `User`, visible solo al dueño. Sin árboles públicos ni colaboradores.

**Consecuencias:** Autorización reducida a `ownerId === session.user.id`. Multi-árbol y sharing quedan como extensión (habría que relajar RF-04 y el modelo `User ||--|| FamilyTree`).

## ADR-004: Sin GEDCOM en el MVP

**Contexto:** GEDCOM es el intercambio habitual entre programas de genealogía, pero exige un parser, mapeo rico y casos límite.

**Decisión:** Alta y edición manual de personas y vínculos. Ni import ni export GEDCOM.

**Consecuencias:** Más rápido de construir y de validar el modelo propio. Usuarios con árboles en otro software no migran aún.

## ADR-005: Hermanos derivados; solo PARENT_OF y SPOUSE_OF

**Contexto:** Modelar hermano, tío, etc. como aristas duplica información y genera inconsistencias.

**Decisión:** Persistir solo `PARENT_OF` y `SPOUSE_OF`. Hermanos y otros parentescos se calculan.

**Consecuencias:** Menos datos que mantener. La UI de «añadir hermano» (si aparece después) debe crear o reutilizar progenitor, no una fila sibling.

## ADR-006: Identidad Google por `sub`, sesión de servidor

**Contexto:** OAuth puede devolver email cambiante; una API pública ampliaría la superficie de ataque.

**Decisión:** Clave de usuario = `googleSub`. Sesión de servidor (cookie). Sin API pública para terceros.

**Consecuencias:** Login limitado a Google (no email/password local). Integraciones externas no existen hasta un ADR nuevo.
