# Salida comercial (go-to-market)

Travel OS queda en producción y listo para vender. Esta página reúne lo necesario para comercializarlo como software empresarial.

## Posicionamiento

**Para** agencias de viajes y mayoristas de Colombia con 1 a 50 asesores que hoy cotizan en WhatsApp y Excel, **Travel OS es** el sistema operativo de la agencia: CRM, cotizador con IA sobre su propio catálogo, itinerarios y portal del viajero. **A diferencia de** los CRM genéricos y las hojas de cálculo, la IA cotiza con los productos y precios reales de la agencia, y el viajero ve su viaje sin instalar nada.

## Cliente ideal

| Segmento | Señales | Dolor principal |
|---|---|---|
| Agencia minorista (3–20 asesores) | Cotiza por WhatsApp, catálogo en Excel | Tarda horas en cotizar y pierde clientes por falta de seguimiento |
| Mayorista u operador receptivo | Programas de varios días, red de agencias | Armar propuestas comparables y entregar el itinerario |
| Agencia corporativa | Clientes empresa, varios viajeros | Control del gerente y trazabilidad |

## Oferta (propuesta de planes para validar con el PO)

Base: suscripción supuesta de 150.000 COP por agencia al mes del [caso de negocio](14-Plan-de-Negocios) (punto de equilibrio: 10 agencias).

| Plan | Para | Incluye | Precio de referencia |
|---|---|---|---|
| Inicial | 1–3 asesores | CRM, copiloto, cotizador IA, PDF, portal del viajero, asistente | 150.000 COP/mes |
| Agencia | 4–15 asesores | Todo lo anterior + base de conocimiento, marca propia y tablero gerencial | 390.000 COP/mes |
| Mayorista / Empresa | 16+ asesores o red de agencias | Todo + llaves de IA dedicadas, acompañamiento y opción autoalojada (Docker) | A la medida |

Pago mensual o anual (2 meses de descuento). Onboarding incluido: catálogo, marca y base de conocimiento en menos de una hora.

## Material de venta disponible

| Pieza | Dónde |
|---|---|
| Landing con capturas reales, FAQ y contacto | https://travel-os.pdpcomunica.com |
| Demo real de solo lectura (sin registro) | Botón «Entrar a la demo» |
| Manual de usuario | [Manual](23-Manual-de-Usuario) y `/ayuda` en la app |
| Deck de la entrega final | [Presentación Sprint 3](29-Presentacion-Sprint-3) |
| Ficha de seguridad | [Seguridad y DevSecOps](27-Seguridad-DevSecOps), `SECURITY.md` |
| Políticas | `/privacidad`, `/terminos` |

## Preparación empresarial

| Requisito | Estado |
|---|---|
| Producción con dominio propio, HTTPS y despliegue reversible | ✅ |
| Multiempresa con datos aislados, roles y auditoría | ✅ |
| IA con redundancia de llaves y proveedores, salida validada | ✅ |
| Pipeline DevSecOps (SAST, SCA, secretos) y 271 pruebas en CI | ✅ |
| SEO técnico: metadatos, Open Graph, JSON-LD, sitemap, robots, `llms.txt`, favicon e íconos | ✅ |
| Política de datos (Ley 1581) y términos de uso | ✅ Requiere revisión de un abogado antes de firmar con clientes |
| Accesibilidad: foco visible, objetivos táctiles de 44 px, etiquetas ARIA, responsive | ✅ |
| Recuperación de contraseña, invitación y desactivación de usuarios | ✅ HU-37 y HU-38 |
| Editor de catálogo con importación CSV y red mayorista | ✅ HU-34 y HU-33 |
| Facturación electrónica y cobro recurrente | 🟡 Por definir con el PO |

## Canales y primeros 90 días

| Días | Acción | Meta |
|---|---|---|
| 0–30 | Piloto pagado con Punto D' Partida; 3–5 demos con agencias de Medellín referidas por el PO | 1 cliente pagando, 5 demos |
| 31–60 | Casos de éxito con cifras del piloto (tiempo por cotización), contenido en LinkedIn e Instagram, alta en Google Search Console | 3 clientes |
| 61–90 | Alianza con un mayorista para llegar a su red de agencias; pauta mínima | 10 clientes (punto de equilibrio) |

## Métricas

Agencias activas, cotizaciones por asesor por semana, tiempo hasta la primera cotización, conversión de prospecto a ganado, retención mensual y costo de IA por agencia.
