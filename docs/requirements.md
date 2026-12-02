# Requisitos del MVP

Identificadores: **RF** funcionales, **RNF** no funcionales. Prioridad: debe el MVP.

## Funcionales

| ID | Requisito |
|----|-----------|
| RF-01 | El visitante puede iniciar sesión únicamente con Google OAuth 2.0. |
| RF-02 | El sistema crea o reutiliza el usuario interno a partir del `sub` de Google. |
| RF-03 | Un usuario autenticado puede crear su árbol familiar (nombre) si aún no tiene uno. |
| RF-04 | Un usuario tiene como máximo un árbol en el MVP. |
| RF-05 | El dueño puede añadir personas a su árbol (nombre para mostrar obligatorio). |
| RF-06 | El dueño puede editar datos básicos de una persona: nombre, fecha de nacimiento, fecha de defunción, notas. |
| RF-07 | El dueño puede vincular dos personas del mismo árbol como progenitor → hijo (`PARENT_OF`). |
| RF-08 | El dueño puede vincular dos personas del mismo árbol como cónyuges (`SPOUSE_OF`). |
| RF-09 | El dueño puede ver el árbol (personas y vínculos) en una vista de grafo o jerárquica. |
| RF-10 | El dueño puede abrir la ficha de una persona desde la vista. |
| RF-11 | El dueño puede cerrar sesión. |
| RF-12 | Un usuario no autenticado no accede a árbol, personas ni vínculos. |
| RF-13 | Un usuario no accede al árbol de otro usuario. |
| RF-14 | Los hermanos no se guardan como vínculo; se infieren por progenitores compartidos. |

## No funcionales

| ID | Requisito |
|----|-----------|
| RNF-01 | Autenticación: sesión en el servidor (Auth.js); no tokens de API pública en el cliente. |
| RNF-02 | Autorización: toda lectura/escritura de árbol comprueba `tree.ownerId === session.user.id`. |
| RNF-03 | Los secretos de Google y la base de datos no se versionan (variables de entorno). |
| RNF-04 | Persistencia relacional (PostgreSQL); el grafo es un modelo sobre tablas, no una base de grafos. |
| RNF-05 | Un solo despliegue full-stack (Next.js); sin microservicios en el MVP. |
| RNF-06 | Idioma de la UI: español (alineado con el producto). |
| RNF-07 | Disponibilidad y escala: uso personal / pocas cuentas; no hay SLO formal en esta fase. |

## Fuera de requisitos (explícito)

Compartir árbol, GEDCOM, media, ADN, multi-árbol y clientes nativos no tienen RF en este documento.
