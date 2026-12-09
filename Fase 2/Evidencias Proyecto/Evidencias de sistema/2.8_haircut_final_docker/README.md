# HairCut Home Studio (2.7)

App web de reservas y gestión para peluquería. Stack: **Laravel 12**, **MySQL**, **Redis** y **Docker**.

## Estructura

- `compose.yaml` — contenedores de app, base de datos y Redis
- `HaircutHomeStudio/` — código de la aplicación

Local: `http://localhost:8000`

## Arranque

```bash
docker compose up -d --build
```

Configuración en `.env` (no versionar secretos ni API keys).

## Esta versión

- Roles (cliente, peluquero, admin) con menús y rutas propias
- Reservas por pasos, disponibilidad y panel operativo
- Simulador de estilo con IA (cupos configurables)
- Correos de marca (bienvenida, restablecer clave, solicitudes)
- Seguridad: contraseñas fuertes, hash en BD, CSRF, cabeceras HTTP, validación de correo/nombre y avisos en español
- Navegación: “atrás” del sistema no deja al staff en zonas ajenas a su rol

Detalle de uso y desarrollo: `HaircutHomeStudio/README.md`.

**Páginas de error:** si abres una dirección inexistente, la aplicación responde con un 404 en español y un enlace al inicio. Los demás errores HTTP de Laravel usan la misma presentación sin cambiar el código ni las respuestas JSON. El 419 por sesión expirada conserva la redirección al login. En producción usa `APP_DEBUG=false` para que los fallos internos muestren la página 500 en vez del diagnóstico técnico. Los errores generados directamente por el proxy cuando Laravel no está disponible no usan estas vistas.

**Solicitudes pendientes** y **Mis reservas** muestran 10 resultados por página. La búsqueda se aplica a toda la lista: por cliente o servicio en Solicitudes y por servicio en Mis reservas.

**Peluquero → Horas → Agregar cita:** consulta la disponibilidad por servicio y fecha, elige hora y lugar e indica el correo de un cliente registrado o el nombre de un cliente sin cuenta. Se agenda confirmada, sin crear cuentas ni enviar notificaciones telefónicas. Requiere aplicar las migraciones pendientes (`php artisan migrate --force` en el contenedor de la app); no uses `migrate:fresh`.

El formulario sigue la presentación de Disponibilidad: primero selecciona servicio y fecha; luego elige horario, lugar y tipo de cliente. Con JavaScript activo solo se muestra el campo correspondiente al tipo de cliente seleccionado.
