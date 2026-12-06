# Evidencia T6 – Crear reservas (Etapa 4)

Responsable: KeithlynP. – Persona C
Fecha de prueba: 2026-12-05
Motor: MySQL 8.0 · Python 3.11.9 · Chrome
Ruta probada: `POST /api/reservas`
Método: solicitudes `fetch` desde la consola del navegador (Chrome DevTools)

## Solicitudes enviadas

| # | Caso | Datos enviados | Esperado | Observado | Resultado |
|---|---|---|---|---|---|
| 1 | Reserva válida | persona 1, tutor 1, 2026-12-06 09:00 | 201 | 201, reserva id 1 | Pasó |
| 2 | Mismo tutor y hora, otra persona | persona 2, tutor 1, 2026-12-06 09:00 | 409 | 409 "Conflicto: la persona o el recurso ya tiene una reserva a esa hora." | Pasó |
| 3 | Misma persona y hora, otro tutor | persona 1, tutor 2, 2026-12-06 09:00 | 409 | 409, mismo mensaje | Pasó |
| 4 | Hora no exacta | persona 2, tutor 2, 2026-12-06 09:30 | 400 | 400 "hora: selecciona un bloque entre 08:00 y 16:00." | Pasó |
| 5 | Reserva válida después de un conflicto | persona 2, tutor 2, 2026-12-06 10:00 | 201 | 201, reserva id 4 | Pasó |

## Observaciones

- Los conflictos (casos 2 y 3) los detectan las restricciones `UNIQUE(recurso_id, inicio)` y `UNIQUE(persona_id, inicio)` de la tabla `reservas`. Flask captura el `IntegrityError` y responde 409.
- El caso 5 demuestra que `db.session.rollback()` deja la sesión utilizable después de un conflicto.
- La reserva del caso 5 recibió `id 4` y no `id 2`: MySQL consume un valor de `AUTO_INCREMENT` en cada intento de INSERT, aunque la restricción lo rechace. Esto confirma que el rechazo ocurrió en la base de datos.
- El caso 4 lo rechaza la validación de Flask antes de llegar a la base de datos.

## FK vs. validación de formato

- La **validación de formato** (por ejemplo, la hora `09:30` o una fecha mal escrita) revisa que el dato tenga la forma correcta. Ocurre en Flask, antes de tocar la base.
- La **clave foránea (FK)** revisa que el dato exista: que `persona_id` y `recurso_id` correspondan a filas reales en `personas` y `recursos`. Un número puede tener el formato correcto y aun así no existir.
