# Resultados de pruebas de usabilidad — Sprint 3

| | |
|---|---|
| Protocolo | [18 — Protocolo de usabilidad](18-Protocolo-Usabilidad) (9 tareas, 8 hipótesis, SEQ por tarea y SUS al final) |
| Ambiente | Producción: https://travel-os.pdpcomunica.com, usuarios demo por rol |
| Planilla del moderador | [`documentation/sprint-3/usability/planilla.html`](https://github.com/Jeronimo0228/travel-OS/blob/main/documentation/sprint-3/usability/planilla.html): cronómetro por tarea, resultado, errores, SEQ, SUS automático y exportación en Markdown |
| Estado | **Sesiones con usuarios: por registrar.** Esta página se completa con la exportación de la planilla; no se publican datos de participantes que no hayan hecho la prueba. |

## 1. Cómo ejecutar las sesiones (≈ 1 h 30 min para 5 personas)

1. **Participantes** (perfil del protocolo): 3 asesores y 1 gerente de Punto D' Partida, y 1–2 viajeros con su celular. No deben haber visto Travel OS.
2. **Antes:** abrir la planilla en el portátil del observador (doble clic en el archivo), iniciar sesión en producción con el usuario demo del rol y tener el enlace del portal listo para el viajero.
3. **Por participante (15–20 min):** consentimiento → leer cada tarea tal como está en la planilla → «Iniciar» y «Detener» → marcar resultado, errores y SEQ → cuestionario SUS → 4 preguntas de seguimiento → «Guardar participante».
4. **Al final:** «Exportar resultados (Markdown)» y pegar el texto en la sección 2 de esta página. Completar la sección 3 (análisis) con las hipótesis H1–H8.

## 2. Resultados

> Pegar aquí la exportación de la planilla (sesiones, resultados por tarea, SUS, observaciones y respuestas).

## 3. Análisis por hipótesis

| Hipótesis | Métrica y umbral | Resultado | ¿Se confirma? |
|---|---|---|---|
| H1 Cotizar en lenguaje natural es rápido | T1 ≤ 90 s, éxito ≥ 80 % | | |
| H2 Elegir la opción más económica sin ayuda | T2 éxito ≥ 80 %, ≤ 1 error | | |
| H3 Vincular a un lead es obvio | T3 ≤ 45 s, éxito ≥ 75 % | | |
| H4 La razón del copiloto genera confianza | T4 confianza ≥ 4/5 | | |
| H5 El kanban se entiende solo | T5 éxito ≥ 90 % | | |
| H6 «Base IA» es descubrible | T6 ≤ 60 s, éxito ≥ 75 % | | |
| H7 El tablero responde en 10 s | T7 ≤ 10 s, éxito ≥ 90 % | | |
| H8 El viajero usa el portal sin instrucciones | T8–T9 éxito ≥ 90 %, SUS ≥ 70 | | |

**Efectividad** = % de tareas completadas sin ayuda · **Eficiencia** = tiempo medio frente a la meta · **Satisfacción** = SEQ medio y SUS.

## 4. Revisión heurística previa (equipo, 10 de noviembre de 2026)

Antes de las sesiones, el equipo revisó la aplicación en producción con las 10 heurísticas de Nielsen, en escritorio (Chrome 1440 px) y en iPhone 14 (WebKit). No reemplaza las sesiones con usuarios; sirvió para llegar a ellas sin fallas evidentes. Evidencia: [capturas y recorrido](https://github.com/Jeronimo0228/travel-OS/blob/main/documentation/sprint-3/evidence/ui-2026-11-10).

| # | Hallazgo | Heurística | Severidad | Acción | Estado |
|---|---|---|---|---|---|
| 1 | El asistente IA flotante mostraba un mensaje fijo y su campo no enviaba nada | Visibilidad del estado del sistema; prevención de errores | Alta | Asistente real conectado a la API (HU-25) | ✅ Corregido |
| 2 | «Centro de Agentes» decía «Próximamente» | Consistencia con el mundo real | Media | Página real con los tres agentes y sus reglas (HU-26) | ✅ Corregido |
| 3 | El buscador superior no buscaba | Control y libertad del usuario | Media | Busca prospectos y abre el CRM filtrado | ✅ Corregido |
| 4 | «Análisis IA» y «Nuevo Itinerario» no hacían nada | Visibilidad del estado del sistema | Media | Abren el asistente y el cotizador | ✅ Corregido |
| 5 | Las tarjetas del CRM mostraban cifras fijas («142», «$1.2M») | Coincidencia con la realidad | Alta | KPI calculados con los prospectos reales | ✅ Corregido |
| 6 | «Enviar al viajero» deshabilitado en la cotización | Flexibilidad y eficiencia | Media | «Enviar por WhatsApp» con alternativas y totales (HU-30) | ✅ Corregido |
| 7 | Al recibir 429 o 503 de la IA el usuario no sabía qué hacer | Ayuda a reconocer y recuperarse de errores | Media | Mensajes claros en el asistente | ✅ Corregido |
| 8 | Sin scroll horizontal ni errores de consola en 7 pantallas (escritorio e iPhone) | — | — | Verificado | ✅ |

## 5. Decisiones de ajustes

- **Sencillos:** se aplican antes de la entrega final, con el mismo flujo de PR y CI.
- **Complejos:** se convierten en historias del Sprint 4 hipotético: [HU-36](https://github.com/Jeronimo0228/travel-OS/issues/63) y las demás del milestone [Sprint 4 (hipotético)](https://github.com/Jeronimo0228/travel-OS/milestone/6).

| Hallazgo de las sesiones | Severidad | Complejidad | Acción | Destino |
|---|---|---|---|---|
| (completar con la sección 2) | | | | |
