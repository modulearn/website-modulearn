# Planilla de Tracking — Pipeline ModuLearn 360

*Formato: Google Sheets | Dueño: Matías Macri*
*Campos mínimos para rastrear cada lead desde el primer contacto*

---

## Hoja 1: Pipeline

| # | Fecha contacto | Nombre | Proyecto | Origen | Info enviada | Formulario completado | Asesoría agendada | Fecha asesoría | Asistió | Conversión | Curso contratado | Precio | Motivo no conversión | NPS | Referral? | Notas |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | | | | | ✅/❌ | ✅/❌ | ✅/❌ | | ✅/❌ | ✅/❌ | Individual/Grupal/— | $ | | /10 | Sí/No | |

### Diccionario de columnas

| Columna | Valores posibles | Notas |
|---------|-----------------|-------|
| **Origen** | Instagram / LinkedIn / LaPlumaDiario / Referido / GCBA / Maimónides / Otro | Obligatorio para saber qué canal funciona |
| **Info enviada** | ✅ / ❌ | Si se le mandó info de la landing o brochure |
| **Form completado** | ✅ / ❌ | Si llenó el form de 7 preguntas |
| **Asesoría agendada** | ✅ / ❌ | Si se agendó llamada |
| **Asistió** | ✅ / ❌ | Si efectivamente se presentó a la asesoría |
| **Conversión** | ✅ / ❌ | Si contrató el curso |
| **Curso contratado** | Individual / Grupal / — | Tipo de curso |
| **Precio** | $ | Monto acordado |
| **Motivo no conversión** | Precio / Tiempo / No convenció / Lejos / Ya encontró otro / No responde / Otro | Clave para detectar patrones |
| **NPS** | 0-10 | Que tan satisfecho (se mide post-curso) |
| **Referral?** | Sí / No | Si recomendó o vino por recomendación |

### Fórmulas útiles

- **Tasa de conversión:** `=CONTAR.SI(G2:G100;"✅") / CONTARA(A2:A100)`
- **Tasa de asistencia:** `=CONTAR.SI(I2:I100;"✅") / CONTAR.SI(H2:H100;"<>")`
- **Cupos vendidos:** `=CONTAR.SI(J2:J100;"✅")`
- **Lead por origen:** `=CONTAR.SI(D2:D100;"Instagram")`

---

## Hoja 2: Alumnos activos

| # | Nombre | Proyecto | Curso | Clases totales | Clases dadas | Próxima clase | Precio | Pagado? | Fecha inicio | Fecha fin | NPS | Testimonial? |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | | | Individual | 4 | 2 | | $ | ✅/❌ | | | /10 | ✅/❌ |

---

## Hoja 3: Finanzas

| Mes | Ingresos | Egresos | Dominio | Canva Pro | CapCut Pro | Otros | Neto | Alumnos nuevos | Alumnos totales |
|-----|----------|---------|---------|-----------|------------|-------|------|----------------|-----------------|
| Jul | | | | | | | | | |
| Ago | | | | | | | | | |

---

## Hoja 4: KPIs

| Indicador | Fórmula | Jul | Ago | Sep |
|-----------|---------|-----|-----|-----|
| Leads nuevos | =CONTARA(Pipeline!A:A)-1 | | | |
| Tasa conversión | =Pipeline conversiones / leads | | | |
| Ticket promedio | =PROMEDIO(Pipeline!L:L) | | | |
| Ingreso mensual | =Finanzas!B2 | | | |
| Costo fijo mensual | =SUMA(Finanzas!C2:G2) | | | |
| Margen neto | =Ingresos - Costos | | | |
| Alumnos activos | =CONTARA(Alumnos!A:A)-1 | | | |
| NPS promedio | =PROMEDIO(Pipeline!N:N) | | | |
| Tasa de referral | =CONTAR.SI(Pipeline!O:O;"Sí") / leads | | | |

---

## Configuración recomendada

1. Crear un Google Sheets con 4 hojas (Pipeline / Alumnos / Finanzas / KPIs)
2. Bloquear celdas de fórmulas (para no pisarlas)
3. Compartir con nadie (uso personal)
4. Actualizar cada vez que haya un evento (nuevo lead, asesoría, pago, clase)
