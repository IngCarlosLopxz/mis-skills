---
name: reverse-api-engineer
description: >-
  Reverse engineers a website's private HTTP/GraphQL API directly inside Antigravity
  by inspecting network traffic (via HAR files, Playwright, or browser DevTools)
  and generating a clean, typed client (TypeScript, Python, PHP, Go, etc.) without
  external CLIs or extra API keys. Use when a site has no public API or lacks
  needed endpoints; skip when an official API or SDK already exists.
---

# Reverse API Engineer (Nativo en Antigravity)

Analiza el tráfico real de red de una aplicación web directamente con las herramientas de Antigravity (archivo `.har`, Playwright o navegador/DevTools) y genera un cliente HTTP tipado y listo para usar, **sin instalar CLIs externos ni configurar API keys adicionales**.

## Cuándo usar y límites de seguridad

- **Úsala cuando:** necesites automatizar o consumir datos de un sitio web que no ofrece API pública (o cuya API oficial no cubre la acción requerida).
- **Omítela cuando:** exista una API oficial o SDK documentado que ya resuelva la tarea.
- **Límites obligatorios:**
  - Trabaja únicamente sobre sitios/cuentas que el usuario esté autorizado a acceder, respetando *rate limits* y términos del servicio.
  - **Nunca** pegues ni commitees cookies, tokens de sesión ni archivos `.har` completos en el repositorio o en logs.
  - Si el flujo requiere CAPTCHA, 2FA o login complejo, pide al usuario que complete el inicio de sesión o exporte el `.har` manualmente.

---

## Flujo de Trabajo (5 Fases)

### Fase 1: Definir el objetivo
Formula la meta en función de los **datos o acciones** que se necesitan (ej. *"listar vacantes con título, ubicación y paginación"*), no en función de clics de interfaz. Define también el lenguaje destino del cliente (TypeScript, Python, PHP, Go, etc.).

### Fase 2: Capturar el tráfico de red (sin CLI externo)
Elige la vía más directa según el caso:
1. **Desde archivo `.har` (más rápido y limpio):** si el usuario exportó el tráfico desde DevTools (*Network → Export HAR*), léelo filtrando únicamente peticiones `fetch` / `xhr` / `graphql`.
2. **Con Playwright / Browser:** navega el flujo en modo *headless* o interactivo interceptando `page.on('request')` / `page.on('response')` para capturar URLs, métodos, headers, payloads y respuestas JSON.
3. **Limpieza:** descarta recursos estáticos (`.js`, `.css`, `.png`, `.svg`, `.woff2`), telemetría y trackers de terceros.

### Fase 3: Mapear endpoints y autenticación
Para cada endpoint relevante identifica:
- **Endpoint y método:** URL base, ruta, parámetros de ruta y *query params*.
- **Autenticación y sesión:** Bearer tokens, cookies de sesión, headers `X-CSRF-Token`, firmas o headers obligatorios.
- **Contratos de datos:** estructura del request body (JSON / form-data) y esquema exacto del response.
- **Paginación y límites:** cursor, `offset`/`limit`, `page`, y códigos de *rate limit* (`429`).

### Fase 4: Generar el cliente tipado
Escribe el código del cliente adaptado al stack del proyecto:
- **Tipos estrictos:** interfaces/modelos (TypeScript `interface`/`Zod`, Python `TypedDict`/`Pydantic`, PHP DTOs, etc.).
- **Credenciales fuera del código:** lee tokens/cookies desde variables de entorno (`.env`).
- **Robustez:** manejo de errores HTTP, soporte de paginación y *backoff* ante `429`.
- **Documentación mínima:** incluye un `README.md` breve junto al cliente indicando qué endpoints envuelve y cómo renovar las credenciales cuando expiren.

### Fase 5: Verificación
1. Revisa el código generado antes de ejecutarlo.
2. Ejecuta una llamada de prueba segura (preferiblemente de solo lectura) y verifica que devuelve los datos esperados (no solo un código `200`).
3. Confirma con `git status` / `.gitignore` que no quedaron `.har` ni credenciales sensibles sin ignorar.
