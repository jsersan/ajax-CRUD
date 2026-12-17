# AJAX CRUD

Aplicación web para gestionar registros mediante operaciones CRUD (Crear, Leer,
Actualizar y Eliminar) sin recargar la página, utilizando peticiones AJAX contra
una API y una base de datos.

![Estado](https://img.shields.io/badge/estado-en%20desarrollo-yellow)
![Licencia](https://img.shields.io/badge/licencia-MIT-blue)
![Versión](https://img.shields.io/badge/versión-1.0.0-green)

## Descripción

**AJAX CRUD** es un proyecto que implementa un sistema completo de gestión de
datos con una interfaz dinámica. Las operaciones se realizan de forma asíncrona
mediante AJAX, por lo que el usuario puede crear, consultar, editar y eliminar
registros sin necesidad de recargar la página.

El proyecto sirve como ejemplo práctico de integración entre frontend, backend y
base de datos, y puede utilizarse como base para aplicaciones de gestión como
listados de usuarios, productos, clientes, tareas o inventarios.

## Características

- Creación de registros mediante formularios dinámicos.
- Listado de datos con actualización asíncrona.
- Edición de registros sin recargar la página.
- Eliminación de registros con confirmación previa.
- Validación de datos en cliente y servidor.
- Búsqueda y filtrado de registros.
- Paginación de resultados.
- Mensajes de éxito, error y carga.
- Diseño responsive adaptable a móviles y escritorio.
- Separación entre frontend, lógica de servidor y acceso a datos.
- Protección básica contra inyección SQL y XSS.
- Estructura preparada para ampliar con autenticación y roles.

## Demostración

> [Añade aquí la URL de una demo desplegada, si existe.]

![Captura de pantalla del proyecto](docs/screenshot.png)

## Tecnologías utilizadas

| Capa | Tecnología |
|---|---|
| Frontend | HTML5, CSS3, JavaScript |
| Peticiones asíncronas | AJAX / Fetch API / jQuery AJAX |
| Backend | [PHP / Node.js / Express / otro] |
| Base de datos | [MySQL / MariaDB / PostgreSQL / SQLite] |
| Servidor local | [Apache / Nginx / XAMPP / Laragon / Node.js] |
| Control de versiones | Git y GitHub |

> Ajusta esta tabla según las dependencias reales del proyecto.

## Arquitectura

```text
Navegador
   │
   │  Peticiones AJAX (GET, POST, PUT, DELETE)
   ▼
Frontend (HTML + CSS + JavaScript)
   │
   │  API HTTP / JSON
   ▼
Backend (controladores y validaciones)
   │
   │  Consultas preparadas
   ▼
Base de datos
```

El frontend envía peticiones AJAX al backend, que valida los datos, ejecuta la
operación correspondiente en la base de datos y devuelve una respuesta en formato
JSON. El frontend actualiza la interfaz sin recargar la página.

## Requisitos previos

Antes de ejecutar el proyecto, asegúrate de tener instalado:

- [Git](https://git-scm.com/)
- [PHP 8.0+](https://www.php.net/) o [Node.js 18+](https://nodejs.org/), según el backend utilizado
- [MySQL 8.0+](https://www.mysql.com/) o MariaDB
- [Composer](https://getcomposer.org/) o [npm](https://www.npmjs.com/), si el proyecto lo requiere
- Un servidor local como Apache, Nginx, XAMPP, Laragon o WAMP

## Instalación

### 1. Clonar el repositorio

```bash
git clone https://github.com/jsersan/ajax-CRUD.git
cd ajax-CRUD
```

### 2. Instalar dependencias

Si el proyecto utiliza Composer:

```bash
composer install
```

Si utiliza npm:

```bash
npm install
```

Si no utiliza gestor de dependencias, puedes omitir este paso.

### 3. Crear la base de datos

Accede a MySQL y crea la base de datos:

```sql
CREATE DATABASE ajax_crud
  CHARACTER SET utf8mb4
  COLLATE utf8mb4_unicode_ci;
```

Importa el archivo SQL incluido en el proyecto:

```bash
mysql -u root -p ajax_crud < database/schema.sql
```

Si el archivo incluye datos de ejemplo:

```bash
mysql -u root -p ajax_crud < database/seed.sql
```

### 4. Configurar las variables de entorno

Copia el archivo de ejemplo y ajusta los valores:

```bash
cp .env.example .env
```

Ejemplo de configuración:

```env
APP_ENV=development
APP_URL=http://localhost:8000

DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=ajax_crud
DB_USERNAME=root
DB_PASSWORD=

API_BASE_URL=http://localhost:8000/api
```

> Nunca subas el archivo `.env` real al repositorio. Añádelo a `.gitignore`.

### 5. Iniciar el servidor

Con PHP:

```bash
php -S localhost:8000 -t public
```

Con Node.js:

```bash
npm run dev
```

Con Apache o XAMPP, coloca el proyecto dentro de `htdocs` y accede desde:

```text
http://localhost/ajax-CRUD
```

## Uso

1. Abre la aplicación en el navegador.
2. Pulsa el botón **Nuevo registro**.
3. Completa el formulario y guarda los datos.
4. El nuevo registro aparecerá en la tabla sin recargar la página.
5. Utiliza los botones **Editar** y **Eliminar** para modificar o borrar registros.
6. Emplea el buscador y la paginación para localizar datos concretos.

## Endpoints de ejemplo

La siguiente tabla muestra una API REST habitual. Ajusta las rutas según la
implementación real del proyecto.

| Método | Endpoint | Descripción |
|---|---|---|
| `GET` | `/api/items` | Lista todos los registros |
| `GET` | `/api/items?page=1&limit=10` | Lista registros con paginación |
| `GET` | `/api/items?search=texto` | Busca registros por texto |
| `GET` | `/api/items/{id}` | Obtiene un registro por su ID |
| `POST` | `/api/items` | Crea un nuevo registro |
| `PUT` | `/api/items/{id}` | Actualiza un registro completo |
| `PATCH` | `/api/items/{id}` | Actualiza campos concretos |
| `DELETE` | `/api/items/{id}` | Elimina un registro |

### Ejemplo de respuesta

```json
{
  "success": true,
  "message": "Registro creado correctamente",
  "data": {
    "id": 1,
    "nombre": "Ejemplo",
    "descripcion": "Registro de prueba",
    "created_at": "2026-12-17 15:40:00"
  }
}
```

### Ejemplo de petición AJAX

```javascript
async function crearRegistro(datos) {
  const respuesta = await fetch("/api/items", {
    method: "POST",
    headers: {
      "Content-Type": "application/json"
    },
    body: JSON.stringify(datos)
  });

  if (!respuesta.ok) {
    throw new Error("No se pudo crear el registro");
  }

  return respuesta.json();
}
```

## Estructura del proyecto

```text
ajax-CRUD/
├── assets/
│   ├── css/
│   │   └── styles.css
│   ├── js/
│   │   ├── app.js
│   │   └── crud.js
│   └── img/
├── config/
│   └── database.php
├── database/
│   ├── schema.sql
│   └── seed.sql
├── public/
│   └── index.php
├── src/
│   ├── controllers/
│   ├── models/
│   └── helpers/
├── tests/
├── .env.example
├── .gitignore
├── README.md
└── LICENSE
```

> Esta estructura es orientativa. Sustitúyela por la estructura real del
> repositorio.

## Seguridad

El proyecto aplica las siguientes medidas básicas:

- Uso de consultas preparadas para evitar inyección SQL.
- Validación y saneamiento de los datos recibidos.
- Escapado de contenido antes de insertarlo en el HTML.
- Comprobación del método HTTP en cada endpoint.
- Validación del tipo de contenido enviado.
- Mensajes de error sin exponer información sensible.
- Protección de archivos de configuración mediante `.gitignore`.
- Confirmación antes de eliminar registros.

### Recomendaciones para producción

- Utilizar HTTPS.
- Configurar credenciales seguras para la base de datos.
- Desactivar los mensajes detallados de error.
- Implementar autenticación y control de permisos.
- Añadir protección CSRF si se utilizan cookies de sesión.
- Configurar copias de seguridad periódicas.
- Limitar el tamaño y los tipos de archivo permitidos en las subidas.

## Pruebas

Si el proyecto incluye pruebas automatizadas, ejecuta:

```bash
composer test
```

o:

```bash
npm test
```

Para comprobar manualmente la aplicación:

1. Crea un registro con datos válidos.
2. Intenta crear uno con campos vacíos o incorrectos.
3. Edita un registro existente.
4. Elimina un registro y confirma la acción.
5. Busca y pagina los resultados.
6. Comprueba el comportamiento en dispositivos móviles.

## Solución de problemas

### Error de conexión a la base de datos

- Verifica que MySQL esté iniciado.
- Revisa `DB_HOST`, `DB_PORT`, `DB_DATABASE`, `DB_USERNAME` y `DB_PASSWORD`.
- Comprueba que la base de datos y las tablas existan.

### Las peticiones AJAX devuelven 404

- Confirma que la URL de la API sea correcta.
- Revisa las reglas de reescritura del servidor.
- Comprueba que el backend esté en ejecución.

### Error CORS

- Configura los encabezados `Access-Control-Allow-Origin` en el backend.
- Asegúrate de que frontend y backend utilicen el mismo protocolo y dominio, o
  permite explícitamente el origen del frontend.

### Los cambios no aparecen en la tabla

- Revisa la consola del navegador.
- Comprueba la respuesta de la petición en la pestaña **Network**.
- Verifica que el backend devuelva JSON válido.

## Roadmap

- [ ] Autenticación de usuarios.
- [ ] Roles y permisos.
- [ ] Exportación a CSV y PDF.
- [ ] Subida de imágenes o archivos.
- [ ] Registro de auditoría.
- [ ] Modo oscuro.
- [ ] Pruebas automatizadas completas.
- [ ] Dockerización del proyecto.

## Contribuir

Las contribuciones son bienvenidas.

1. Haz un fork del repositorio.
2. Crea una rama para tu cambio:

```bash
git checkout -b feature/nueva-funcionalidad
```

3. Realiza tus cambios y añade pruebas si es necesario.
4. Confirma los cambios:

```bash
git commit -m "feat: añade nueva funcionalidad"
```

5. Sube la rama:

```bash
git push origin feature/nueva-funcionalidad
```

6. Abre un Pull Request describiendo el cambio.

### Convención de commits

Se recomienda seguir Conventional Commits:

- `feat`: nueva funcionalidad.
- `fix`: corrección de errores.
- `docs`: cambios en la documentación.
- `style`: cambios de formato.
- `refactor`: reorganización del código.
- `test`: pruebas.
- `chore`: tareas de mantenimiento.

## Licencia

Este proyecto se distribuye bajo la licencia MIT. Consulta el archivo
[LICENSE](LICENSE) para más información.

## Autor

**jsersan**

- GitHub: [@jsersan](https://github.com/jsersan)
- Repositorio: [ajax-CRUD](https://github.com/jsersan/ajax-CRUD)

## Agradecimientos

- A la comunidad de desarrollo web por las herramientas y recursos utilizados.
- A todas las personas que contribuyan con issues, sugerencias o pull requests.
