# Seguridad y DevSecOps

## Ciclo DevSecOps

```mermaid
flowchart LR
  P[Plan: riesgos R1–R8 y HU de seguridad] --> C[Código: PR pequeño + revisión]
  C --> B[Build + lint]
  B --> T[Pruebas: unitarias · e2e · aislamiento entre agencias]
  T --> S[Seguridad: gitleaks · pnpm audit · CodeQL]
  S --> D[Despliegue inmutable en Vercel]
  D --> O[Operación: auditoría · logs sin datos sensibles · estado de la IA]
  O --> M[Monitoreo: Dependabot · CodeQL semanal · prueba en vivo de agentes]
  M --> P
```

«Tú lo construyes, tú lo ejecutas»: cada integrante corre las pruebas y la revisión de seguridad en su propio PR; ningún cambio llega a `main` si una de las herramientas falla.

## Controles implementados

| Área | Control | Dónde |
|---|---|---|
| Autenticación | JWT en cookie `httpOnly`, `Secure`, `SameSite=Lax`, validado contra la base en cada petición (usuario activo y `sessionVersion`); bcrypt; bloqueo tras 10 intentos fallidos; recuperación con enlace de un solo uso | `auth.controller.ts`, `jwt.strategy.ts`, `account.service.ts` |
| Autorización | Roles ADMIN, GERENTE y ASESOR; cada consulta filtra por `agencyId` (multiempresa); el asesor solo ve lo suyo | `roles.guard.ts`, servicios |
| Demo pública | Agencia demo de solo lectura: solo se permiten el cotizador, el PDF, el portal y el asistente | `demo-readonly.ts` |
| Portal del viajero | Token aleatorio guardado como hash, vence en 24 h, uno nuevo invalida el anterior, 20 intentos fallidos/min bloquean | `portal-token.guard.ts` |
| Entrada | Zod en todos los endpoints, `ValidationPipe` con lista blanca, cuerpo ≤ 100 kB | `packages/shared` |
| IA | Pools de llaves por agente, salida validada, enlaces en lista blanca, sin herramientas de escritura, 20 llamadas/min por usuario | [Arquitectura agéntica](26-Arquitectura-Agentica-Segura) |
| Cabeceras | Helmet (API); HSTS, `X-Frame-Options: DENY`, CSP `frame-ancestors 'none'`, `base-uri`, `object-src`, `form-action`, COOP, `Referrer-Policy`, `Permissions-Policy` (web) | `app.factory.ts`, `next.config.ts` |
| Secretos | Variables *sensitive* de Vercel; script de carga sin eco; gitleaks | `scripts/set-ai-keys.sh` |
| Dependencias | 0 vulnerabilidades altas o críticas en producción (bcrypt 6 y overrides de pnpm), Dependabot | `package.json` |
| Auditoría | Acciones sensibles registradas por agencia | `/settings/audit` |
| Legal | Política de tratamiento de datos (Ley 1581 de 2012) y términos de uso | `/privacidad`, `/terminos` |
| Divulgación | `SECURITY.md` y `/.well-known/security.txt` | repositorio y web |

## Riesgos de seguridad

| Riesgo | Estado |
|---|---|
| GHSA-mrhx-c7xc-m3w5 (Zod 3) | ✅ Cerrado con Zod 4 (HU-32); `pnpm audit --prod` sin vulnerabilidades |
| Límites de IA en memoria por instancia | ✅ Cerrado: contadores y descansos en PostgreSQL (HU-31) |
| Sin recuperación de contraseña | ✅ Cerrado: enlace de un solo uso (HU-37) |
| Usuarios que dejan la agencia | ✅ Cerrado: desactivar cierra sus sesiones al instante (HU-38) |
| CSP completa con `script-src` | Abierto: se mitiga con las cabeceras actuales y porque React escapa todo el contenido. Siguiente paso: nonces en Next.js |
