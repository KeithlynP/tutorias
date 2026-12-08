# Registro de pruebas

Proyecto, motor y versión: Citas de tutoría · MySQL 8.0 (MySQL Workbench 8.0 CE)
Python y dependencias: Python 3.11.9 · versiones de requirements.txt
Fecha, navegador y tamaño de pantalla: 2026-12-05 a 2026-12-07 · Chrome · 1280px y 360px (DevTools)
Responsables: Keithlyn (Persona C, T10). P4–P6 y P14 provienen de la evidencia de T6; P10 de la evidencia de T7.

## Pruebas automáticas

`python -m pytest -q` → **24 passed**. Usan SQLite en memoria con reloj fijo; no tocan la base de MySQL. Incluyen la prueba `test_cancelar_dos_veces_devuelve_404` agregada por la persona A.

## Matriz de pruebas

| ID | Datos o acciones | Esperado | Observado | Pasó o pendiente | Evidencia | Responsable |
|---|---|---|---|---|---|---|
| P1 | Ejecutar `sql/tutorias.sql` en una base nueva (`fullstack_tutorias_prueba`, copia temporal del nombre) | Exactamente 3 tablas y catálogo correcto | SHOW TABLES: personas, recursos, reservas. 2 personas, 4 tutores, 0 reservas | Pasó | Captura Workbench | Keithlyn |
| P2 | Crear reservas #5 y #6 desde la interfaz y recargar | Datos conservados | Ambas reservas siguen en la lista después de recargar | Pasó | Captura sección 3 | Keithlyn |
| P3 | Registrar `ana@example.org` y luego `ANA@EXAMPLE.ORG` | 409 y ninguna persona adicional | "Ese correo ya está registrado. Selecciona la persona existente." Solo existe Ana Prueba; el formulario conserva los datos | Pasó | Captura | Keithlyn |
| P4 | Mismo tutor y hora, otra persona | 409 y una sola reserva en ese bloque | 409 "Conflicto: la persona o el recurso ya tiene una reserva a esa hora." | Pasó | evidencia_T6_reservas.md | Keithlyn |
| P5 | Misma persona y hora, otro tutor | 409 | 409, mismo mensaje | Pasó | evidencia_T6_reservas.md | Keithlyn |
| P6 | Hora 09:30 | 400 y sin insertar | 400 "hora: selecciona un bloque entre 08:00 y 16:00." | Pasó | evidencia_T6_reservas.md | Keithlyn |
| P7 | Motivo vacío; recurso_id 999; cuerpo `{esto no es json` | 400 / 404 / 400 | 400 "motivo: escribe entre 5 y 200 caracteres."; 404 "La persona o el recurso no existe."; 400 "El cuerpo debe ser un objeto JSON válido." | Pasó | Captura consola | Keithlyn |
| P8 | Cancelar la reserva #5 (José Maldonado, 10:00) y consultar otra vez | 204; bloque libre; conteo reducido | Reserva eliminada; el resumen baja de 2 a 1; 10:00 vuelve a aparecer disponible y se reservó otra vez (#7) | Pasó | Capturas antes y después | Keithlyn |
| P9 | Dos reservas el 2026-12-08, luego cancelar una | Conteos y porcentaje exactos | Antes: 2 de 36 (5.6 %). Después: 1 de 36 (2.8 %). Coincide con el cálculo manual | Pasó | Capturas + cálculo abajo | Keithlyn |
| P10 | Tab, Enter, zoom 200 % y 360px | Controles utilizables y foco visible | Foco visible y en orden; legible a 200 %; una columna a 360px | Pasó | evidencia_T7_formulario.md | Keithlyn |
| P11 | Dos solicitudes simultáneas (`Promise.all`) al mismo tutor y hora con personas distintas | Una 201 y otra 409; una sola fila | Solicitud 2 → 201 (#9); Solicitud 1 → 409. En SQL: `COUNT(*) = 1` | Pasó (concurrente) | Captura consola + Workbench | Keithlyn |
| P12 | Detener Flask e intentar crear una reserva | Mensaje comprensible; datos conservados | "No hay conexión con Flask. Verifica el servidor e intenta de nuevo." Se conservan persona, tutor, fecha y motivo; la hora se vacía porque la app intenta recargar los horarios | Pasó (con observación) | Captura | Keithlyn |
| P13 | Motivo `<b>prueba</b> de texto` | Se ve literal; no se interpreta como HTML | Se muestra `<b>prueba</b> de texto` sin negrita | Pasó | Captura | Keithlyn |
| P14 | Crear una reserva válida después de un 409 | 201; sesión utilizable tras rollback | 201 (reserva creada después de los conflictos) | Pasó | evidencia_T6_reservas.md | Keithlyn |
| Prueba propia | Filtro de la sección 3 en "José Maldonado" con 2 reservas ese día | La lista muestra 1 fila; el resumen sigue contando 2 | Lista con solo la #5; resumen 2 de 36 (5.6 %). Sin resultados muestra "No hay reservas de José Maldonado — Física para esta fecha. Elige "Todos" para ver las demás." | Pasó | Captura | Keithlyn |

## Cálculo manual del resumen (P9)

Capacidad diaria = 4 tutores × 9 bloques = 36.

| Momento | Reservas por tutor | Total | Cálculo | Pantalla |
|---|---|---|---|---|
| Antes de cancelar | Daniel Cruz 1, José Maldonado 1, Alex Rivera 0, Samuel Torres 0 | 2 | 2 ÷ 36 × 100 = 5.6 % | 5.6 % |
| Después de cancelar #5 | Daniel Cruz 1, José Maldonado 0, Alex Rivera 0, Samuel Torres 0 | 1 | 1 ÷ 36 × 100 = 2.8 % | 2.8 % |

Esto es procesamiento de datos: el porcentaje no se guarda en ninguna tabla, se calcula con `COUNT` y `GROUP BY` sobre las reservas existentes. Los tutores sin reservas aparecen con 0.

## Defecto u observación encontrada

Cómo reproducirlo: llenar el formulario de reserva, detener Flask y pulsar "Crear reserva".
Archivo o capa implicada: `static/app.js` (interfaz).
Observación: después del fallo, la app intenta recargar los horarios; como no hay conexión, el campo de hora se vacía y hay que escogerla otra vez. Los demás campos se conservan.
Decisión: se mantiene así. Recargar los horarios evita ofrecer una hora que otra persona pudo ocupar mientras tanto.
Prueba repetida y resultado: al encender Flask otra vez y escoger la hora, la reserva #8 se creó sin volver a escribir los demás datos.

## Instalación por otro integrante

- Integrante: Arianna (ari762)
- Fecha: 07/12/2026
- Entorno: Windows 11, Python 3.13.7, MariaDB 10.4.32 (XAMPP)
- Pasos seguidos: los del README (sección Instalación), sin ayuda externa.
- Resultado: la app arrancó en http://127.0.0.1:5000; registré una persona y creé una reserva sin errores.
- Pruebas automáticas: 24 passed.
- Problemas encontrados: ninguno con los pasos del README.
