# Bitácora del equipo

Proyecto elegido: C - Citas de tutoría (script `codigo/sql/tutorias.sql`)
Integrantes y letras A B C: Arianna (A, ari762) · Aleny (B, bonillaylen-7) · Keithlyn (C, KeithlynP)
Acuerdos de comunicación y revisión: nos comunicamos por WhatsApp. Cada tarea va en su propia rama y entra a `main` solo por pull request con la aprobación de otra integrante. Rotación de revisión: Arianna revisa a Aleny, Aleny revisa a Keithlyn y Keithlyn revisa a Arianna. Quien abre el PR es quien hace el merge. Para no editar el mismo archivo a la vez, avisamos antes de tocar `index.html` o `app.js`.

| Tarea | Responsable | Revisor | Esfuerzo previsto | Evidencia o archivo | Estado |
|---|---|---|---|---|---|
| T1 Requisitos y boceto | Arianna | Keithlyn | 3 | Flujo funcional (diapositiva 2) | Terminado |
| T2 Modelo y SQL | Aleny | Arianna | 3 | PR #2 (cuarto tutor en `tutorias.sql`), PR #4 (`diagrama_datos.png`) | Terminado |
| T3 Configuración y conexión | Keithlyn | Aleny | 3 | PR #1 (`.env.example`) | Terminado |
| T4 Captura de personas | Arianna | Keithlyn | 3 | Código base, comprobado al registrar personas en la instalación | Terminado |
| T5 Disponibilidad | Aleny | — | 3 | Código base del curso, comprobado en P4–P6 | Terminado |
| T6 Crear reservas | Keithlyn | Aleny | 3 | PR #3, `evidencia_T6_reservas.md` | Terminado |
| T7 Formulario y accesibilidad | Keithlyn | Aleny | 3 | PR #5, `evidencia_T7_formulario.md` | Terminado |
| T8 Integración AJAX | Aleny | Arianna | 3 | PR #2 (filtro por tutor con `fetch`) | Terminado |
| T9 Listado y cancelación | Arianna | Keithlyn | 3 | PR #6 (mensajes de cancelación y prueba de doble cancelación) | Terminado |
| T10 Resumen y pruebas | Keithlyn | Aleny | 3 | PR #7, `pruebas.md` | Terminado |
| T11 Instalación y PowerPoint | Aleny | Arianna | 3 | PR #8 (`documentacion/README.md`), diapositivas 04, 05 y 06 | Terminado |
| T12 Guion y edición de video | Arianna | Keithlyn | 3 | Video (en edición) | En curso |

## Cierre de cada encuentro

Fecha: 2026-12-04
Terminado y comprobación que pasó: elegimos la variante C (tutorías) y repartimos las letras A, B y C. Keithlyn creó el repositorio y las demás lo clonamos con GitHub Desktop. Cada una ejecutó la app base en su computadora.
Bloqueo y mensaje observado: ninguno importante; esperamos a que todas pudieran conectarse.
Cambio acordado en la distribución: ninguno.
Archivo y siguiente acción para retomar: `codigo/sql/tutorias.sql` (cuarto tutor) y `.env.example`.

Fecha: 2026-12-05
Terminado y comprobación que pasó: se unieron los PR #1 (configuración), #3 (crear reservas), #2 (cuarto tutor y filtro) y #4 (diagrama). La app corre con 4 tutores y el filtro funciona.
Bloqueo y mensaje observado: en la computadora de Aleny, XAMPP no dejaba entrar a MariaDB porque las tablas de privilegios estaban dañadas (error de Aria). Se reparó con `REPAIR TABLE` después de hacer una copia.
Cambio acordado en la distribución: Keithlyn esperó a que se uniera el PR #2 antes de tocar `index.html`, para evitar conflictos.
Archivo y siguiente acción para retomar: `templates/index.html` (T7) y `static/app.js` (cancelación).

Fecha: 2026-12-06
Terminado y comprobación que pasó: se unió el PR #5 (formulario y accesibilidad) con su evidencia de teclado, zoom 200 % y 360px. Aleny preparó el borrador del README.
Bloqueo y mensaje observado: ninguno.
Cambio acordado en la distribución: el README se sube cuando Arianna y Keithlyn terminen su código.
Archivo y siguiente acción para retomar: `static/app.js` (PR de Arianna) y `pruebas.md`.

Fecha: 2026-12-07
Terminado y comprobación que pasó: se unieron el PR #6 (cancelación) y el PR #8 (README). Keithlyn abrió el PR #7 con la matriz P1–P14. Arianna siguió la instalación del README desde cero y le funcionó (24 passed). Preparamos las diapositivas en Canva.
Bloqueo y mensaje observado: ninguno.
Cambio acordado en la distribución: Arianna registró la "instalación por otro integrante" directamente en la rama del PR #7.
Archivo y siguiente acción para retomar: `Ficha_entrega.md`, etiqueta `v1.0-entrega`, video y ZIP.

## Evidencia individual

Nombre: Aleny (Persona B)
Código que implementé y decisión que tomé: agregué el cuarto tutor (José Maldonado, Física) en `tutorias.sql` y ajusté los nombres y materias de los demás. También hice el filtro por tutor en la sección 3 (`index.html` y `app.js`). Decidí que el filtro solo cambie la lista y no el resumen, para que el porcentaje del día siempre cuente a todos los tutores. Cuando no hay reservas del tutor filtrado, el mensaje lo dice y sugiere elegir "Todos".
Contribución que revisé y observación realizada: revisé y aprobé los PR de Keithlyn (#1, #3, #5 y #7). En el #7 dejé un comentario en la línea 30 porque el mensaje del filtro estaba incompleto, y propuse una prueba que podría hacerlo fallar: filtrar por José Maldonado, cancelar su única reserva y comprobar el mensaje y que el resumen baje de 2 a 1.
Conexión que puedo explicar entre dos capas: al cambiar el filtro, `app.js` llama con `fetch` a `GET /api/reservas?fecha=...&recurso_id=...`. Flask valida los parámetros y SQLAlchemy filtra con `WHERE recurso_id = ...`. La respuesta JSON se convierte en la lista. El resumen usa otra ruta (`/api/resumen`) sin el filtro.
Prueba que diseñé o ejecuté y resultado: hice la prueba de concurrencia con dos pestañas: la misma hora con Daniel Cruz para dos personas distintas. La primera dio 201 y la segunda 409 (`UNIQUE(recurso_id, inicio)`), y el formulario conservó los datos. Las capturas están en las diapositivas 05 y 06.

Nombre: Arianna (Persona A)
Código que implementé y decisión que tomé: Cambié app.js para que el botón, la confirmación y el mensaje final de cancelar muestren persona, tutor, fecha y hora de la reserva. Decisión: usar los datos que ya llegan de GET /api/reservas, sin tocar el servidor ni la base de datos.
Contribución que revisé y observación realizada: Revisé el #2 , #4 y #8 En el PR #2 de Aleny (cuarto tutor y filtro por tutor). Lo probé en mi computadora y lo aprobé, el filtro muestra solo las reservas del tutor elegido y el resumen sigue en 2/36 (5.6 %). 
Conexión que puedo explicar entre dos capas: Los datos de cada reserva (r.recurso, r.persona, r.inicio) salen de la base de datos, pasan por Flask en GET /api/reservas y JavaScript los muestra en el botón y en el cuadro de confirmación.
Prueba que diseñé o ejecuté y resultado: test_cancelar_dos_veces_devuelve_404 en tests/test_app.py: la primera cancelación devuelve 204 y la segunda 404. Resultado: 24 passed.

Nombre: Keithlyn (Persona C)
Código que implementé y decisión que tomé: configuré `.env.example` y el usuario `fullstack_app` (T3), y en `index.html` cambié el texto "recurso" por `{{ config.recurso|lower }}` (T7). Decidí usar la variable de Jinja para que el texto se adapte solo y funcione también con salas y equipos.
Contribución que revisé y observación realizada: revisé y aprobé el PR #6 de Arianna. Comprobé que los mensajes nuevos usan `textContent` y no `innerHTML`, y le sugerí añadir "#" y la persona en el botón y el mensaje final; lo corrigió.
Conexión que puedo explicar entre dos capas: `app.js` envía un `fetch` POST a `/api/reservas`, Flask valida y SQLAlchemy hace el INSERT. Si `UNIQUE` rechaza un duplicado, Flask hace rollback, responde 409 y `app.js` muestra el mensaje sin recargar.
Prueba que diseñé o ejecuté y resultado: P11 de concurrencia con `Promise.all` (dos solicitudes al mismo tiempo, mismo tutor y hora): una dio 201, la otra 409, y en MySQL `COUNT(*) = 1`.
