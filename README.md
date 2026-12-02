# Árbol genealógico (MVP)

Aplicación web para construir y visualizar un árbol genealógico familiar. El acceso al producto autenticado es con **Google OAuth 2.0**.

Esta fase es **solo diseño**. No hay código de aplicación (Next.js, Prisma, pantallas) hasta que se revisen y cierren los documentos de `docs/`.

## Documentos

| Documento | Contenido |
|-----------|-----------|
| [docs/vision.md](docs/vision.md) | Problema, usuarios, valor, no-objetivos |
| [docs/requirements.md](docs/requirements.md) | Requisitos funcionales y no funcionales del MVP |
| [docs/use-cases.md](docs/use-cases.md) | Actores y casos de uso (UC-01 a UC-08) |
| [docs/domain-model.md](docs/domain-model.md) | Entidades, relaciones, invariantes |
| [docs/architecture.md](docs/architecture.md) | Capas, auth, datos, despliegue lógico |
| [docs/decisions.md](docs/decisions.md) | Decisiones de arquitectura (ADR) |

## Alcance en una frase

Un usuario entra con Google, tiene **un árbol privado**, añade personas y vínculos padre/hijo y cónyuge, y ve el árbol más la ficha de cada persona.

## Siguiente fase (después de revisar docs)

Scaffold de Next.js, Auth.js + Google, PostgreSQL + Prisma, y las rutas protegidas del árbol.
