# Tematch Gaming

Plataforma web para publicar y consultar reseñas de videojuegos, desarrollada en PHP con base de datos MySQL. Los usuarios pueden explorar un catálogo de juegos, dejar reseñas y calificaciones, y los administradores cuentan con un panel para gestionar juegos, géneros, cuentas y reseñas.

## Características principales

- **Catálogo de videojuegos** con imágenes y acceso a la reseña de cada título.
- **Sistema de reseñas y calificaciones** por parte de los usuarios.
- **Registro e inicio de sesión** de usuarios, con manejo de sesiones.
- **Perfil de usuario** editable.
- **Buscador** de juegos.
- **Panel de administración**, con:
  - Añadir, editar y eliminar juegos
  - Administrar géneros
  - Administrar cuentas de usuario
  - Moderar reseñas
  - Ver estadísticas
- **Página de soporte** para los usuarios.

## Tecnologías utilizadas

- **PHP** (con `mysqli`) — lógica del servidor y controladores.
- **MySQL** — base de datos (`tematchgaming0`).
- **Bootstrap 5** — diseño responsivo de la interfaz.
- **Font Awesome** — iconografía.
- **JavaScript** (vanilla) — interactividad en el cliente (`js/main.js`).
- **HTML5 / CSS3** — estructura y estilos personalizados.

## Estructura del proyecto

```
├── admin/              # Panel de administración (juegos, géneros, cuentas, reseñas, estadísticas)
├── controlador/         # Controladores PHP (lógica de registro, login, CRUD de juegos, reseñas, etc.)
├── includes/            # Archivos compartidos (conexión a BD, header, footer)
├── css/                 # Hojas de estilo
├── js/                  # Scripts del lado del cliente
├── img/                 # Imágenes generales del sitio
├── imagenesJuego/       # Imágenes/portadas de los juegos del catálogo
├── index.php            # Página principal (catálogo de juegos)
├── login.php            # Inicio de sesión
├── registrarse.php      # Registro de usuario
├── perfil.php           # Perfil del usuario
├── catalogo.php         # Catálogo completo
├── reseña.php           # Vista de una reseña individual
├── soporte.php          # Página de soporte
└── todas_reseñas.php    # Listado de todas las reseñas
```

## Instalación y ejecución local

1. Clona el repositorio:
   ```bash
   git clone https://github.com/tu-usuario/ProyectoTematchGaming.git
   ```

2. Coloca el proyecto en la carpeta de tu servidor local (por ejemplo, `htdocs` si usas XAMPP):
   ```
   C:\xampp\htdocs\ProyectoTematchGaming
   ```

3. Crea la base de datos `tematchgaming0` en MySQL (por ejemplo, desde phpMyAdmin) e importa el esquema de tablas necesario (`juegos`, `usuarios`, `reseñas`, `generos`, etc.).

4. Verifica la configuración de conexión en `includes/conexion.php`:
   ```php
   $host = "localhost";
   $usuario = "root";
   $contraseña = "";
   $basededatos = "tematchgaming0";
   ```
   Ajusta usuario/contraseña según tu configuración local de MySQL.

5. Levanta Apache y MySQL (por ejemplo, desde el panel de XAMPP) y entra a:
   ```
   http://localhost/ProyectoTematchGaming/index.php
   ```

## Roles de usuario

| Rol | Puede hacer |
|---|---|
| **Usuario** | Ver catálogo, registrarse/iniciar sesión, dejar reseñas y calificaciones, editar su perfil |
| **Administrador** | Todo lo anterior, más gestionar juegos, géneros, cuentas y reseñas, y ver estadísticas |

## Documentación adicional

El repositorio incluye documentación técnica y de usuario del proyecto:
- `Documentacion Tecnica.pdf`
- `Documentacion de Usuario.pdf`

## Autor

**Arturo** — Estudiante de Ingeniería en Tecnología de Software, FIME-UANL
[GitHub](https://github.com/Arturo0612)
**Israel** -Estudiante de Ingeniería en Tecnología de Software, FIME-UANL
**Aldo** -Estudiante de Ingeniería en Tecnología de Software, FIME-UANL
## Licencia
Proyecto de uso académico.
