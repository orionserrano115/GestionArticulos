# 👥 API REST de Usuarios

API REST hecha con **PHP y MySQL** que permite crear, consultar, actualizar y eliminar usuarios (CRUD). El proyecto incluye dos formas de probarla: una **interfaz web** (`index.html`) y un **cliente de consola en Python** (`test.py`).

## ✨ Características

- API REST con respuestas en formato JSON.
- Operaciones CRUD completas sobre la tabla `usuarios`.
- Conexión a MySQL con **PDO** y **consultas preparadas**.
- Códigos de estado HTTP apropiados (`200`, `201`, `400`, `404`, `405`, `500`).
- Validación de datos obligatorios y de correo duplicado.
- Cliente web para listar, crear y eliminar usuarios.
- Cliente de consola con menú interactivo para probar todos los endpoints.

## 🛠️ Tecnologías

| Componente | Tecnología |
| --- | --- |
| API | PHP con PDO |
| Base de datos | MySQL / MariaDB |
| Cliente web | HTML, CSS y JavaScript (`fetch`) |
| Cliente de consola | Python 3 con la librería `requests` |

## 📁 Estructura del proyecto

```
api_usuarios/
├── api_usuarios.php   # API: conexión, funciones CRUD y router por método HTTP
├── db.sql             # Script para crear la base de datos y la tabla
├── index.html         # Interfaz web que consume la API
└── test.py            # Cliente de consola para probar la API
```

## 🗄️ Base de datos

Base de datos: `api_usuarios_db`

Tabla `usuarios`:

| Campo | Tipo | Descripción |
| --- | --- | --- |
| `id` | `INT AUTO_INCREMENT` (PK) | Identificador del usuario |
| `nombre` | `VARCHAR(100)` | Nombre completo |
| `correo` | `VARCHAR(150)` `UNIQUE` | Correo electrónico (no se puede repetir) |
| `telefono` | `VARCHAR(20)` | Teléfono |
| `created_at` | `TIMESTAMP` | Fecha de creación (automática) |

## 🚀 Instalación

### Requisitos

- PHP 7.4 o superior con la extensión `pdo_mysql`.
- MySQL o MariaDB.
- Un servidor local como XAMPP, Laragon o WAMP.
- Python 3 y `requests` (solo para usar `test.py`).

### Pasos

1. **Copia el proyecto** a la carpeta pública de tu servidor con el nombre `api_usuarios`.
   Por ejemplo, en XAMPP: `C:\xampp\htdocs\api_usuarios`.

   > El nombre de la carpeta importa: `test.py` usa la URL `http://localhost/api_usuarios/api_usuarios.php`.

2. **Inicia Apache y MySQL** desde el panel de tu servidor local.

3. **Crea la base de datos** importando `db.sql`, ya sea desde phpMyAdmin o por consola:
   ```bash
   mysql -u root -p < db.sql
   ```

4. **Revisa la conexión** en `api_usuarios.php`. Por defecto usa:
   ```php
   $host = "localhost";
   $db   = "api_usuarios_db";
   $user = "root";
   $pass = "";
   ```
   Cámbialos si tu MySQL tiene otro usuario o contraseña.

5. **Abre la interfaz web** en <http://localhost/api_usuarios/index.html>.

## 📡 Endpoints

URL base: `http://localhost/api_usuarios/api_usuarios.php`

| Método | URL | Descripción | Cuerpo (JSON) |
| --- | --- | --- | --- |
| `GET` | `/api_usuarios.php` | Lista todos los usuarios | — |
| `GET` | `/api_usuarios.php?id=1` | Obtiene un usuario por su ID | — |
| `POST` | `/api_usuarios.php` | Crea un usuario | `nombre`, `correo`, `telefono` |
| `PUT` | `/api_usuarios.php?id=1` | Actualiza un usuario | `nombre`, `correo`, `telefono` |
| `DELETE` | `/api_usuarios.php?id=1` | Elimina un usuario | — |

### Respuestas

| Código | Cuándo ocurre |
| --- | --- |
| `200` | Consulta, actualización o eliminación exitosa |
| `201` | Usuario creado (devuelve su `id`) |
| `400` | Datos incompletos, correo ya existente o falta el `id` en `PUT`/`DELETE` |
| `404` | El usuario solicitado no existe |
| `405` | Método HTTP no permitido |
| `500` | Error de conexión con la base de datos |

### Ejemplos con `curl`

**Crear un usuario**
```bash
curl -X POST http://localhost/api_usuarios/api_usuarios.php \
  -H "Content-Type: application/json" \
  -d '{"nombre":"Ana Pérez","correo":"ana@correo.com","telefono":"3001234567"}'
```
```json
{ "message": "Usuario creado", "id": "1" }
```

**Listar usuarios**
```bash
curl http://localhost/api_usuarios/api_usuarios.php
```
```json
[
  {
    "id": 1,
    "nombre": "Ana Pérez",
    "correo": "ana@correo.com",
    "telefono": "3001234567",
    "created_at": "2026-05-31 16:30:00"
  }
]
```

**Actualizar un usuario**
```bash
curl -X PUT "http://localhost/api_usuarios/api_usuarios.php?id=1" \
  -H "Content-Type: application/json" \
  -d '{"nombre":"Ana Gómez","correo":"ana@correo.com","telefono":"3009876543"}'
```

**Eliminar un usuario**
```bash
curl -X DELETE "http://localhost/api_usuarios/api_usuarios.php?id=1"
```

## 🧪 Cómo probarla

### Interfaz web

Abre `index.html` desde tu servidor local. Desde ahí puedes **crear** usuarios con el formulario, **ver** la lista en la tabla y **eliminarlos** con el botón de cada fila.

### Cliente de consola (Python)

```bash
pip install requests
python test.py
```

Se abre un menú interactivo:

```
=== MENU API USUARIOS ===
1. Listar usuarios
2. Obtener usuario por ID
3. Crear usuario
4. Actualizar usuario
5. Eliminar usuario
0. Salir
```

Si tu API no está en `http://localhost/api_usuarios/api_usuarios.php`, cambia la constante `API_URL` al inicio de `test.py`.

## 🔧 Mejoras pendientes

- Verificar que el usuario exista antes de actualizar o eliminar (hoy esas operaciones responden éxito aunque el `id` no exista).
- Manejar el error de correo duplicado también en `PUT`.
- Validar el formato del correo y del teléfono en el servidor.
- Agregar la opción de editar usuarios en la interfaz web.
- Escapar los datos al pintarlos con `innerHTML` en `index.html` para evitar XSS.
- Mover las credenciales de la base de datos a un archivo de configuración o variables de entorno.
- Agregar autenticación (por ejemplo, un token) a los endpoints.
- Añadir paginación al listado de usuarios.

## 👤 Autor

Orión Serrano Linarez
