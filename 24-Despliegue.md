# Despliegue en la nube pública

| | URL |
|---|---|
| **Aplicación** | https://travel-os.pdpcomunica.com |
| API (salud) | https://api.travel-os.pdpcomunica.com/api/health |
| Demo pública de solo lectura | Botón «Entrar a la demo» en la aplicación |

Nube pública: **Vercel** (web y API como Vercel Functions) + **Neon** (PostgreSQL administrado). DNS en el cPanel de `pdpcomunica.com`. Certificados TLS automáticos de Vercel.

## Arquitectura de despliegue

```mermaid
flowchart LR
  Dev[Desarrollador] -->|PR| GH[GitHub]
  GH --> CI[CI: lint · unitarias · e2e Postgres/Redis · build]
  GH --> SEC[Security: gitleaks · pnpm audit · CodeQL]
  CI & SEC -->|verde + revisión| Main[main]
  Main -->|vercel deploy --prod| W[Vercel · travelos-pdp · Next.js]
  Main -->|vercel deploy --prod| A[Vercel · travelos-api · NestJS]
  U[Usuario] -->|HTTPS travel-os.pdpcomunica.com| W
  W -->|/api/* proxy, cookie first-party| A
  A --> DB[(Neon PostgreSQL)]
  A --> AI[Gemini → Groq → OpenRouter]
```

## Proceso (paso a paso)

1. **Rama y PR.** Cada cambio va en una rama `feature/HU-XX-…` o `fix/…` y se abre un PR hacia `main` (GitHub Flow).
2. **Integración continua** (`.github/workflows/ci.yml`): instala con `pnpm --frozen-lockfile`, compila el paquete compartido, aplica migraciones a un PostgreSQL de prueba, corre lint, **88 pruebas unitarias de la API, 35 e2e** contra PostgreSQL y Redis reales, **111 pruebas de la web** y compila ambas apps.
3. **Seguridad continua** (`.github/workflows/security.yml`): gitleaks (secretos), `pnpm audit --prod --audit-level high` (dependencias) y CodeQL `security-extended` (código). También corre cada lunes.
4. **Revisión y merge** a `main` solo con todo en verde.
5. **Despliegue a producción** con la CLI de Vercel desde la raíz del repo; cada proyecto tiene su `rootDirectory`:
   ```bash
   vercel link --yes --project travelos-api && vercel deploy --prod
   vercel link --yes --project travelos-pdp && vercel deploy --prod
   ```
   La API se publica primero: la web nueva usa endpoints nuevos y la web anterior sigue funcionando con la API nueva.
6. **Migraciones** (solo si el PR trae cambios en `apps/api/prisma`), contra la conexión sin pooler:
   ```bash
   vercel env pull /tmp/tapi.env --environment production --project travelos-api
   set -a; . /tmp/tapi.env; set +a; export DATABASE_URL="$DATABASE_URL_UNPOOLED"
   pnpm --filter @travelos/api exec prisma migrate deploy; rm /tmp/tapi.env
   ```
7. **Verificación posterior:**
   ```bash
   curl https://api.travel-os.pdpcomunica.com/api/health      # {"status":"ok"}
   node scripts/agents-smoke.mjs                             # 10 verificaciones de los agentes en producción
   ```

## Por qué es seguro y resistente a errores

| Riesgo | Cómo se evita |
|---|---|
| Publicar código roto | Solo se despliega `main`, que solo recibe PRs con CI y Security en verde. |
| Romper producción | Cada despliegue es inmutable. **Revertir** = promover el anterior: `vercel rollback` o «Promote» en el panel (segundos, sin reconstruir). |
| Filtrar secretos | Variables cifradas en Vercel (tipo *sensitive*), nunca en el repo; `.env*` y `.vercel` en `.gitignore`; gitleaks en cada PR. Las llaves de IA se cargan con `scripts/set-ai-keys.sh`, que las pide sin mostrarlas. |
| Migración destructiva | `prisma migrate deploy` solo aplica migraciones versionadas y revisadas en el PR; Neon guarda historial para restaurar a un punto en el tiempo. |
| Caída del proveedor de IA | Llaves por agente, rotación y respaldo Gemini → Groq → OpenRouter ([Arquitectura agéntica](26-Arquitectura-Agentica-Segura)). |
| Picos de tráfico | Vercel Functions escalan horizontalmente; Neon con conexión *pooled*. |

## Variables de entorno (sin valores)

| Proyecto | Variables |
|---|---|
| `travelos-api` | `DATABASE_URL`, `DATABASE_URL_UNPOOLED`, `JWT_SECRET`, `WEB_ORIGIN`, `JOBS_MODE=inline`, `GEMINI_API_KEY(S)`, `GEMINI_API_KEYS_QUOTE`, `GEMINI_API_KEYS_COPILOT`, `GEMINI_API_KEYS_ASSISTANT`, `GROQ_API_KEYS`, `OPENROUTER_API_KEYS`, `GEMINI_MODEL`, `AI_RATE_LIMIT_PER_MIN` (opcional), `DEMO_READONLY_AGENCY_IDS` |
| `travelos-pdp` | `API_PROXY_TARGET`, `NEXT_PUBLIC_API_URL` |

## Opción autoalojada

`deploy/docker-compose.pilot.yml` y `deploy/api.Dockerfile` levantan PostgreSQL, Redis y la API en cualquier servidor con Docker, para un cliente que exija su propia nube.

Runbook de operación e incidentes: [pilot-runbook.md](https://github.com/Jeronimo0228/travel-OS/blob/main/documentation/plans/sprint-3/pilot-runbook.md)
