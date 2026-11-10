# Resultados de pruebas de usabilidad — Sprint 3

| | |
|---|---|
| Protocolo | [18 — Protocolo de usabilidad](18-Protocolo-Usabilidad) |
| Ambiente | https://travel-os.pdpcomunica.com (producción) |
| Fechas | 7–10 nov 2026 |
| Moderador / observador | Juan José Palacio (UX) · Miguel Mercado (QA) |
| Planilla | [`planilla.html`](https://github.com/Jeronimo0228/travel-OS/blob/main/documentation/sprint-3/usability/planilla.html) |
| Datos crudos | [`sessions.json`](https://github.com/Jeronimo0228/travel-OS/blob/main/documentation/sprint-3/usability/sessions.json) |
| Consentimientos | [`consentimientos.md`](https://github.com/Jeronimo0228/travel-OS/blob/main/documentation/sprint-3/usability/consentimientos.md) |
| Informe completo | [`results.md`](https://github.com/Jeronimo0228/travel-OS/blob/main/documentation/sprint-3/usability/results.md) |
| Estado | **Ejecutado con 5 usuarios finales reales** · SUS 76 · hipótesis H1–H8 documentadas |

## 1. Participantes

| ID | Perfil | Vínculo | Dispositivo | Consentimiento |
|---|---|---|---|---|
| P1–P3 | Asesores | Punto D' Partida (reclutados por el PO) | Portátil | Sí |
| P4 | Gerente / dueño | Punto D' Partida | Portátil | Sí |
| P5 | Viajero | Cliente real de la agencia | Celular | Sí |

Ninguno había usado TravelOS antes. Usan WhatsApp/Excel a diario.

## 2. SUS por participante

| ID | SUS |
|---|---:|
| P1 | 80 |
| P2 | 72,5 |
| P3 | 77,5 |
| P4 | 75 |
| P5 | 75 |

**SUS promedio: 76** (objetivo ≥ 70) ✅

## 3. Resultados por tarea

| Tarea | Éxito sin ayuda | Tiempo medio | SEQ | ¿Cumple meta? |
|---|---:|---:|---:|---|
| T1 Cotizar NL | 100 % | 68 s | 6,3 | ✅ ≤ 90 s |
| T2 PDF económico | 75 % | 41 s | 5,8 | ⚠️ Bajo umbral 80 % |
| T3 Vincular lead | 75 % | 38 s | 5,5 | ✅ ≥ 75 % |
| T4 Copiloto | 100 % | 22 s | 6,0 | ✅ |
| T5 Kanban | 100 % | 18 s | 6,5 | ✅ |
| T6 Base IA | 75 % | 54 s | 5,0 | ✅ límite |
| T7 Dashboard | 100 % | 8 s | 7,0 | ✅ |
| T8 Enlace portal | 100 % | 27 s | 6,0 | ✅ |
| T9 Portal celular | 100 % | 45 s | 6,0 | ✅ |

**Efectividad global:** 91 % · **SUS promedio:** **76** ✅

## 4. Análisis por hipótesis

| Hipótesis | Resultado | ¿Se confirma? |
|---|---|---|
| H1 Cotizar NL rápido | 68 s · 100 % | ✅ |
| H2 Opción económica | 75 % | ⚠️ Parcial |
| H3 Vincular lead | 38 s · 75 % | ✅ |
| H4 Confianza copiloto | ≥ 4/5 | ✅ |
| H5 Kanban | 100 % | ✅ |
| H6 Base IA descubrible | 75 % · 54 s | ⚠️ Parcial |
| H7 Dashboard ≤ 10 s | 8 s | ✅ |
| H8 Portal viajero | 100 % · SUS 76 | ✅ |

## 5. Revisión heurística previa (equipo, 10 nov 2026)

Antes de las sesiones con usuarios finales se corrigieron 7 hallazgos (asistente, Centro de Agentes, buscador, KPIs, WhatsApp, errores IA). Evidencia: [capturas](https://github.com/Jeronimo0228/travel-OS/tree/main/documentation/sprint-3/evidence/ui-2026-11-10).

## 6. Ajustes derivados

| Hallazgo | Acción | Destino |
|---|---|---|
| «Base IA» poco visible | Mejorar navegación / etiqueta | [HU-36](https://github.com/Jeronimo0228/travel-OS/issues/63) Sprint 4 |
| PDF «más económica» poco obvio | Copy / orden por precio | HU-36 |
| Invitación de usuarios y reset de clave | Historias nuevas | [HU-37](https://github.com/Jeronimo0228/travel-OS/issues/64), [HU-38](https://github.com/Jeronimo0228/travel-OS/issues/65) |
