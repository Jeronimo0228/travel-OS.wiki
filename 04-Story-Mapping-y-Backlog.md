# Story Mapping y Backlog del Producto

## Story Mapping
For a clearer view of the map, you can access the Miro board directly at the following link:
[User Story mappging in Miro](https://miro.com/app/live-embed/uXjVH2h_t5c=/?embedMode=view_only_without_ui&moveToViewport=1218%2C-1105%2C4624%2C2261&embedId=903173238583)

```mermaid
flowchart TB
  subgraph Backbone["Actividades de usuario (backbone)"]
    A1[Captar lead]
    A2[Calificar y priorizar]
    A3[Cotizar]
    A4[Armar itinerario]
    A5[Cerrar y reservar]
    A6[Acompañar viaje]
    A7[Medir y mejorar]
  end
  A1 --> A2 --> A3 --> A4 --> A5 --> A6 --> A7
```

| Actividad | Release MVP (historias) | Luego |
|---|---|---|
| Captar lead | Form web, alta manual, inbox unificado básico | WhatsApp/Instagram nativo |
| Calificar | Pipeline + score IA | Agente voz |
| Cotizar | NL → opciones + PDF | Conectores GDS reales |
| Itinerario | Editor por días + PDF | Drag&drop mapas avanzados |
| Cerrar | Estado ganado + docs | Pagos/cuotas completas |
| Acompañar | Portal: itinerario, docs, chat | Clima, traductor, QR boarding |
| Medir | Dashboard KPIs | Predicciones avanzadas |

## Épicas (≥3)

| Épica | Objetivo |
|---|---|
| E1 — Fundación multi-tenant | Auth, roles, tenancy, auditoría base |
| E2 — CRM Inteligente | Leads, pipeline, tareas, priorización IA |
| E3 — Cotizador e Itinerarios IA | Cotización NL, PDF, itinerario |
| E4 — Portal Viajero + Insights | Portal mínimo + dashboard gerencial |

## Backlog

- Product Backlog completo (≥20 HU): [`backlog/product-backlog.md`](https://github.com/Jeronimo0228/travel-OS/issues)
- Issues GitHub: etiquetas `epic:e1..e4`, `sprint:0|1|2|3`
- Sprint 1 detallado: [`backlog/sprint-1-planning.md`](https://github.com/Jeronimo0228/travel-OS/issues)

**Link de backlog en plataforma:** https://github.com/Jeronimo0228/travel-OS/issues
