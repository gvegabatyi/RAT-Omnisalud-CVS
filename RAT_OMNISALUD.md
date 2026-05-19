# 📋 RAT — Registro de Actividades de Tratamiento
## OMNISALUD S.A. | Ley 21.719 Chile

> **Clasificación:** `CONFIDENCIAL`  
> **Autor:** Gonzalo Vega Batyi — Abogado GRC / Ciberseguridad / Protección de Datos  
> **Norma aplicable:** Ley 21.719 (Protección de Datos Personales — Chile)  
> **Dataset auditado:** `omnisalud_clientes.csv` — 20.000 registros  
> **Fecha:** 19 de mayo de 2026  

---

## ⚠️ INDICADORES CRÍTICOS

| Indicador | Valor | Estado |
|-----------|-------|--------|
| Total registros auditados | 20.000 | 🔵 Revisado |
| Sin consentimiento válido | 16.046 (80.23%) | 🔴 CRÍTICO |
| Doble infracción (salud + patrimonial) | 16.046 | 🔴 CRÍTICO |
| Datos sensibles (Patología Crónica) | Todos los registros | 🟠 ALTO |
| Exposición máxima estimada | 20.000 UTM (Art. 48) | ☠️ MÁXIMO |

---

## 1. IDENTIFICACIÓN DEL RESPONSABLE

**OMNISALUD S.A.** es el responsable del tratamiento de datos personales de sus pacientes. La naturaleza del tratamiento es la prestación de servicios de salud, lo que implica el manejo de información sensible y confidencial bajo los estándares establecidos por la **Ley 21.719**.

---

## 2. CATEGORÍAS DE DATOS Y TITULARES

Los registros procesados contienen las siguientes categorías de datos:

| Campo | Tipo | Clasificación Ley 21.719 |
|-------|------|--------------------------|
| `Nombre_Completo` | Identificativo | Dato Personal |
| `ID_Interno` | Identificativo | Dato Personal |
| `Fecha_Nacimiento` | Identificativo | Dato Personal |
| `Patologia_Cronica` | Salud | **Dato Sensible (Art. 13)** |
| `Consentimiento_Firmado` | Control | Base de Licitud (Art. 15) |
| `Tiene_Cuenta_Corriente` | Patrimonial | Dato Personal |
| `Estado_Moroso` | Patrimonial | **Riesgo de Cruce Ilícito** |
| `Situacion_Habitacional` | Patrimonial | Dato Personal |

> 🚨 **Agravante detectado:** La combinación de datos de salud (`Patologia_Cronica`) con datos patrimoniales (`Estado_Moroso`, `Tiene_Cuenta_Corriente`) constituye una **doble infracción** a la Ley 21.719.

---

## 3. BASE DE LICITUD — HALLAZGO CRÍTICO

### Art. 13 — Datos Sensibles de Salud (ALTO RIESGO)

El **Art. 13** de la Ley 21.719 clasifica el tratamiento de datos de salud como **ALTO RIESGO** por:

- La información de salud es altamente sensible e impacta la vida personal y profesional de los pacientes.
- El acceso no autorizado puede generar daños **irreparables**.
- Se requieren medidas de seguridad y protección adicionales.

### Art. 15 — Licitud del Tratamiento (PRESUNCIÓN DE ILEGALIDAD)

El **Art. 15** establece que el tratamiento de datos personales es **ilegal** sin consentimiento válido del titular.

```
📊 EVIDENCIA FORENSE:
   ├── Total registros: 20.000
   ├── Sin consentimiento válido: 16.046
   └── Tasa de ilegalidad presunta: 80.23%
```

> **Conclusión jurídica:** OMNISALUD S.A. opera bajo una **presunción de ilegalidad** en el tratamiento del 80.23% de su base de datos de pacientes.

---

## 4. EVALUACIÓN DE RIESGO Y SANCIÓN

### Tabla de Riesgos

| # | Riesgo | Artículo Infringido | Probabilidad | Impacto | Nivel | Sanción Est. (UTM) |
|---|--------|---------------------|:---:|:---:|:---:|:---:|
| 1 | Tratamiento sin consentimiento de datos de salud | Art. 13 + Art. 15 | Muy Alta | Crítico | 🔴 CRÍTICO | 20.000 |
| 2 | Cruce ilícito: datos salud + patrimoniales | Art. 13 + Art. 15 | Muy Alta | Mayor | 🔴 CRÍTICO | 20.000 |
| 3 | Ausencia de EIPD previa al tratamiento | Art. 35 | Alta | Mayor | 🔴 ALTO | 10.000 |
| 4 | Sin designación de DPO formal | Art. 49 | Alta | Moderado | 🟠 ALTO | 5.000 |
| 5 | Morosos vinculados a datos de salud | Art. 13 + Art. 15 | Alta | Mayor | 🔴 ALTO | 10.000 |
| 6 | Transferencia de datos sin consentimiento | Art. 15 + Art. 16 | Media | Crítico | 🟠 ALTO | 15.000 |

### Exposición Legal Máxima

> ☠️ **RIESGO CRÍTICO:** La exposición máxima estimada ante la **Agencia de Protección de Datos Personales (APDP)** asciende a **20.000 UTM** por infracción grave (Art. 48, Ley 21.719). El impacto reputacional podría comprometer la viabilidad operacional de OMNISALUD S.A.

---

## 5. PLAN DE REMEDIACIÓN INMEDIATA

### ⏱️ Plazo Inmediato — 15 días

- [ ] Suspender el tratamiento de datos sin base de licitud válida
- [ ] Designar un **Delegado de Protección de Datos (DPO)** formal
- [ ] Notificar al Directorio y Gerencia General sobre la situación de riesgo
- [ ] Iniciar consulta legal urgente con firma especializada

### 📅 Plazo Corto — 30 días

- [ ] Obtener consentimiento válido de los 16.046 titulares afectados
- [ ] Separar físicamente los datos de salud de los datos patrimoniales
- [ ] Implementar cifrado de datos sensibles en base de datos
- [ ] Auditoría de accesos al sistema (quién accedió a los datos y cuándo)

### 🔧 Plazo Medio — 60 días

- [ ] Implementar sistema de gestión de consentimientos (Consent Management)
- [ ] Capacitar al 100% del personal en Ley 21.719
- [ ] Crear e implementar política de privacidad y protección de datos
- [ ] Establecer procedimiento de respuesta ante brechas de seguridad

### ✅ Plazo Largo — 90 días

- [ ] Realizar **EIPD completa** (Evaluación de Impacto en Protección de Datos)
- [ ] Auditoría interna de cumplimiento Ley 21.719
- [ ] Certificación del sistema de gestión de privacidad
- [ ] Presentación de informe de cumplimiento ante la APDP

---

## 6. ESTÁNDARES APDP EXIGIDOS

Para evitar multas de hasta **20.000 UTM**, la APDP exige:

| Estándar | Estado Actual | Acción Requerida |
|----------|:---:|---|
| Consentimiento válido documentado | ❌ INCUMPLE | Obtener consentimiento de 16.046 titulares |
| Medidas de seguridad técnica | ❌ Desconocido | Implementar cifrado y control de accesos |
| Registro de tratamiento (RAT) | ⚠️ ESTE DOCUMENTO | Formalizar y mantener actualizado |
| Designación de DPO | ❌ INCUMPLE | Designar formalmente |
| EIPD para datos sensibles | ❌ INCUMPLE | Ejecutar evaluación completa |
| Procedimiento de brechas | ❌ Desconocido | Crear protocolo formal |

---

## 7. DECLARACIÓN DE URGENCIA

> **SE EXIGE AL DIRECTORIO Y GERENCIA GENERAL:**  
> Adoptar las medidas de remediación dentro de los plazos establecidos.  
> La **inacción** constituirá **agravante** en el procedimiento sancionatorio ante la APDP.

---

## 📎 Documentos Relacionados

- [`EIPD_OMNISALUD.docx`](./EIPD_OMNISALUD.docx) — Evaluación de Impacto completa
- [`omnisalud_clientes.csv`](../INGESTA_ANTECEDENTES/omnisalud_clientes.csv) — Dataset auditado
- [`brain_multiagente_21719.py`](../agente%20langgraph/brain_multiagente_21719.py) — Motor LangGraph de auditoría

---

*Generado por el sistema multi-agente LangGraph + Groq (llama-3.3-70b-versatile)*  
*© 2026 Gonzalo Vega Batyi — GRC / Ciberseguridad / Protección de Datos*
