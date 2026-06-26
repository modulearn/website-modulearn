# Hoja de Ruta del Producto (Product Roadmap)

## Metas a 12 Meses (Solution Goals)

| # | Meta | Medición |
|---|---|---|
| 1 | Landing page activa con sistema de reservas | Lanzado |
| 2 | 6 alumnos mensuales consistentes | Facturación recurrente |
| 3 | Incorporar 1 profesor adicional | Equipo |
| 4 | 5000 seguidores en Instagram | Crecimiento orgánico |

## Funcionalidades por Prioridad

### Esencial (Ahora — Semanas 1-4)
| Funcionalidad | Descripción |
|---|---|
| Landing page | Info de cursos, propuesta de valor, CTA |
| Contacto WhatsApp | Botón directo a WhatsApp Business |
| Asesoría gratuita 30 min | Agenda vía Calendly / link |
| Flow de onboarding | Email automático con formulario de "qué sabés / qué no sabés" |
| Cotizador básico | Presupuesto personalizado con temas, duración y costos |
| Pasarela de pagos | Mercado Pago / link de pago |

### Siguiente (3-6 meses)
| Funcionalidad | Descripción |
|---|---|
| Flow de entrevista | Preguntas guía para la asesoría (template estandarizado) |
| Entregable automático | Presupuesto armado con temas, duración y costos (PDF) |
| Community privada | Grupo de exalumnos (WhatsApp / Discord) |
| Newsletter | Automatizado con Beehiiv / Mailchimp |
| Instagram content plan | Parrilla de contenido semanal |

### Deseable (6-12 meses)
| Funcionalidad | Descripción |
|---|---|
| Perfiles de profesores | Público en la web |
| Panel de administración | Gestión de cursos, alumnos, pagos |
| Cursos grupales bajo demanda | Publicación y venta desde la plataforma |
| Bot de WhatsApp automatizado | n8n + IA para respuestas y calificación |

## Flow de Onboarding (de Contacto a Presupuesto)

```mermaid
flowchart LR
    A[Contacto WhatsApp/Mail] --> B[Email automático con formulario]
    B --> C[Formulario: qué sabés / qué no / objetivos]
    C --> D[Cotizador genera presupuesto tentativo]
    D --> E[Agenda asesoría gratuita 30 min]
    E --> F[Entrevista personalizada]
    F --> G[Presupuesto final con temas + duración + costo]
    G --> H[Pago y comienzo del curso]
```

## Plan de Lanzamientos (Releases)

| Release | Timeline | Hipótesis a validar |
|---|---|---|
| **Beta** | Semana 1-2 | Landing + WhatsApp + asesorías manuales |
| **v1.0** | Semana 3-4 | Flow de onboarding + cotizador funcionando |
| **v1.5** | Mes 2-3 | Primer alumno pago + Instagram con contenido |
| **v2.0** | Mes 4-6 | Comunidad activa + newsletter + 1 profesor |
| **v3.0** | Mes 6-12 | Cursos grupales + automatizaciones |
