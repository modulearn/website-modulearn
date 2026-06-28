# Módulo 11: Cadena de Valor

## Flujo completo del cliente

```mermaid
flowchart LR
    A[Instagram<br/>@modulearn360] --> L[Landing page]
    B[LaPlumaDiario<br/>banner / nota] --> L
    C[Influencers<br/>historia compartida] --> L
    D[Director Maimónides<br/>recomendación] --> L
    E[Referido de<br/>exalumno] --> L
    
    L --> F[Contacto<br/>WhatsApp / Email]
    F --> G[Envío info<br/>temario + precios]
    G --> H[Llamada de<br/>asesoría 30 min]
    H --> I{¿Conversión<br/>positiva?}
    I -->|Sí| J[Inicio del<br/>curso]
    I -->|No| K[Base de datos<br/>futuro contacto]
    J --> L[Encuesta de<br/>satisfacción]
    L --> M[Base de datos<br/>exalumnos]
    M --> N[Comunidad<br/>+ próximos cursos]
    K --> N
```

## Etapa 1: Adquisición (de la audiencia al lead)

| Sub-etapa | Descripción | Responsable | Tiempo estimado |
|-----------|-------------|-------------|-----------------|
| **Llegada a la landing** | Desde Instagram, LaPlumaDiario, influencers (historia), Maimónides (recomendación directa), o referido de exalumno | Canales de difusión | Variable |
| **Contacto inicial** | El prospecto escribe por WhatsApp o email desde la landing | Fundador | < 2h hábiles de respuesta |
| **Envío de info** | Se responde con temario completo del curso, duración sugerida, costos, y se propone agendar llamada de asesoría | Fundador | Una vez por prospecto |

## Etapa 2: Conversión (de lead a alumno)

| Sub-etapa | Descripción | Responsable | Tiempo |
|-----------|-------------|-------------|--------|
| **Llamada de asesoría (30 min)** | Siguiendo un guión estructurado (a desarrollar): conocer proyecto del alumno, personalizar módulos, definir horas, días, horarios, evaluar si necesita temas adicionales, presentar presupuesto final | Fundador | 30 min |
| **Cierre** | Si hay conversión positiva: confirmar precio, modalidad de pago, fecha de inicio | Fundador | Durante la llamada |
| **Pago** | Transferencia o Mercado Pago, antes del inicio del curso | Alumno | Antes de la clase 1 |

> **Nota:** el guión de la asesoría es un entregable pendiente. Debe incluir preguntas para diagnosticar nivel, proyecto, objetivos, disponibilidad y presupuesto.

## Etapa 3: Entrega (de alumno a cliente satisfecho)

| Sub-etapa | Descripción | Responsable | Tiempo |
|-----------|-------------|-------------|--------|
| **Clase 1** | Setup, IA + primeros pasos, entender cómo se traduce idea a código | Fundador | 2-3h |
| **Clase 2** | Research, estructura, contenido, prompt engineering | Fundador | 2-3h |
| **Clase 3** | Desarrollo completo con IA, componentes, formularios | Fundador | 2-3h |
| **Clase 4** | SEO, accesibilidad, publicación en hosting | Fundador | 2-3h |
| **Ajustes entre clases** | Corrección de material, respuesta a dudas por WhatsApp | Fundador | 15-30 min entre clases |

## Etapa 4: Post-entrega (de cliente a promotor)

| Sub-etapa | Descripción | Responsable | Tiempo |
|-----------|-------------|-------------|--------|
| **Encuesta de satisfacción** | Feedback del alumno sobre el curso, el profe y el resultado | Fundador | 30 min (diseño + análisis) |
| **Pase a base de datos** | El alumno se incorpora a la base de exalumnos con datos de contacto, curso tomado y preferencias | Fundador | 10 min |
| **Comunicación post-curso** | Newsletter con novedades, cursos avanzados, ofertas exclusivas para exalumnos | Fundador | Quincenal |
| **Comunidad** | Espacio (WhatsApp / Discord / Instagram) donde exalumnos comparten avances y se ayudan | Fundador + exalumnos | En construcción |
| **Nuevos cursos** | Oferta de cursos de continuación según demanda de la comunidad | Fundador | A demanda |

## Mapa de valor agregado por etapa

| Etapa | ¿Qué valor se agrega? | ¿Cómo se mide? |
|-------|----------------------|----------------|
| Adquisición | Contenido que educa y genera confianza, no solo promociona | Tasa de conversión landing → consulta |
| Conversión | Asesoría personalizada que elimina la ansiedad de compra | Tasa de conversión asesoría → curso |
| Entrega | Currícula a medida + acompañamiento humano + resultado concreto | NPS, web publicada, satisfacción |
| Post-entrega | Comunidad + continuidad + sentido de pertenencia | Tasa de recompra, referral rate |

## Guión de asesoría (pendiente de escribir)

Estructura sugerida:

1. **Presentación y contexto** (2 min) — quién soy, cómo funciona ModuLearn 360
2. **Diagnóstico del alumno** (10 min) — qué hace, qué necesita, nivel actual, proyecto concreto
3. **Personalización de la currícula** (8 min) — qué módulos del temario base aplican, qué agregar/sacar, horas estimadas
4. **Logística** (5 min) — disponibilidad horaria, días de clase, duración total
5. **Presupuesto** (3 min) — precio según horas + módulos, formas de pago
6. **Cierre** (2 min) — resumen, próximos pasos, responder dudas

## Tracking del pipeline (pendiente)

Para poder medir dónde se cae una venta o dónde prende, hace falta una herramienta que trackee todo el flujo:

| Herramienta posible | Costo | Estado |
|---------------------|-------|--------|
| Planilla manual (Google Sheets / Excel) | $0 | ✅ Mínimo viable inmediato |
| CRM gratuito (HubSpot, PipeDrive free) | $0 | 🟡 Configurar cuando haya volumen |
| Automatización + analytics | A futuro | 🔴 Cuando el volumen justifique la inversión |

**Campos mínimos a trackear en la planilla:**
- Fecha de primer contacto
- Canal de origen (IG, LaPluma, influencer, Maimónides, referido)
- ¿Recibió info del curso? ✅/❌
- ¿Agendó asesoría? ✅/❌
- ¿Asistió a la asesoría? ✅/❌
- ¿Se convirtió en alumno? ✅/❌ (si no, motivo)
- Curso tomado / horas / precio
- Encuesta de satisfacción (NPS)
- ¿Recomendó a alguien? ✅/❌
- ¿Compró otro curso? ✅/❌

> Implementar desde el día 1, aunque sea en una planilla manual. Los datos del primer trimestre son oro para iterar.

---
*Este módulo se alimenta de la información proporcionada por el fundador en la fase de diseño de la solución.*
