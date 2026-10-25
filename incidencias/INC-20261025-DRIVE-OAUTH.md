---
tags: [nexus/incident, type/oauth_drive_token, status/resolved]
status: resolved
created: 2026-10-25T11:00:00.000-04:00
resolved: 2026-10-25T11:10:00.000-04:00
resolution: "Ejecución de flujo de reautenticación OAuth2 offline con InstalledAppFlow (prompt=consent) para el proyecto Grabadora Glucena (614346563743). Generación de nuevo refresh_token con scopes de Drive, Mail y Calendar. Inyección de credenciales base64 en store_skills/api/gmail.js, push a GitHub glucena1918-tech/store_skills (rama master) y redespliegue automático en Vercel. Validación en vivo del endpoint /api/meeting-pipeline creando y purgando sesión de prueba en Google Drive (HTTP 200 / 204)."
---
# 🚨 Nexus Incident: GRABADORA_GLUCENA_DRIVE_OAUTH_INVALID_GRANT

**ID:** `INC-20261025-DRIVE-OAUTH`  
**Servicio:** Grabadora Glucena - Pipeline Vercel & Google Drive (`store-skills.vercel.app`)  
**Severidad:** 🔴 ALTA (Bloqueo en la creación de sesiones y subida de grabaciones a Drive / Make.com)  
**Estado:** `RESOLVED`  
**Referencia Técnica:** [[DEC-013]], [[GEMINI.md#15. Gobernanza de Cierre de Incidencias & Tickets]]

---

## 📌 Descripción del Fallo
Al pulsar el botón **"🚀 ENVIAR PAQUETE A MAKE"** en la aplicación web *Grabadora Glucena - Sistema Inteligente de Captura // Make* (`https://store-skills.vercel.app/grabadora.html`), la aplicación arrojaba el siguiente error en rojo y bloqueaba el pipeline:
```
❌ Error en el proceso: Error inicializando sesión en Drive (500):
{"ok":false,"error":"Google OAuth error (400): {\n \"error\": \"invalid_grant\",\n \"error_description\": \"Bad Request\"\n}"}
```

---

## 🔍 Causa Raíz
1. **Expiración de Refresh Token OAuth2 en Google Cloud:**
   El backend serverless de Vercel (`/api/meeting-pipeline.js`) importa `getGoogleAccessToken()` desde `api/gmail.js`, el cual mantiene una cadena codificada en Base64 (`GOOGLE_CREDS_B64`) con el `client_id`, `client_secret` y un `refresh_token` generado en septiembre de 2026.
2. Al estar la pantalla de consentimiento de Google Cloud en modo *Testing*, o tras cumplirse el ciclo de vigencia y rotación de secretos de Google, el `refresh_token` expiró arrojando código `400 Bad Request: invalid_grant` al solicitar un nuevo `access_token` a `https://oauth2.googleapis.com/token`.
3. Esto impedía la creación de la carpeta de sesión en Google Drive (`MINUTA REUNIÓN / 01_AUDIOS_ENTRADA`, ID `1XpfeJI1_CMeYv7SJkolevv78R6TvECRC`) y detenía la transferencia de los paquetes de audio hacia el webhook de Make.com.

---

## 🛠️ Solución Implementada
1. **Desarrollo del Script de Renovación Local (`scripts/reauth_grabadora_drive.py`):**
   - Configurado con el Client ID (`614346563743-7h49dkbg6tucijepac58bg7h49lkcs6c.apps.googleusercontent.com`) y Client Secret oficial de la Grabadora.
   - Definidos scopes completos: `drive`, `drive.file`, `mail.google.com` y `calendar`.
   - Servidor HTTP local embebido en el puerto 8080 con captura automática del código OAuth y feedback visual en HTML.
2. **Autorización y Canje:**
   - Se levantó el flujo de consentimiento forzando `access_type="offline"` y `prompt="consent"`, obteniendo un nuevo `refresh_token` permanente (`1//05hKNJZvXgtuWCgYIARAAG...`).
3. **Verificación Inmediata en Google Drive:**
   - Verificación de acceso a la carpeta destino `1XpfeJI1_CMeYv7SJkolevv78R6TvECRC` arrojando confirmación: `'01_AUDIOS_ENTRADA'`.
4. **Inyección de Credenciales y Despliegue en Vercel:**
   - Actualizado `store_skills/api/gmail.js` con el nuevo `GOOGLE_CREDS_B64`.
   - Realizado commit local `b773377: fix(oauth): renew Google Drive and Gmail OAuth refresh_token`.
   - Push exitoso a `origin master` (`https://github.com/glucena1918-tech/store_skills.git`), desencadenando el redeploy automático en Vercel.
5. **Validación en Vivo (End-to-End):**
   - Invocación de prueba a `https://store-skills.vercel.app/api/meeting-pipeline?action=create-session&title=TestVerificacionJARVIS`.
   - Respuesta HTTP 200 con JSON válido: carpeta `1vs5GPuIXPpXvZ5NCc625FwTC1VKHkMd0` creada en Drive y posterior purga limpia con HTTP 204.

---

## ## Acciones
- [x] Diagnóstico empírico de `invalid_grant` consultando la API de Google OAuth directamente.
- [x] Corrección de manejo de codificación UTF-8 en el script `scripts/reauth_grabadora_drive.py`.
- [x] Levantamiento del servidor OAuth en puerto 8080 y captura del nuevo `refresh_token` offline.
- [x] Verificación de lectura y permisos en Google Drive (`01_AUDIOS_ENTRADA`).
- [x] Actualización de `store_skills/api/gmail.js` con las nuevas credenciales en Base64.
- [x] Push a rama `master` en `glucena1918-tech/store_skills`.
- [x] Validación E2E en producción con respuesta HTTP 200 en Vercel.
- [x] Registro y cierre formal de ticket en catálogo e índices de incidencias.
