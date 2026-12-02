# Visión del producto

## Problema

Las familias acumulan nombres, fechas y parentescos en la memoria, en hojas sueltas o en chats. Es difícil ver el conjunto, corregir un dato y volver a consultarlo sin una herramienta propia, simple y privada.

## Producto

Una aplicación web donde una persona autenticada construye su **árbol genealógico familiar**: personas, vínculos de parentesco y una vista del árbol más fichas editables.

## Usuarios

- **Visitante:** aún no ha iniciado sesión; solo puede entrar con Google.
- **Dueño del árbol:** usuario autenticado que crea y mantiene su único árbol (MVP).

No hay, en el MVP, colaboradores, invitados ni árboles públicos.

## Valor

- Un lugar único para el árbol de la familia del dueño.
- Relacionar personas (progenitor, cónyuge) sin duplicar hermanos como dato persistido.
- Consultar el grafo y editar fichas sin salir de la app.

## Objetivos del MVP

- Login con Google OAuth 2.0.
- Un árbol por cuenta, privado.
- Personas con datos básicos (nombre, fechas, notas).
- Vínculos `PARENT_OF` y `SPOUSE_OF`.
- Vista del árbol y alta/edición de persona.

## No-objetivos (fuera de este MVP)

- Invitaciones, roles, árboles públicos o compartidos.
- Importación o exportación GEDCOM.
- Fotos, documentos fuente o ADN.
- Varios árboles por cuenta (posible extensión posterior).
- App nativa, tiempo real o analítica avanzada.
