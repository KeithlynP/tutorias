# Evidencia T7 – Formulario y accesibilidad (Etapa 5)

Responsable: KeithlynP. – Persona C
Fecha: 2026-12-05
Navegador: Chrome · Motor: MySQL 8.0 · Python 3.11.9
Archivo modificado: `codigo/templates/index.html`

## Cambio de código: decisión de UX

**Problema:** el formulario de reserva usaba la palabra genérica "recurso" ("Selecciona un recurso", "La disponibilidad corresponde al recurso seleccionado"). Para un estudiante que pide tutoría, "recurso" no describe lo que está escogiendo.

**Decisión:** reemplacé esos textos por la variable de Jinja `{{ config.recurso|lower }}`. En la variante de tutorías ahora se lee:
- "Selecciona tutor o tutora"
- "Los horarios disponibles corresponden a tutor o tutora que selecciones."

**Por qué con Jinja y no escribiendo "tutor" directamente:** el texto se adapta solo según `PROYECTO` en `.env`, igual que el título y las etiquetas. El mismo código sigue sirviendo para salas y equipos.

## Comprobaciones de accesibilidad

| Prueba | Acción | Esperado | Observado | Resultado |
|---|---|---|---|---|
| Teclado | Recorrer la página con Tab | Todos los controles activos reciben foco en orden lógico, con foco visible | El foco recorre los campos de arriba hacia abajo con borde naranja visible. "Hora" y "Crear reserva" se omiten mientras están desactivados (comportamiento esperado) | Pasó |
| Zoom 200 % | Ctrl + hasta 200 % | El texto se lee completo, sin cortes ni superposición | Todo legible y sin cortes | Pasó |
| Pantalla estrecha | DevTools, modo dispositivo, ancho 360px | Secciones en una columna, todo usable | Secciones apiladas en una columna; formularios utilizables | Pasó |

## Diseño responsive

El CSS usa un breakpoint en `52rem`. En pantallas angostas las secciones se apilan en **una columna**. Desde 52rem en adelante, las secciones 1 y 2 se colocan en **dos columnas** con CSS Grid y la sección 3 ocupa todo el ancho. Los títulos usan `clamp()` para crecer o reducirse de forma fluida según el ancho de la pantalla.

## Accesibilidad que ya traía el formulario

- Cada campo tiene un `<label for="...">` visible conectado a su `id`.
- Las ayudas se conectan con `aria-describedby`.
- Los mensajes de éxito usan `role="status"` con `aria-live="polite"`, y los errores usan `role="alert"`.
- Hay un enlace "Saltar al contenido" para usuarios de teclado.
- El foco visible usa `:focus-visible` con un contorno de 3px.