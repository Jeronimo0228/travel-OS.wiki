# Presentación / Sustentación — Sprint 0

## Estado

## Deck listo (10 diapositivas)

Archivo en el repo:

- [documentation/presentation/sprint-0-deck.html](https://github.com/Jeronimo0228/travel-OS/blob/main/documentation/presentation/sprint-0-deck.html)
- Instrucciones: [documentation/presentation/README.md](https://github.com/Jeronimo0228/travel-OS/blob/main/documentation/presentation/README.md)

Presentar en local:

```bash
cd travel-OS
python3 -m http.server 8765
# http://127.0.0.1:8765/documentation/presentation/sprint-0-deck.html
```

### Demo mockups (verificado)

```bash
cd TravelOS-AI-Ecosystem
npm run dev -- --host 127.0.0.1 --port 5173
# Panel, CRM, Cotizador, Itinerario, Agentes → HTTP 200
```


> **Guion listo y aprobado para sustentación.** Artefactos de producto ya aprobados por el PO.
> Lo único que falta como evidencia administrativa: capturas de meetings y firma del acta inicial.

Formato sugerido: **pitch 8–12 min** + Q&A.

## Guion (obligatorios del documento maestro)

### 1. Problemática (con cifras)
- Agencias pierden leads por respuestas lentas (el viajero cotiza con varias agencias a la vez).
- Cotización manual multi-sistema (PDF, WhatsApp, Excel, reservas).
- Sin seguimiento ni métricas de conversión/CAC.
- Citar 2–3 estadísticas actualizadas en la lámina (turismo digital LATAM / WhatsApp commerce / pymes turismo). *Actualizar fuentes el día del pitch.*

### 2. Solución TravelOS AI
- Ecosistema SO de agencia (no CRM/chatbot/cotizador aislado).
- MVP piloto: CRM + cotizador IA + itinerarios + portal + dashboard.
- Marca blanca + IA que aprende tono/políticas de cada agencia.

### 3. Arquitectura y tecnologías
- Diagrama de componentes (Wiki Arquitectura).
- Stack: Next.js, NestJS, PostgreSQL, Redis/BullMQ, OpenAI, R2/S3, GitHub Actions.

### 4. Funcionalidades principales (MVP)
- Priorización de leads, cotización NL, itinerario, portal viajero, KPIs.

### 5. Prototipos
- Mostrar pantallas en vivo o screenshots (`documentation/mockups/screenshots`).
- Link prototipo origen / demo local Vite.

### 6. Competencia y ventaja
- TravelJoy, Travefy, chatbots puntuales.
- Ventaja: ecosistema + WhatsApp-first LATAM + IA por agencia + portal viajero integrado.

## Estructura de diapositivas sugerida

1. Portada TravelOS AI + equipo
2. El dolor (8 dolores → top 4)
3. Cifras
4. Solución en una frase
5. Recorrido usuario (asesor / viajero / gerente)
6. Alcance MVP vs visión
7. Arquitectura
8. Stack
9. Demo mockups
10. Competencia
11. Roadmap sprints / milestones
12. Pedido al PO (piloto)

## Archivos

Colocar el deck exportado en `documentation/presentation/` (PDF/PPTX).

## Notas de evaluación

- Sustentación obligatoria; inasistencia = 0.0 del sprint.
- Hay sustentación ante cliente y profesores.
