<<<<<<< HEAD
> **AVISO:** Dataset y organizacion ficticios. Ejercicio de laboratorio academico.
> Ver [DISCLAIMER.md](./DISCLAIMER.md) para informacion completa.

---

# RAT — Registro de Actividades de Tratamiento
## OMNISALUD S.A. | Ley 21.719 Chile

**Clasificacion:** CONFIDENCIAL — Uso exclusivo del Directorio  
**Autor:** Gonzalo Vega Batyi — Abogado GRC / Ciberseguridad / Proteccion de Datos  
**Norma aplicable:** Ley 21.719 (Proteccion de Datos Personales — Chile)  
**Dataset auditado:** omnisalud_clientes.csv — 20.000 registros (datos ficticios de laboratorio)  
**Fecha:** 19 de mayo de 2026  

---

## 1. INDICADORES CRITICOS

| Indicador | Valor | Estado |
|-----------|-------|--------|
| Total registros auditados | 20.000 | Revisado |
| Sin consentimiento valido | 16.046 (80.23%) | CRITICO |
| Doble infraccion (salud + patrimonial) | 16.046 (80.23%) | CRITICO |
| Datos sensibles (Patologia Cronica) | Todos los registros | ALTO |
| Exposicion maxima estimada | 20.000 UTM (Art. 48) | MAXIMO |

---

## 2. IDENTIFICACION DEL RESPONSABLE

**OMNISALUD S.A.** es el responsable del tratamiento de datos personales de sus
pacientes. La naturaleza del tratamiento es la prestacion de servicios de salud,
lo que implica el manejo de informacion de caracter sensible y confidencial,
sujeta a los estandares establecidos por la **Ley 21.719**.

---

## 3. CATEGORIAS DE DATOS Y TITULARES

| Campo | Tipo | Clasificacion Ley 21.719 |
|-------|------|--------------------------|
| Nombre_Completo | Identificativo | Dato Personal |
| ID_Interno | Identificativo | Dato Personal |
| Fecha_Nacimiento | Identificativo | Dato Personal |
| Patologia_Cronica | Salud | Dato Sensible (Art. 13) |
| Consentimiento_Firmado | Control | Base de Licitud (Art. 15) |
| Tiene_Cuenta_Corriente | Patrimonial | Dato Personal |
| Estado_Moroso | Patrimonial | Riesgo de Cruce Ilicito |
| Situacion_Habitacional | Patrimonial | Dato Personal |

**Agravante detectado:** La combinacion de datos de salud (Patologia_Cronica)
con datos patrimoniales (Estado_Moroso, Tiene_Cuenta_Corriente) constituye una
**doble infraccion** a la Ley 21.719.

---

## 4. BASE DE LICITUD — HALLAZGO CRITICO

### Art. 13 — Datos Sensibles de Salud (ALTO RIESGO)

El **Art. 13** de la Ley 21.719 clasifica el tratamiento de datos de salud
como **ALTO RIESGO** dado que:

- La informacion de salud es altamente sensible e impacta la vida personal y
  profesional de los pacientes.
- El acceso no autorizado puede generar danos irreparables.
- Se requieren medidas de seguridad y proteccion adicionales.

### Art. 15 — Licitud del Tratamiento (PRESUNCION DE ILEGALIDAD)

El **Art. 15** establece que el tratamiento de datos personales es **ilegal**
sin consentimiento valido del titular.

**Evidencia forense — omnisalud_clientes.csv:**

```
Total de registros auditados:      20.000
Sin consentimiento valido:         16.046
Tasa de ilegalidad presunta:       80.23%
```

**Conclusion juridica:** OMNISALUD S.A. opera bajo una **presuncion de ilegalidad**
en el tratamiento del 80.23% de su base de datos de pacientes.

---

## 5. TABLA DE RIESGOS

| N | Riesgo Identificado | Articulo | Probabilidad | Impacto | Nivel | UTM |
|---|---------------------|----------|:---:|:---:|:---:|:---:|
| 1 | Tratamiento de datos de salud sin consentimiento valido | Art. 13 + Art. 15 | Muy Alta | Critico | CRITICO | 20.000 |
| 2 | Cruce ilicito: datos de salud con datos patrimoniales | Art. 13 + Art. 15 | Muy Alta | Mayor | CRITICO | 20.000 |
| 3 | Ausencia de EIPD previa al tratamiento de datos sensibles | Art. 35 | Alta | Mayor | ALTO | 10.000 |
| 4 | Sin designacion de DPO formal | Art. 49 | Alta | Moderado | ALTO | 5.000 |
| 5 | Morosos vinculados a registros de salud sensibles | Art. 13 + Art. 15 | Alta | Mayor | ALTO | 10.000 |
| 6 | Transferencia de datos sin base de licitud | Art. 15 + Art. 16 | Media | Critico | ALTO | 15.000 |

**EXPOSICION LEGAL MAXIMA:** La Agencia de Proteccion de Datos Personales (APDP)
puede imponer multas de hasta **20.000 UTM** por infraccion grave (Art. 48, Ley 21.719).

---

## 6. PLAN DE REMEDIACION INMEDIATA

### Plazo Inmediato — 0 a 15 dias

- Suspender el tratamiento de datos sin base de licitud valida.
- Designar un Delegado de Proteccion de Datos (DPO) formalmente.
- Notificar al Directorio y Gerencia General sobre la situacion de riesgo.
- Iniciar consulta legal urgente con firma especializada en Ley 21.719.

### Plazo Corto — 16 a 30 dias

- Obtener consentimiento valido de los 16.046 titulares afectados.
- Separar fisicamente los datos de salud de los datos patrimoniales.
- Implementar cifrado de datos sensibles en la base de datos.
- Auditoria de accesos: identificar quien accedio a los datos y cuando.

### Plazo Medio — 31 a 60 dias

- Implementar sistema de gestion de consentimientos (Consent Management).
- Capacitar al 100% del personal en la Ley 21.719.
- Crear e implementar politica de privacidad y proteccion de datos.
- Establecer procedimiento formal de respuesta ante brechas de seguridad.

### Plazo Largo — 61 a 90 dias

- Realizar la EIPD completa (Evaluacion de Impacto en Proteccion de Datos).
- Auditoria interna de cumplimiento de la Ley 21.719.
- Certificacion del sistema de gestion de privacidad.
- Presentar informe de cumplimiento ante la APDP.

---

## 7. ESTANDARES APDP EXIGIDOS

| Estandar Exigido | Estado Actual | Accion Requerida |
|------------------|:---:|---|
| Consentimiento valido documentado | INCUMPLE | Obtener consent. de 16.046 titulares |
| Medidas de seguridad tecnica | Desconocido | Implementar cifrado y control de accesos |
| Registro de tratamiento (RAT) | ESTE DOC. | Formalizar y mantener actualizado |
| Designacion de DPO | INCUMPLE | Designar formalmente |
| EIPD para datos sensibles | INCUMPLE | Ejecutar evaluacion completa |
| Protocolo de brechas de seguridad | Desconocido | Crear procedimiento formal |

---

## 8. DECLARACION DE URGENCIA

Se exige al Directorio y a la Gerencia General adoptar las medidas de remediacion
detalladas en la Seccion 6 dentro de los plazos establecidos.
La inaccion constituira agravante en el procedimiento sancionatorio ante la APDP.

---

## Documentos Relacionados

- [DISCLAIMER.md](./DISCLAIMER.md) — Declaracion de laboratorio y datos ficticios
- [EIPD_OMNISALUD.docx](./EIPD_OMNISALUD.docx) — Evaluacion de Impacto completa
- [RAT_OMNISALUD_FINAL.txt](./RAT_OMNISALUD_FINAL.txt) — Version de texto del RAT

---

*Generado por el sistema multi-agente LangGraph + Groq (llama-3.3-70b-versatile)*  
*Gonzalo Vega Batyi — GRC / Ciberseguridad / Proteccion de Datos — Chile 2026*
=======
# 📋 RAT — Registro de Actividades de Tratamiento
## OMNISALUD S.A. | Ley 21.719 Chile


---

>>>>>>> a3bf1fb3934c67b9c7c6240232c999ba73ff27d0
