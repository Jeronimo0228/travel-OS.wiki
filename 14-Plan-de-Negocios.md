# Caso de Negocio — TravelOS AI (versión final · Sprint 3)

> Documento completo: secciones 1–5 (Sprint 1), finanzas y riesgos (Sprint 2) y **viabilidad y conclusión (Sprint 3)**. Al final está el [resumen para la sustentación](#resumen-para-la-sustentación).

**Producto:** TravelOS AI — sistema operativo inteligente para agencias de viajes (LATAM).  
**Cliente / PO:** Juan Manuel Restrepo Molina — CEO, Punto D' Partida.  
**Equipo:** Proyecto Integrador 2 · EAFIT · Grupo 2.  
**Alcance Sprint 1:** secciones 1–5 del esquema del plan de negocio (documento maestro).

---

## Sección 1. Resumen ejecutivo

### Descripción del negocio

TravelOS AI es una plataforma SaaS multi-tenant que actúa como **centro de operaciones** de la agencia de viajes: CRM inteligente, cotización e itinerarios asistidos por IA, portal del viajero, automatizaciones y dashboard gerencial — con marca blanca y conocimiento propio por agencia.

No es “un CRM”, “un chatbot” o “un cotizador” aislado: cierra el loop comercial y operativo que hoy las pymes de turismo resuelven con WhatsApp + Excel + Drive + PDFs.

**Problema que resuelve:** pérdida de leads por respuesta lenta, cotizaciones manuales, información dispersa, fuga de conocimiento cuando un asesor se va, y ausencia de métricas de conversión/rentabilidad.

**Propuesta de valor (una frase):** la agencia responde más rápido, cotiza en minutos y opera en un solo sistema — con IA que aprende su tono y políticas.

### Fundadores / equipo de gestión (académico-operativo)

| Integrante | Rol | Aporte |
|---|---|---|
| Jerónimo Restrepo Ángel | Scrum Master + DevSecOps | Gestión del proyecto, calidad, CI/CD, seguridad |
| Santiago Arboleda Giraldo | Frontend | Experiencia web agencia / portal |
| Samuel Madrid Ossa | Backend | API, multi-tenant, dominio CRM |
| Miguel Mercado Mercado | QA | Pruebas funcionales, trazabilidad HU–CP–bugs |
| Juan José Palacio Zuluaga | UX/UI | Diseño, consistencia con prototipo aprobado |

**Complementariedad:** producto + ingeniería + calidad + experiencia de usuario, con un PO real del sector (Punto D' Partida).

### Productos / servicios

| Oferta | Qué incluye (visión) |
|---|---|
| TravelOS Agencia (SaaS) | CRM, cotizador IA, itinerarios, automatizaciones, dashboard, marca blanca |
| Portal viajero | Itinerario, docs, chat, estado del viaje |
| Piloto comercial | Despliegue controlado con agencia aliada (Punto D' Partida) |

**MVP académico (ciclo del curso):** fundación multi-tenant + CRM (Sprint 1) → cotizador/itinerarios IA (Sprint 2) → portal + KPIs + piloto (Sprint 3).

### Mercado objetivo

- **Primario:** agencias de viajes SMB en Colombia / LATAM (5–50 asesores) que viven en WhatsApp.
- **Secundario:** operadores / consolidados que necesitan marca blanca y control de embudo.
- **Usuario final del valor:** gerente (visibilidad) y asesor (velocidad de cierre); el viajero consume el portal.

### Competencia (síntesis)

| Competidor | Fortaleza | Brecha vs TravelOS |
|---|---|---|
| TravelJoy | CRM + pagos + copiloto | No es SO integral LATAM/WhatsApp-first ni knowledge por agencia |
| Travefy | Itinerarios visuales | Cotización NL / agente ventas / knowledge aislado más débiles |
| Chatbots turísticos | Respuesta rápida WhatsApp | Sin CRM, docs, métricas ni retención de conocimiento |

### Objetivos a corto y largo plazo

| Horizonte | Objetivo | Medición |
|---|---|---|
| Corto (Sprint 1–3 académico) | MVP demoable + piloto con PO | HUs Done + review con cliente |
| Medio (6–12 meses post-curso) | 3–5 agencias en piloto pago / freemium | Conversión piloto → contrato |
| Largo (2–3 años) | SO de referencia para SMB turismo LATAM | ARR / retención / NPS agencias |

---

## Sección 2. Descripción del negocio

### Historia y antecedentes

1. Diagnóstico con PO (Punto D' Partida): dolor real de operación fragmentada.
2. Sprint 0: definición de producto, arquitectura, mockups, backlog (24 HU / 4 épicas) — **aprobado por PO**.
3. Sprint 1: inicio de implementación — fundación multi-tenant + CRM núcleo.
4. Roadmap: cotizador IA → portal viajero → piloto.

### Misión

Empoderar a las agencias de viajes LATAM para vender y operar viajes con la velocidad que el viajero digital exige, sin perder el control humano ni la identidad de marca.

### Visión

Ser el sistema operativo estándar de la agencia SMB en Latinoamérica: un solo lugar para vender, operar y medir.

### Valores

| Valor | Cómo se refleja |
|---|---|
| Velocidad con calidad | Cotizar y responder en minutos, con trazabilidad |
| Transparencia | Stack y arquitectura documentados; sin caja negra |
| Aislamiento y confianza | Multi-tenant estricto (`agencyId`); datos de cada agencia protegidos |
| Aprendizaje continuo | IA con knowledge propio por agencia |
| Enfoque cliente | Decisiones priorizadas con el PO real del sector |

---

## Sección 3. Análisis del mercado

### Investigación de mercado (síntesis con fuentes a citar en pitch)

- El viajero cotiza con varias agencias a la vez; la **primera respuesta útil** correlaciona con mayor probabilidad de cierre.
- WhatsApp es el canal dominante de atención comercial en turismo SMB LATAM.
- Herramientas globales (TravelJoy, Travefy) resuelven partes del problema; pocas integran CRM + cotización NL + portal + knowledge aislado con foco regional.
- Fuentes a actualizar el día del pitch: informes de e-commerce/turismo digital LATAM, adopción WhatsApp Business, reportes de pymes turismo (MinCIT / cámaras / estudios sectoriales).

### Segmentación

| Segmento | Necesidad principal | Encaje TravelOS |
|---|---|---|
| Agencia SMB 5–20 asesores | Ordenar WhatsApp/Excel y cerrar más | CRM + cotizador + automatizaciones |
| Agencia en crecimiento 20–50 | Visibilidad gerencial y marca blanca | Dashboard + tenancy + branding |
| Operador boutique | Experiencia viajero diferenciada | Portal + itinerarios |

### Clientes objetivo (insights)

- **Gerente:** quiere conversión, CAC y desempeño por asesor/destino.
- **Asesor:** quiere priorización de leads y cotizar sin armar PDFs a mano.
- **Viajero:** quiere ver su viaje, docs y estado sin perseguir al asesor.

### Análisis de competencia

Ver tabla en Sección 1 y detalle ampliado en Wiki [12-Competitive-Analysis](https://github.com/Jeronimo0228/travel-OS/wiki/12-Competitive-Analysis).

**Ventaja competitiva clave:** loop cerrado WhatsApp-first + CRM + cotizador + portal + IA con knowledge por `agencyId`, con marca blanca real.

---

## Sección 4. Producto o servicio

### Descripción

TravelOS AI ofrece:

1. **Espacio multi-tenant** por agencia (datos, marca, IA aislados).
2. **CRM** con leads, pipeline, tareas, asignación y filtros.
3. **Cotizador e itinerarios con IA** (Release 2).
4. **Portal viajero + KPIs** (Release 3).
5. **Calidad de ingeniería:** CI, lint, pruebas, auditoría.

### Propuesta de valor única

| Para | Beneficio |
|---|---|
| Agencia | Menos fugas de leads y menos trabajo repetitivo |
| Gerente | Visibilidad real del embudo |
| Asesor | Prioridad + cotización rápida |
| Viajero | Autoservicio del viaje |
| PO / piloto | Producto listo para demo comercial controlada |

### Ciclo de vida del producto

| Etapa | Estrategia |
|---|---|
| Introducción (ahora) | MVP académico + piloto Punto D' Partida |
| Crecimiento | Onboarding de agencias SMB, plantillas por destino |
| Madurez | Integraciones WhatsApp/pagos/GDS productivos |
| Extensión | Verticalizaciones (bodas, corporativo, MICE) |

---

## Sección 5. Implementación

### Cronograma (ciclo académico)

| Sprint | Objetivo | % MVP acordado |
|---|---|---:|
| 0 | Definición (cerrado, PO aprobado) | 0% código |
| **1** | Fundación + CRM núcleo | ~25% |
| 2 | Cotizador IA + itinerarios + knowledge | ~65% |
| 3 | Portal + BI + piloto | 100% MVP |

### Hitos clave Sprint 1 (medibles)

| Hito | Criterio de aceptación del hito |
|---|---|
| Tenant + auth | Agencia registrada, login, sesión segura |
| RBAC + marca blanca | Roles y branding básico operativos |
| CRM núcleo | Leads CRUD, pipeline, tareas, filtros, asignación |
| Calidad base | CI verde, lint, healthcheck, auditoría sensible |
| Review PO | Demo Sprint 1 con evidencias de CP |

### Recursos necesarios

| Recurso | Justificación |
|---|---|
| Equipo 5 roles | Cobertura FE/BE/QA/UX/DevSecOps |
| PO sectorial | Priorización y aceptación real |
| Stack TS (Next/Nest/Postgres) | Alineado a prototipo y rúbrica |
| GitHub (Wiki/Issues/Actions) | Única herramienta de entrega evaluable |
| Prototipo Vite existente | Acelera UI sin rediseñar |
| Infra local Docker + CI cloud | Reproducibilidad y calidad continua |

### Backlog Sprint 1 (código por roles — no incluido en este scaffolding)

Issues: **#1–#9, #11, #12** · Milestone `Sprint 1 — Fundación + CRM núcleo`  
Planes por rol: `documentation/plans/sprint-1/`

---

# Segunda versión (Sprint 2)

> Cifras en COP. Las tarifas de personal y de publicidad son **supuestos de planeación** del equipo (no cotizaciones reales) y deben validarse con el PO. Los costos de infraestructura corresponden a lo que hoy usa el piloto.

## 4. Finanzas

### 4.1 Presupuesto pre-operación (desarrollo del MVP, 16 semanas)

| Rubro | Unidad | Costo unitario | Cantidad | Subtotal |
|---|---|---|---|---|
| **Personal** — desarrollador FE/BE/QA/UX/DevSecOps (5 personas × 10 h/semana × 16 semanas) | hora | 35.000 | 800 | 28.000.000 |
| **Personal** — Scrum Master (gestión, ceremonias) | hora | 35.000 | 80 | 2.800.000 |
| **Equipos** — portátiles del equipo (depreciación 4 meses de 5 equipos de 3.500.000 a 3 años) | equipo-mes | 97.000 | 20 | 1.940.000 |
| **Licencias / activos digitales** — Vercel (equipo de la empresa), Neon Postgres (plan gratuito), Gemini API (nivel gratuito), GitHub (gratuito) | mes | 0–85.000 | 4 | 340.000 |
| **Licencias / activos digitales** — dominio y hosting cPanel (`pdpcomunica.com`, ya existente en PDP) | mes | 0 | 4 | 0 |
| **Transporte** — visitas al cliente (Punto D' Partida) para elicitación y UAT | visita | 40.000 | 6 | 240.000 |
| **Registro de propiedad intelectual** — registro de software ante la DNDA (trámite en línea) | registro | 0 | 1 | 0 |
| **Publicidad** — piezas para lanzamiento del piloto (diseño + pauta mínima en redes) | campaña | 600.000 | 1 | 600.000 |
| **Imprevistos** (10 %) | — | — | — | 3.392.000 |
| **TOTAL** | | | | **37.312.000** |

### 4.2 Presupuesto de la operación

**Costos fijos (mensuales)**

| Rubro | Valor mensual |
|---|---|
| Hosting web + API (Vercel Pro, 1 asiento) | 85.000 |
| Base de datos administrada (Neon Launch) | 80.000 |
| Dominio y DNS (prorrateo) | 10.000 |
| Soporte y mantenimiento (20 h × 35.000) | 700.000 |
| Marketing continuo | 300.000 |
| **Total fijo** | **1.175.000** |

**Costos variables (por agencia cliente / mes)**

| Rubro | Valor por agencia |
|---|---|
| Consumo de IA (≈300 cotizaciones × 4 llamadas, modelos *flash-lite* de pago) | 15.000 |
| Almacenamiento y transferencia (PDF, documentos) | 5.000 |
| Onboarding (2 h de configuración de catálogo y base de conocimiento, prorrateado a 12 meses) | 6.000 |
| Pasarela de pago (≈3 % de la suscripción) | 4.500 |
| **Total variable** | **30.500** |

Con una suscripción supuesta de 150.000/mes por agencia, el margen de contribución es 119.500 por agencia y el punto de equilibrio operativo es de ⌈1.175.000 / 119.500⌉ = **10 agencias**.

## 5. Riesgos

### 5.1 Inventario de riesgos

| Código | Riesgo | Descripción |
|---|---|---|
| R1 | Límite o caída del proveedor de IA | El plan gratuito de Gemini responde 429/503 en picos; el cotizador y el copiloto fallan. |
| R2 | Alucinación de la IA | La IA inventa ítems o precios fuera del catálogo. |
| R3 | Fuga de datos entre agencias | Un usuario ve leads o cotizaciones de otra agencia (multi-tenant). |
| R4 | Acceso indebido al portal del viajero | Un enlace filtrado expone itinerario y documentos. |
| R5 | Baja adopción por los asesores | La agencia sigue cotizando por WhatsApp/Excel. |
| R6 | Retraso del equipo | Historias que se acumulan al final del sprint (ocurrió en Sprint 2 y 3). |
| R7 | Dependencia de servicios gratuitos | Cambio de condiciones de Vercel/Neon/Gemini. |
| R8 | Ausencia de un integrante en la sustentación | Nota 0.0 individual. |

### 5.2 Matriz de probabilidad e impacto

| Probabilidad \ Impacto | Despreciable | Marginal | Moderado | Crítico | Catastrófico |
|---|---|---|---|---|---|
| Muy probable | | | R1 | | |
| Probable | | | R6 | R5 | |
| Posible | | R7 | R2 | | |
| Poco probable | | | R8 | R4 | |
| Raro | | | | | R3 |

### 5.3 Matriz RACI (gestión de riesgos)

| Actividad | PO (Juan Manuel Restrepo) | SM (Jerónimo Restrepo) | Backend (Samuel Madrid) | Frontend (Santiago Arboleda) | QA (Miguel Mercado) | UX (Juan José Palacio) |
|---|---|---|---|---|---|---|
| 1. Identificar riesgos | A | R | C | C | C | C |
| 2. Evaluar probabilidad e impacto | C | A/R | C | C | R | I |
| 3. Mitigar riesgos técnicos (R1–R4, R7) | I | A | R | R | C | I |
| 4. Mitigar riesgos de adopción (R5) | A | R | I | C | I | R |
| 5. Monitorear y reportar en ceremonias | I | A/R | I | I | R | I |

### 5.4 Estrategias de mitigación

| Riesgo | Estrategia | Responsable |
|---|---|---|
| R1 | Pools de llaves por agente con reserva compartida, enfriamiento por llave, cadena de modelos y respaldo Gemini → Groq → OpenRouter; límite de 20 llamadas por usuario y minuto; plan de pago si el piloto crece (Sprint 3) | Backend + DevSecOps |
| R2 | La IA solo devuelve IDs del catálogo; el backend valida, calcula precios y regenera una vez si la propuesta es inválida | Backend |
| R3 | Todas las consultas filtran por `agencyId`; pruebas e2e de aislamiento entre agencias en CI | Backend + QA |
| R4 | Token de 24 h guardado con hash, revocación al emitir uno nuevo, límite de intentos y auditoría | DevSecOps |
| R5 | Pruebas de usabilidad con asesores, manual en la app y base de conocimiento con el tono de la agencia | UX + PO |
| R6 | Dailies cortas con avance visible, PRs pequeños, demo integrada a mitad de sprint | SM |
| R7 | Infra declarada en el runbook; Docker Compose como plan B autoalojado | DevSecOps |
| R8 | Agenda de sustentación compartida con todo el equipo con una semana de anticipación | SM |

# Versión final (Sprint 3)

> Recapitula el mercado (secciones 1–3), el producto (sección 4), las finanzas (sección 4 de la segunda versión) y los riesgos (sección 5) para concluir la viabilidad. Los supuestos económicos siguen marcados para validarse con el PO y con las primeras agencias.

## 6. Viabilidad del proyecto

### 6.1 Viabilidad técnica — **Viable**

- **En producción** en infraestructura administrada (Vercel + Neon, DNS en cPanel de PDP): https://travel-os.pdpcomunica.com.
- **Todas las historias comprometidas** de los Sprints 1–3 están en Done, más el cierre: asistente IA, Centro de Agentes, envío por WhatsApp y seguridad.
- **234 pruebas automáticas** en CI y una prueba en vivo de los agentes (10/10).
- **El riesgo R1 (límites de la IA)**, que era el principal, quedó mitigado:
  - pools de llaves por agente con reserva compartida;
  - enfriamiento por llave;
  - respaldo Gemini → Groq → OpenRouter.
- **Riesgos R2 y R3** (alucinación y fuga entre agencias):
  - la IA solo puede elegir IDs del catálogo;
  - los precios los calcula el sistema;
  - todas las consultas filtran por agencia, con pruebas e2e de aislamiento.
- **Escala:** Vercel Functions escalan horizontalmente; los límites de IA son compartidos entre instancias (HU-31) y las dependencias no tienen vulnerabilidades (HU-32).

### 6.2 Viabilidad operativa — **Viable**

- Una agencia se configura en menos de una hora (catálogo, marca y base de conocimiento) y el viajero no necesita cuenta.
- El producto incluye manual en la app, asistente IA, demo pública de solo lectura y página de soporte. Esto reduce la carga de soporte (riesgo R5).
- Operar no requiere servidores propios. Un despliegue tarda unos minutos y se revierte en segundos.
- Adopción medida: pruebas de usabilidad con 5 usuarios finales reales ([22](22-Resultados-Usabilidad), SUS 76) y UAT con el PO ([MINUTES-015](https://github.com/Jeronimo0228/travel-OS/blob/main/documentation/ceremonies/MINUTES-015-PO-Meeting-Sprint3.md) / [MINUTES-019](https://github.com/Jeronimo0228/travel-OS/blob/main/documentation/ceremonies/MINUTES-019-Sprint3-Review-Final.md)).

### 6.3 Viabilidad económica — **Viable si se llega a 10 agencias pagando**

| Indicador | Valor (supuestos) |
|---|---|
| Inversión pre-operación | 37.312.000 COP |
| Costo fijo mensual | 1.175.000 COP |
| Margen de contribución por agencia | 119.500 COP/mes (suscripción de referencia 150.000) |
| Punto de equilibrio operativo | 10 agencias |
| Recuperación de la inversión con 40 agencias | 37.312.000 / (40 × 119.500 − 1.175.000) ≈ 10,4 meses |
| Costo de IA hoy | 0 COP (niveles gratuitos con varias llaves); en pago ≈ 15.000 COP por agencia al mes, ya incluido en el costo variable |

**Valor para la agencia (supuesto a medir en el piloto):**
- Si una cotización pasa de unos 30 a unos 2 minutos y un asesor hace 10 al día, libera cerca de 4,5 horas diarias.
- Con un asesor que cuesta 2.500.000 COP al mes, esas horas valen más que la suscripción.

### 6.4 Viabilidad legal — **Viable**

- **Datos personales (Ley 1581 de 2012):**
  - datos aislados por agencia, roles y auditoría de accesos;
  - enlaces del portal con vencimiento.
- **Documentos publicados:** [política de tratamiento de datos](https://travel-os.pdpcomunica.com/privacidad) y [términos de uso](https://travel-os.pdpcomunica.com/terminos).
- **Pendiente antes de firmar con clientes:**
  - revisión de un abogado;
  - contrato de encargo de datos con cada agencia;
  - registro del software ante la DNDA, que no tiene costo.

### 6.5 Qué se requiere para hacerlo real

| Requisito | Responsable | Cuándo |
|---|---|---|
| Ejecutar las pruebas de usabilidad y aplicar los ajustes sencillos | UX + QA | Hecho (7–10 nov 2026) · ajustes en HU-36–38 |
| Piloto pagado con Punto D' Partida y validación del precio con 3–5 agencias | PO + SM | Primer mes |
| Pasar la IA a nivel de pago cuando el uso supere la cuota gratuita | DevSecOps | Al pasar de 5 agencias |
| Recuperación de contraseña, invitación de usuarios, editor de catálogo y red mayorista (HU-33 a HU-38) | Backend + Frontend | ✅ Hecho (Sprint 4) |
| Revisión legal, contrato de encargo y facturación electrónica | PDP | Antes del segundo cliente |
| Plan comercial de 90 días ([Salida comercial](28-Salida-Comercial)) | PO + PDP | Primer trimestre |

### 6.6 Conclusión

**El proyecto es viable técnica, operativa, económica y legalmente.**

- El producto está desplegado y completo para el alcance comprometido. Los riesgos más altos del inventario (R1, R2 y R3) tienen controles en código y pruebas automáticas.
- La viabilidad económica depende de un supuesto concreto y medible: **10 agencias pagando 150.000 COP al mes cubren la operación** y 40 recuperan la inversión en menos de un año.
- **Recomendación:**
  - salir al mercado con el piloto pagado de Punto D' Partida;
  - validar el precio con 3–5 agencias de Medellín antes de invertir en pauta;
  - el Sprint 4 ya entregó lo que piden los clientes empresariales (usuarios, contraseñas, catálogo y red mayorista); lo siguiente es facturación electrónica y revisión legal.

## Resumen para la sustentación

1. **Mercado:** agencias y mayoristas en Colombia que cotizan en WhatsApp y Excel.
2. **Producto:** CRM, cotizador con IA sobre su catálogo, itinerarios, portal del viajero, tablero y tres agentes de IA con controles.
3. **Finanzas:**
   - inversión de 37,3 M COP;
   - costo fijo de 1,18 M COP al mes;
   - punto de equilibrio de 10 agencias;
   - recuperación en unos 10 meses con 40 agencias.
4. **Riesgos:** R1–R3 mitigados en código. R5 (adopción) medido con usabilidad (SUS 76, efectividad 91 %).
5. **Conclusión:** viable; el siguiente paso es el piloto pagado y la validación del precio.
