# Supuestos y dependencias — Fase 01

**Proyecto:** NEXORA ERP V6.0
**Estado:** BORRADOR — pendiente de aprobación humana

## 1. Supuestos tecnicos

| ID | Supuesto | Riesgo si es falso |
|---|---|---|
| SUP-01 | MariaDB 11.4 LTS InnoDB disponible y soportada | Bloqueo de Fase 4 |
| SUP-02 | Redis 7.x disponible para sesiones/colas/cache | Bloqueo de flujos que lo requieran |
| SUP-03 | Python 3.12 y Node 20 LTS soportados | Ajustar versiones |
| SUP-04 | Docker Compose v2 y Swarm disponibles | Ajustar modalidad |
| SUP-05 | Ollama local o API externa configurable | Ajustar Fase 56 |
| SUP-06 | Tesseract disponible para OCR | Ajustar Fase 44 |
| SUP-07 | MinIO disponible para archivos | Ajustar Fase 43 |
| SUP-08 | n8n disponible | Ajustar Fase 58 |
| SUP-09 | Prometheus/Grafana/Loki/Alertmanager disponibles | Ajustar Fase 73 |
| SUP-10 | GitHub Actions disponible para CI | Ajustar pipeline |

Accion Fase 1: verificar versiones soportadas y licencias antes de fijarlas (CA-08).

## 2. Dependencias regulatorias RD (NO VERIFICADAS)

| ID | Dependencia | Estado | Impacto |
|---|---|---|---|
| DEP-RD-01 | Certificado digital DGII | NO VERIFICADO | Bloquea Fase 17 |
| DEP-RD-02 | Acceso ambiente certificacion e-CF DGII | NO VERIFICADO | Bloquea Fase 17 |
| DEP-RD-03 | Normativa ITBIS/NCF vigente | NO VERIFICADO | Riesgo en Fase 17 |
| DEP-RD-04 | Ley 172-13 proteccion datos personales | NO VERIFICADO | Riesgo en modulos con datos personales |
| DEP-RD-05 | Codigo de Trabajo RD + TSS para nomina | NO VERIFICADO | Riesgo en Fases 38-39 |
| DEP-RD-06 | Proveedor autorizado firma electronica | DECISION ABIERTA DA-08 | Bloquea Fase 45 |
| DEP-RD-07 | Normativa tarjetas regalo (vencimiento legal) | NO VERIFICADO | Riesgo en Fase 24 |

Regla: ninguna fase que dependa de estas queda declarada cumplida hasta evidencia externa. Se marcan como BLOQUEADAS POR DEPENDENCIA EXTERNA.

## 3. Dependencias de decisiones abiertas

Ver decisiones-abiertas.md.
