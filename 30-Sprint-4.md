# Sprint 4 — Evolución para clientes empresariales

El documento maestro pide planear en un Sprint 4 hipotético los ajustes de alta complejidad. Se planearon como 8 historias en el milestone [#6](https://github.com/Jeronimo0228/travel-OS/milestone/6) y **se ejecutaron todas** antes de la entrega final, porque son las que un cliente empresarial exige para firmar: gestión de usuarios, autoservicio de contraseñas, catálogo propio y operación mayorista.

**PR:** [#79](https://github.com/Jeronimo0228/travel-OS/pull/79). CI, gitleaks, auditoría de dependencias y CodeQL en verde.

| HU | Issue | Qué quedó | Criterios verificados |
|---|---|---|---|
| HU-31 Límites de IA compartidos | [#58](https://github.com/Jeronimo0228/travel-OS/issues/58) | El límite por usuario y el descanso de llaves viven en PostgreSQL (`RateCounter`, `AiKeyCooldown`, con la llave guardada solo como SHA-256) | Exacto con varias instancias; si la base falla, sigue con el contador en memoria |
| HU-32 Zod 4 | [#59](https://github.com/Jeronimo0228/travel-OS/issues/59) | Esquemas compartidos en Zod 4; nodemailer 10 | `pnpm audit --prod` sin ninguna vulnerabilidad; riesgo GHSA-mrhx-c7xc-m3w5 cerrado |
| HU-33 Red mayorista | [#60](https://github.com/Jeronimo0228/travel-OS/issues/60) | Modo mayorista, agencias aliadas con comisión, programas con salidas y cupos, reservas solicitadas, confirmadas y canceladas | Cada agencia ve solo lo suyo; dos solicitudes simultáneas por el último cupo: una gana y la otra recibe 409 |
| HU-34 Editor de catálogo | [#61](https://github.com/Jeronimo0228/travel-OS/issues/61) | `/settings/catalog`: crear, editar, archivar y restaurar; importación CSV con plantilla | Importación todo o nada con error por fila; lo archivado sale del cotizador |
| HU-35 Actividades y documentos | [#62](https://github.com/Jeronimo0228/travel-OS/issues/62) | Editar y borrar actividades; subir PDF, JPG o PNG de hasta 4 MB a Vercel Blob | Se valida la firma real del archivo (un `.exe` renombrado da 415); más de 4 MB da 413; otra agencia da 403 |
| HU-36 Ajustes de usabilidad | [#63](https://github.com/Jeronimo0228/travel-OS/issues/63) | «Base IA» en el menú principal y aviso en el cotizador cuando la base está incompleta (hipótesis H6) | Visible sin buscar en submenús |
| HU-37 Recuperar contraseña | [#64](https://github.com/Jeronimo0228/travel-OS/issues/64) | «¿Olvidaste tu contraseña?» con enlace de un solo uso (30 min); el administrador también puede generarlo | Misma respuesta exista o no el correo; el enlace no se reutiliza; cierra las sesiones abiertas |
| HU-38 Invitar usuarios | [#65](https://github.com/Jeronimo0228/travel-OS/issues/65) | `/settings/users`: invitar con rol (7 días), copiar el enlace o enviarlo por WhatsApp, cambiar roles, desactivar y reactivar | Al desactivar, la sesión se cierra en la siguiente petición; nadie se desactiva a sí mismo; se conserva al menos un administrador |

## Seguridad agregada

- La sesión se valida contra la base en cada petición: usuario activo y `sessionVersion` (sube al cambiar la contraseña o al desactivar).
- Los tokens de invitación y recuperación viajan en el fragmento `#t=` (no llegan a los registros del servidor) y se guardan como SHA-256.
- Las rutas públicas de cuenta tienen un límite de 10 intentos por IP cada 15 minutos.
- Toda acción nueva queda en auditoría: invitaciones, desactivaciones, catálogo, itinerario, documentos y red mayorista.

## Pruebas

| Suite | Resultado |
|---|---|
| API unitarias | 96/96 (CSV, límites compartidos, descansos compartidos) |
| API e2e contra PostgreSQL real | 56/56: 21 nuevas del Sprint 4, entre ellas la reserva concurrente del último cupo |
| Web | 119/119 |
| Recorrido en navegador (app local con datos demo) | 14/14 pasos sin errores: invitación desde el celular, recuperación, catálogo y CSV, red mayorista completa, edición del viaje |
| **Total en CI** | **271** |

Durante el recorrido se encontraron y corrigieron dos fallas antes de desplegar. La API compilada no arrancaba porque importaba `multer` sin tenerlo como dependencia directa; ahora el CI carga los módulos compilados en cada PR. Además, la pestaña «Reservas recibidas» no se actualizaba sin recargar la página.

## Migración de base de datos

`20261110215933_sprint4_cierre_total`: solo agrega columnas con valor por defecto y tablas nuevas, sin borrar ni modificar datos.
