---
name: shannon
description: >-
  Performs an autonomous white-box AI security audit directly inside Antigravity
  by reading source code, tracing attack surfaces (AuthN, AuthZ/IDOR, SQLi, Command
  Injection, XSS, SSRF, and configuration), and fixing findings without Docker,
  external CLIs, or extra API keys.
---

# Shannon White-Box Security Audit (Nativo en Antigravity)

Ejecuta una auditoría de seguridad *white-box* completa directamente con la IA y herramientas de Antigravity sobre el código fuente del proyecto actual, **sin Docker, sin CLIs externos y sin API keys adicionales**.

## Alcance y Reglas

- **Solo análisis defensivo y remediación:** Inspecciona código fuente, rutas, configuraciones y dependencias para encontrar vulnerabilidades reales y corregirlas. No ejecutes ataques destructivos ni generes payloads ofensivos.
- **Basado en evidencia:** Cada hallazgo debe citar archivo, líneas exactas y el flujo completo desde la entrada del usuario (*source*) hasta el punto sensible (*sink*).
- **Prioridad por severidad:** Reporta y corrige en orden: `Crítica` → `Alta` → `Media` → `Baja`.

---

## Flujo de Auditoría (4 Fases)

### Fase 1: Mapa de Arquitectura y Puntos de Entrada
1. Identifica el stack (framework, ORM/DB, autenticación, gestor de paquetes) y si existe `graphify-out/` o mapa del proyecto.
2. Lista todos los puntos de entrada expuestos:
   - Endpoints API / controladores / Server Actions / GraphQL resolvers.
   - Formularios públicos, subida de archivos y webhooks.
   - Middlewares de autenticación, autorización y CORS.

### Fase 2: Trazado White-Box por Categorías Críticas
Revisa sistemáticamente cada categoría sobre el código real:

1. **Autenticación y Sesiones (`AuthN` / `SESS`):**
   - Verificación de JWT/sesión en el servidor (nunca confiar solo en el cliente).
   - Flags de cookies (`HttpOnly`, `Secure`, `SameSite`), expiración y rotación de sesión.
   - Flujos de registro, login, reset de contraseña, MFA y *rate limiting*.
2. **Autorización y Control de Acceso (`AuthZ`):**
   - **IDOR:** ¿Cada lectura/edición/borrado valida que el recurso pertenezca al usuario o tenant autenticado?
   - **Escalación de privilegios / Mass Assignment:** ¿Se filtran campos sensibles (`role`, `is_admin`, `owner_id`) con allowlists?
   - **RLS / Permisos en BD:** ¿Las tablas expuestas tienen políticas activas?
3. **Inyecciones y Validación de Entradas (`INPV`):**
   - **SQL Injection:** Buscar queries construidas por concatenación/interpolación en vez de parámetros preparados.
   - **Command Injection:** Buscar `exec`, `execSync`, `shell_exec`, `system`, `subprocess(..., shell=True)` con entradas no sanitizadas.
   - **XSS:** Buscar `innerHTML`, `dangerouslySetInnerHTML`, `v-html` o plantillas sin escape de datos de usuario.
   - **Path Traversal / Uploads:** Validar rutas de archivos, extensiones permitidas, MIME real y límites de tamaño.
4. **SSRF (Server-Side Request Forgery):**
   - Detectar `fetch`, `axios`, `curl`, `requests`, `HttpClient` que reciban URLs desde el cliente sin validar esquema (`https`) ni bloquear IPs privadas/internas (`127.0.0.1`, `169.254.169.254`, etc.).
5. **Configuración y Secretos (`CONF`):**
   - Secretos o credenciales hardcodeadas en código o historial.
   - Cabeceras de seguridad (`CSP`, `HSTS`, `X-Content-Type-Options`, `X-Frame-Options`), CORS abierto (`*` con credenciales) y fuga de stack traces en producción.

### Fase 3: Reporte de Hallazgos
Presenta una tabla resumen y el detalle de cada vulnerabilidad encontrada:
- **ID y Severidad** (`Crítica` / `Alta` / `Media` / `Baja`)
- **Ubicación** (archivo y líneas exactas)
- **Flujo Source → Sink** (cómo llega el dato no confiable al punto vulnerable)
- **Impacto y Remediación recomendada**

### Fase 4: Corrección y Verificación
1. Con aprobación del usuario (o si pidió corregir directamente), aplica el parche mínimo y seguro para cada hallazgo, empezando por los críticos.
2. Ejecuta los tests existentes o añade un test de regresión que verifique el control de seguridad.
3. Confirma con `verification-loop` o `pre-launch-security-checklist` que el cambio no rompió funcionalidad.
