# 📦 Gestión de Artículos

Aplicación web sencilla para administrar el inventario de artículos de una bodega. Permite **crear, consultar, editar y borrar** artículos (CRUD) desde una sola página, usando PHP y MySQL.

## ✨ Características

- Registro de artículos con nombre, marca, cantidad y bodega.
- Código autoincremental y fecha de creación generados automáticamente por la base de datos.
- Listado de todos los artículos en una tabla.
- Edición de un artículo reutilizando el mismo formulario de registro.
- Borrado de artículos desde la tabla.
- Despliegue automático a AlwaysData con GitHub Actions cada vez que se hace push a `main`.

## 🛠️ Tecnologías

| Capa | Tecnología |
| --- | --- |
| Backend | PHP (extensión `mysqli`) |
| Base de datos | MySQL |
| Frontend | HTML, CSS y JavaScript puro |
| Despliegue | GitHub Actions + FTPS ([FTP-Deploy-Action](https://github.com/SamKirkland/FTP-Deploy-Action)) |
| Hosting | AlwaysData |

## 📁 Estructura del proyecto

```
GestionArticulos/
├── .github/
│   └── workflows/
│       └── deployAlways.yml   # Despliegue automático por FTPS
├── .gitattributes             # Normalización de saltos de línea
├── db.sql                     # Script para crear la tabla `articulos`
└── index.php                  # Aplicación completa (lógica CRUD + interfaz)
```

## 🗄️ Modelo de datos

Tabla `articulos`:

| Campo | Tipo | Descripción |
| --- | --- | --- |
| `codigo` | `INT AUTO_INCREMENT` (PK) | Identificador del artículo |
| `nombre` | `VARCHAR(100)` | Nombre del artículo |
| `marca` | `VARCHAR(100)` | Marca |
| `cantidad` | `INT` | Unidades disponibles |
| `bodega` | `VARCHAR(100)` | Bodega donde se almacena |
| `created_at` | `TIMESTAMP` | Fecha de creación (por defecto, la actual) |

## 🚀 Ejecución en local

### Requisitos

- PHP 7.4 o superior con la extensión `mysqli` habilitada.
- MySQL o MariaDB.

### Pasos

1. **Clona el repositorio**
   ```bash
   git clone https://github.com/<tu-usuario>/GestionArticulos.git
   cd GestionArticulos
   ```

2. **Crea la base de datos y la tabla**
   ```sql
   CREATE DATABASE gestionarticulo;
   USE gestionarticulo;
   SOURCE db.sql;
   ```

3. **Configura la conexión** en la parte superior de `index.php`:
   ```php
   $host = "localhost";
   $user = "tu_usuario";
   $pass = "tu_contraseña";
   $db   = "gestionarticulo";
   ```

4. **Inicia el servidor de PHP**
   ```bash
   php -S localhost:8000
   ```

5. Abre <http://localhost:8000> en el navegador.

> También puedes copiar la carpeta dentro de `htdocs` si usas XAMPP, o de `www` si usas Laragon o WAMP.

## 🖱️ Uso

1. **Agregar:** llena nombre, marca, cantidad y bodega, y pulsa **Guardar**.
2. **Editar:** pulsa **Editar** en la fila del artículo. Sus datos pasan al formulario; modifícalos y pulsa **Guardar**.
3. **Borrar:** pulsa **Borrar** en la fila del artículo.

## ☁️ Despliegue

El archivo `.github/workflows/deployAlways.yml` sube el proyecto por FTPS al servidor de AlwaysData en cada push a la rama `main`, excluyendo `.git/` y `.github/`.

Para que funcione, configura estos **secrets** en el repositorio (*Settings → Secrets and variables → Actions*):

| Secret | Contenido |
| --- | --- |
| `FTP_USERNAME` | Usuario FTP de AlwaysData |
| `FTP_PASSWORD` | Contraseña FTP de AlwaysData |

Si usas otro servidor o carpeta, ajusta `server` y `server-dir` en el workflow.

## 🔧 Mejoras pendientes

- Mover las credenciales de la base de datos fuera de `index.php` (variables de entorno o un archivo de configuración que no se suba al repositorio).
- Usar sentencias preparadas (`prepare` / `bind_param`) en las consultas para evitar inyección SQL.
- Escapar los datos al mostrarlos (`htmlspecialchars`) para evitar XSS.
- Pedir confirmación antes de borrar un artículo.
- Redirigir después de cada operación POST para evitar que se reenvíe el formulario al recargar la página.
- Validar que la cantidad no sea negativa.
- Separar la lógica, la conexión y la vista en archivos distintos.

## 👤 Autor

Orión Serrano Linarez
