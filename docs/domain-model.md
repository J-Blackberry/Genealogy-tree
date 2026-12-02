# Modelo de dominio

## Entidades

### User

Usuario interno creado en el primer login con Google.

- `id`
- `googleSub` (único; subject de Google)
- `email`
- `name` (opcional, desde el perfil de Google)
- `createdAt`

### FamilyTree

Árbol familiar. En el MVP, **uno por usuario**.

- `id`
- `name`
- `ownerId` → `User`
- `createdAt`

### Person

Nodo del árbol. No es necesariamente un usuario de la app.

- `id`
- `treeId` → `FamilyTree`
- `displayName` (obligatorio)
- `birthDate` (opcional)
- `deathDate` (opcional)
- `notes` (opcional)
- `createdAt` / `updatedAt`

### Relationship

Arista entre dos personas del **mismo** árbol.

- `id`
- `treeId` → `FamilyTree`
- `fromPersonId` → `Person`
- `toPersonId` → `Person`
- `type`: `PARENT_OF` | `SPOUSE_OF`

Semántica:

- `PARENT_OF`: `from` es progenitor de `to`.
- `SPOUSE_OF`: cónyuges. Persistir una sola fila (p. ej. `fromPersonId < toPersonId` por id) para no duplicar el par.

Los **hermanos no se persisten**. Se calculan: personas que comparten al menos un progenitor (`PARENT_OF` hacia ellas).

## Relaciones (visión ER)

```mermaid
erDiagram
  User ||--|| FamilyTree : owns
  FamilyTree ||--o{ Person : contains
  FamilyTree ||--o{ Relationship : contains
  Person ||--o{ Relationship : from
  Person ||--o{ Relationship : to
  User {
    string id
    string googleSub
    string email
  }
  FamilyTree {
    string id
    string name
  }
  Person {
    string id
    string displayName
    date birthDate
    date deathDate
  }
  Relationship {
    string type
  }
```

## Invariantes

1. Un `User` tiene 0 o 1 `FamilyTree` en el MVP.
2. Toda `Person` y `Relationship` pertenece a un único árbol.
3. `fromPersonId` y `toPersonId` son personas de ese mismo `treeId`.
4. `fromPersonId ≠ toPersonId`.
5. El grafo de `PARENT_OF` es **acíclico** (nadie es ancestro de sí mismo).
6. Autorización de dominio: solo el `ownerId` del árbol lee o muta sus personas y vínculos.
7. Hermanos = derivado; no hay `type` sibling.

## Proyección para la UI

La vista del árbol no es una entidad: se arma en lectura (personas + aristas) y se dibuja en el cliente. El servidor no guarda layout (posiciones x/y) en el MVP.
