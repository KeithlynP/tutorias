# Citas de tutoría · Proyecto final COMP2053

Aplicación web para registrar citas de tutoría de una hora. Una persona operadora registra a los estudiantes, consulta qué horas tiene libres cada tutor, crea la cita y puede cancelarla. También ve un resumen del día con cuántas citas hay por tutor y qué porcentaje de los bloques está ocupado.

Es un prototipo educativo y local, hecho con datos ficticios para el curso COMP2053 Fullstack Development. No es un sistema real de estudiantes.

## Equipo

| Integrante | Usuario de GitHub | Rol | Tareas principales |
|---|---|---|---|
| Arianna | ari762 | Persona A | Flujo y boceto, textos del formulario, listado y cancelación, video |
| Aleny | bonillaylen-7 | Persona B | Cuarto tutor y SQL, diagrama de datos, filtro por tutor, README y diapositivas del modelo y la API |
| Keithlyn | KeithlynP | Persona C | Configuración (.env.example), crear reservas, formulario y accesibilidad, registro de pruebas |

Rotación de revisión de pull requests: Arianna revisa a Aleny, Aleny revisa a Keithlyn y Keithlyn revisa a Arianna.

## Proyecto elegido

Elegimos la variante **C - Citas de tutoría**. Cada fila de `recursos` es un tutor o tutora, y el campo `categoria` guarda la materia que atiende. Cada tutor aparece una sola vez y atiende una sola materia.

| Tutor o tutora | Materia |
|---|---|
| Alex Rivera | Computación Móvil |
| Samuel Torres | Bases de datos |
| Daniel Cruz | Matemáticas |
| José Maldonado | Física *(cuarto recurso agregado por el equipo)* |

Con 4 tutores y 9 bloques por día, la capacidad diaria es de 36 citas.

## Tecnologías

- **Python + Flask:** expone la API, valida los datos y genera la página inicial con Jinja.
- **SQLAlchemy:** conecta las clases de Python con las tablas.
- **MySQL o MariaDB:** guarda los datos.
- **HTML, CSS y JavaScript (`fetch`):** formularios y actualización de la página sin recargar (AJAX).
- **pytest:** pruebas automáticas.

## Modelo de datos

La base tiene exactamente tres tablas: `personas`, `recursos` y `reservas`.

![Diagrama de las tres tablas](diagrama_datos.png)

- Una persona puede tener muchas reservas, y un tutor también (relaciones 1 a N).
- `reservas.persona_id` y `reservas.recurso_id` son claves foráneas.
- `UNIQUE (recurso_id, inicio)`: un tutor no puede tener dos citas a la misma hora.
- `UNIQUE (persona_id, inicio)`: un estudiante no puede tener dos citas a la misma hora, aunque elija otro tutor.
- El correo de cada persona es único.

El script de instalación es [`codigo/sql/tutorias.sql`](../codigo/sql/tutorias.sql). Los scripts `salas.sql` y `equipos.sql` se quedan como referencia del curso, pero **no se usan** en nuestro proyecto.

## Requisitos

- Python 3.11 o posterior
- MySQL 8.4 o MariaDB 10.11 o posterior
- Git y un navegador moderno

Versiones con las que lo probamos:

| Integrante | Base de datos | Python |
|---|---|---|
| Keithlyn | MySQL 8.0 | 3.11.9 |
| Aleny | MariaDB 10.4 (XAMPP) | 3.13 |

Las dependencias de Python están en [`codigo/requirements.txt`](../codigo/requirements.txt). No las modificamos.

## Instalación

Los pasos completos están en [instrucciones/02-INSTALACION.md](../instrucciones/02-INSTALACION.md). Este es el resumen para nuestra variante.

**1. Clonar el repositorio y entrar a la carpeta del código**

```
git clone https://github.com/KeithlynP/tutorias.git
cd tutorias/codigo
```

**2. Crear el entorno de Python e instalar las dependencias**

En Windows (PowerShell):

```
py -m venv .venv
.venv\Scripts\python.exe -m pip install -r requirements.txt
```

En macOS o Linux:

```
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

**3. Crear la base de datos**

Con una cuenta administradora (por ejemplo `mysql -u root -p`), desde la carpeta `codigo`:

```
SOURCE sql/tutorias.sql;
```

Esto crea la base `fullstack_tutorias` con las 3 tablas, 2 personas de ejemplo y los 4 tutores. Solo se ejecuta una vez: si la base ya existe, no lo repitas.

**4. Crear el usuario de la aplicación**

Copia `sql/usuario_app.sql` como `sql/usuario_app.local.sql`, cambia la contraseña y el nombre de la base en el `GRANT`, y ejecuta esa copia con la cuenta administradora. Git ignora los archivos `*.local.sql`, así que la clave no se sube. La aplicación solo necesita `SELECT`, `INSERT` y `DELETE`.

**5. Configurar el `.env`**

Copia `.env.example` como `.env` dentro de `codigo/` y escribe tu contraseña local:

```
PROYECTO=tutorias
DB_HOST=127.0.0.1
DB_PORT=3306
DB_NAME=fullstack_tutorias
DB_USER=fullstack_app
DB_PASSWORD=tu_clave_local
```

El `.env` se queda solo en tu computadora y nunca se sube a GitHub.

**6. Ejecutar la aplicación**

```
.venv\Scripts\python.exe -m flask --app app:create_app run
```

(En macOS o Linux: `python -m flask --app app:create_app run`.)

Abre http://127.0.0.1:5000 en el navegador.

## Cómo se usa

1. **Registrar una persona:** nombre y correo ficticios. Queda seleccionada en el paso 2.
2. **Crear una reserva:** elige persona, tutor, fecha y una hora libre, y escribe un motivo breve.
3. **Consultar y cancelar:** la lista muestra las reservas de la fecha elegida. Se puede **filtrar por tutor** y cancelar una reserva que todavía no ha empezado. El resumen del día siempre cuenta a todos los tutores, aunque la lista esté filtrada.

Reglas principales:

- Cada cita dura 60 minutos y empieza a una hora exacta entre las 08:00 y las 16:00 (hora de Puerto Rico).
- Solo se puede reservar desde hoy hasta 30 días después, y solo bloques que no han empezado.
- Cancelar elimina la reserva y libera la hora. No se guarda historial.

## Endpoints de la API

| Método y ruta | Datos | Respuestas |
|---|---|---|
| `GET /api/personas` | — | 200 con la lista de personas |
| `POST /api/personas` | `nombre`, `email` (JSON) | 201 creada · 400 datos inválidos · 409 correo repetido |
| `GET /api/recursos` | — | 200 con los tutores y su materia |
| `GET /api/disponibilidad` | `fecha`, `recurso_id` | 200 con los 9 bloques · 400 · 404 |
| `GET /api/reservas` | `fecha`, `recurso_id` opcional | 200 con las reservas de esa fecha |
| `POST /api/reservas` | `persona_id`, `recurso_id`, `fecha`, `hora`, `motivo` (JSON) | 201 · 400 · 404 · 409 si la hora ya está ocupada |
| `DELETE /api/reservas/<id>` | id en la ruta | 204 sin cuerpo · 400 si ya empezó · 404 si no existe |
| `GET /api/resumen` | `fecha` | 200 con el conteo por tutor y el porcentaje |

Si la base de datos no responde, la API devuelve 503 con un mensaje general.

El porcentaje del resumen se calcula así: reservas del día ÷ (tutores × 9) × 100. Por ejemplo, con 2 reservas: 2 ÷ 36 × 100 = 5.6 %.

## Pruebas

Pruebas automáticas, desde la carpeta `codigo`:

```
.venv\Scripts\python.exe -m pytest -q
```

Resultado: **24 passed**. Usan una base SQLite temporal en memoria con un reloj fijo, así que no tocan la base real ni dependen de la fecha. Incluyen una prueba que agregamos nosotras: cancelar la misma reserva dos veces devuelve 204 y luego 404.

Además hicimos pruebas manuales en MySQL/MariaDB siguiendo la matriz P1–P14 de la guía, más una prueba propia del filtro por tutor. Las evidencias están en:

- [pruebas.md](pruebas.md): matriz completa P1–P14, prueba propia, cálculo manual del resumen y observación encontrada.
- [evidencia_T6_reservas.md](evidencia_T6_reservas.md): crear reservas, conflictos y recuperación después de un 409.
- [evidencia_T7_formulario.md](evidencia_T7_formulario.md): teclado, zoom al 200 % y pantalla de 360px.

## Lo que personalizamos

- **Cuarto tutor:** José Maldonado (Física), y nombres y materias ajustados para nuestro contexto.
- **Filtro por tutor** en la sección 3: filtra la lista, pero el resumen sigue contando todas las reservas del día.
- **Decisión de UX:** los textos del formulario dicen "tutor o tutora" en vez de "recurso", usando la variable de Jinja para que se adapten solos a la variante.
- **Cancelación más clara:** el botón, la confirmación y el mensaje final muestran el número de la reserva, la persona, el tutor, la fecha y la hora, para no cancelar la cita equivocada.
- **Prueba propia** del filtro añadida a la matriz de pruebas, y una prueba automática de doble cancelación.

## Limitaciones

- Es un prototipo **local** con datos ficticios. No tiene inicio de sesión ni permisos: cualquiera que abra la página puede crear o cancelar reservas.
- Solo admite bloques de una hora exacta. Si se permitieran horas como 09:30 o citas de distinta duración, las restricciones `UNIQUE` ya no detectarían todos los choques.
- Cada tutor tiene una sola materia. Para que un tutor diera varias materias habría que cambiar el modelo de datos.
- No guarda historial de cancelaciones, ni lleva control de asistencia.
- No se debe publicar en internet como un sistema real.

## Fuentes y código reutilizado

- El código base, los scripts SQL y las pruebas vienen del repositorio del curso ([javierdastas/comp2053](https://github.com/javierdastas/comp2053)). Nosotras lo adaptamos a la variante de tutorías y le agregamos las personalizaciones de arriba.
- El diagrama se hizo en [dbdiagram.io](https://dbdiagram.io) a partir de `tutorias.sql`.
- Usamos asistencia de IA para aclarar dudas, revisar cambios y preparar borradores. Todo lo revisamos y probamos nosotras.
- Documentación consultada: [Flask](https://flask.palletsprojects.com/), [Flask-SQLAlchemy](https://flask-sqlalchemy.palletsprojects.com/), [restricciones en SQLAlchemy](https://docs.sqlalchemy.org/en/20/core/constraints.html) y [W3C WAI sobre formularios](https://www.w3.org/WAI/tutorials/forms/).
