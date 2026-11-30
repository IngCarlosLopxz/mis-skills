---
name: pre-launch-security-checklist
description: >-
  Enforces a 20-point pre-launch security checklist whenever creating a new system,
  web app, or API, and before deploying to production. Use proactively at project
  kickoff and prior to every release to prevent common vulnerabilities.
---

# Pre-Launch Security Checklist (20 Controles Obligatorios)

Aplica esta skill **cada vez que crees un nuevo sistema o aplicación** y **antes de cualquier despliegue a producción**. Ningún lanzamiento debe darse por listo sin verificar estos 20 controles.

## Flujo de trabajo

1. **Durante la creación del sistema:** Diseña la arquitectura cumpliendo los controles desde el inicio (especialmente 1–10 y 14–19).
2. **Antes de lanzar o hacer deploy:** Audita el código, la configuración y la base de datos contra los 20 puntos.
3. **Veredicto final:** Genera un resumen con el estado (`OK` / `PENDIENTE` / `N/A`) de cada punto. Si hay puntos críticos pendientes, bloquea el lanzamiento hasta corregirlos.

---

## Los 20 Controles de Seguridad

### Secretos, Base de Datos y Cifrado
1. **Oculta las claves API:** Nunca expongas claves privadas o tokens de terceros en el frontend ni en código fuente. Usa variables de entorno en el servidor (`.env` fuera de control de versiones).
2. **Elimina secretos de Git:** Verifica `.gitignore` y el historial de commits (`gitleaks` / `git log`) para asegurar que no haya credenciales subidas. Si alguna se expuso, rótala de inmediato.
3. **Usa una clave pública de DB:** En el cliente usa únicamente claves públicas/anónimas diseñadas para frontend (ej. anon key). Reserva `service_role` o credenciales administrativas exclusivamente para el backend.
4. **Activa RLS (Row Level Security):** Habilita RLS en todas las tablas expuestas y define políticas explícitas por usuario/rol; nunca dejes tablas accesibles sin políticas.
5. **Cifra datos sensibles:** Cifra en reposo datos sensibles (PII, tokens OAuth, secretos de usuario) con algoritmos estándar (ej. AES-256-GCM) y gestión segura de llaves.

### Autenticación, Autorización y Sesiones
6. **Fuerza autenticación del servidor:** Valida sesión, JWT y permisos siempre en el backend/middleware. Nunca confíes en validaciones solo de UI o parámetros enviados por el cliente.
7. **Restringe acceso a registros:** Previene IDOR verificando en cada lectura, edición o borrado que el recurso pertenezca al usuario autenticado o a su organización/rol.
8. **Bloquea manipulación de campos:** Previene *mass assignment* usando listas blancas (*allowlists*) explícitas de campos editables; protege campos sensibles (`role`, `is_admin`, `plan`, `owner_id`, `price`).
9. **Protege cookies de sesión:** Configura cookies con `HttpOnly`, `Secure`, `SameSite=Lax` (o `Strict`), expiración acotada y rotación de sesión al iniciar/cerrar sesión.
10. **Hashea contraseñas:** Usa `Argon2id` o `bcrypt` (cost >= 10-12). Nunca almacenes contraseñas en texto plano ni con hashes rápidos (MD5, SHA-1, SHA-256 sin sal).

### Protección contra Abuso y Monitoreo
11. **Limita intentos de inicio:** Implementa *rate limiting* y bloqueo/backoff progresivo en login, registro, recuperación de contraseña, OTP y endpoints sensibles.
12. **Añade protección contra bots:** Protege formularios públicos, registros y endpoints de autenticación con Cloudflare Turnstile, reCAPTCHA, hCaptcha o mecanismos equivalentes.
13. **Monitoriza consultas de DB:** Usa siempre consultas parametrizadas/ORM seguro y habilita logging/alertas para consultas lentas, errores repetidos o picos anómalos de acceso.

### Validación de Entradas, Archivos y Salidas
14. **Valida todas las entradas:** Valida cuerpo, query params y headers en el servidor con esquemas estrictos (ej. Zod, Valibot, Pydantic) comprobando tipos, formatos, rangos y longitudes.
15. **Escapa contenido del usuario:** Previene XSS escapando todo contenido generado por usuarios al renderizar y evitando `innerHTML` / `dangerouslySetInnerHTML` sin sanitización estricta (ej. DOMPurify).
16. **Restringe subida de archivos:** Valida tipo MIME real (*magic bytes*), extensión permitida (*allowlist*) y tamaño máximo; renombra archivos con UUID y sírvelos desde almacenamiento aislado/CDN sin ejecución de scripts.
17. **Limita respuestas de API:** Aplica paginación obligatoria, límites de tamaño de respuesta y proyección de campos (nunca devuelvas hashes, tokens internos ni objetos completos innecesarios).

### Transporte, Cabeceras y Dependencias
18. **Añade cabeceras de seguridad:** Configura `Content-Security-Policy`, `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY` (o CSP `frame-ancestors`), `Referrer-Policy` y `Permissions-Policy`.
19. **Fuerza HTTPS:** Redirige todo el tráfico HTTP a HTTPS, habilita HSTS (`Strict-Transport-Security`) en producción y exige TLS en conexiones externas y webhooks.
20. **Escanea dependencias:** Ejecuta auditorías de vulnerabilidades (`npm audit`, `pnpm audit`, `pip-audit`, `composer audit`, etc.) antes de lanzar y corrige vulnerabilidades críticas o altas.
