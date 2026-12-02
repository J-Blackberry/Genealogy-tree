# Casos de uso

## Actores

| Actor | Descripción |
|-------|-------------|
| Visitante | Usuario no autenticado. |
| Dueño del árbol | Usuario autenticado con Google; titular del único árbol de su cuenta. |
| Sistema | App Next.js, Auth.js y PostgreSQL. |
| Google | Proveedor OAuth 2.0. |

## UC-01 Login con Google

- **Actor:** Visitante
- **Precondición:** No hay sesión activa.
- **Flujo principal:**
  1. El visitante elige «Continuar con Google».
  2. Google autentica y autoriza la aplicación.
  3. El sistema identifica o crea el usuario por `googleSub`.
  4. El sistema abre sesión de servidor.
  5. Si el usuario no tiene árbol, se ofrece crear uno (UC-02); si lo tiene, se muestra el árbol (UC-07).
- **Postcondición:** Sesión autenticada ligada a un `User` interno.
- **Alternativas:** Google rechaza o el usuario cancela → permanece visitante, mensaje de error.

## UC-02 Crear árbol

- **Actor:** Dueño (recién autenticado o sin árbol)
- **Precondición:** Sesión válida; el usuario no tiene `FamilyTree`.
- **Flujo principal:** Introduce un nombre y confirma. El sistema crea el árbol con `ownerId` del usuario.
- **Postcondición:** Existe exactamente un árbol para esa cuenta; se puede añadir la primera persona.
- **Alternativas:** Ya existe árbol → no se crea otro; se redirige a UC-07.

## UC-03 Añadir persona

- **Actor:** Dueño del árbol
- **Precondición:** Sesión válida; existe su árbol.
- **Flujo principal:** Completa al menos el nombre para mostrar; opcionalmente fechas y notas. El sistema crea un `Person` en ese árbol.
- **Postcondición:** La persona pertenece al árbol del dueño.
- **Reglas:** No se puede crear persona en árbol ajeno.

## UC-04 Vincular progenitor

- **Actor:** Dueño del árbol
- **Precondición:** Al menos dos personas del mismo árbol.
- **Flujo principal:** Elige persona A (progenitor) y persona B (hijo) y confirma `PARENT_OF` (A → B).
- **Postcondición:** Existe el vínculo; hermanos futuros se derivan si comparten progenitor.
- **Alternativas / errores:**
  - Mismo árbol obligatorio.
  - Rechazar si A y B son la misma persona.
  - Rechazar si el vínculo introduciría un ciclo padre→hijo (A ancestro de B o B de A de forma inconsistente).

## UC-05 Vincular cónyuge

- **Actor:** Dueño del árbol
- **Precondición:** Al menos dos personas del mismo árbol.
- **Flujo principal:** Elige A y B y confirma `SPOUSE_OF`.
- **Postcondición:** Existe el vínculo de cónyuge (se trata como no dirigido en la UI; en datos, una fila canónica).
- **Alternativas:** Misma persona o árboles distintos → error. El MVP no modela divorcios ni historización.

## UC-06 Editar persona

- **Actor:** Dueño del árbol
- **Precondición:** Existe la persona en su árbol.
- **Flujo principal:** Abre la ficha, cambia nombre, fechas o notas, guarda.
- **Postcondición:** Los campos persistidos reflejan el último guardado.
- **Reglas:** Nombre para mostrar no vacío.

## UC-07 Ver árbol

- **Actor:** Dueño del árbol
- **Precondición:** Sesión válida y árbol propio (puede estar vacío).
- **Flujo principal:** El sistema carga personas y vínculos del árbol del dueño y muestra la proyección visual. El dueño puede abrir una ficha (UC-06) o iniciar UC-03/04/05.
- **Postcondición:** Solo se muestran datos de su árbol.
- **Alternativas:** Sin árbol → UC-02. Sesión ausente → UC-01.

## UC-08 Cerrar sesión

- **Actor:** Dueño del árbol
- **Precondición:** Sesión activa.
- **Flujo principal:** Elige cerrar sesión; el sistema invalida la sesión.
- **Postcondición:** El actor es visitante; no hay acceso a datos del árbol hasta un nuevo UC-01.
