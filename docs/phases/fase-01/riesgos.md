# Registro de riesgos — Fase 01

**Proyecto:** NEXORA ERP V6.0
**Estado:** BORRADOR — pendiente de aprobación humana

| ID | Riesgo | Prob. | Impacto | Nivel | Mitigacion |
|---|---|---|---|---|---|
| R-01 | Fuga cruzada entre tenants | Media | Critico | Alto | Tenant derivado del contexto autenticado, pruebas negativas (7, 77) |
| R-02 | Docker socket montado en backend publico | Baja | Critico | Alto | Servicio administrativo aislado, nunca en backend (45, 75) |
| R-03 | Cumplimiento DGII no verificado | Alta | Critico | Alto | Bloqueo de Fase 17 hasta certificado y ambiente de certificacion |
| R-04 | Prompt injection en IA | Media | Alto | Alto | Herramientas limitadas, aprobacion humana (27, 86) |
| R-05 | Manipulacion de POS offline | Media | Alto | Alto | IDs unicos, validacion servidor, limites (30, 76) |
| R-06 | Secretos filtrados en repo | Media | Critico | Alto | Gitleaks, Vault/OpenBao, rotacion (61, 69, 70) |
| R-07 | Backup no restaurable | Media | Critico | Alto | Pruebas de restauracion, 3-2-1, inmutable (33, 34, 71, 84) |
| R-08 | Dependencia de proveedor de firma electronica | Alta | Medio | Medio | DECISION ABIERTA DA-08 |
| R-09 | Normativa laboral RD no validada | Alta | Alto | Alto | Parametrizable + validacion legal externa (38, 39) |
| R-10 | HA mal implementada (creer que Compose = HA) | Media | Alto | Alto | Documentar limites, no declarar HA sin prueba (66-74) |
| R-11 | Licencias de componentes no verificadas | Media | Medio | Medio | Verificar antes de fijar versiones (CA-08) |
| R-12 | Coste de IA/OCR sin control | Media | Medio | Medio | Cuotas por empresa, limites (36) |
| R-13 | Enumeracion de usuarios / fuerza bruta | Media | Medio | Medio | Rate limit distribuido, deteccion por cuenta/IP (15, 56) |
| R-14 | Webhook replay | Media | Alto | Alto | Firma + proteccion replay (26) |
| R-15 | Fraude interno con doble aprobacion ausente | Media | Alto | Alto | Segregacion de funciones, doble aprobacion (35, 78) |
| R-16 | Decisiones abiertas bloquean fases tempranas | Alta | Medio | Medio | Resolver DA-01..DA-06 antes de Fase 4 |
| R-17 | Requisitos ambiguos en modulos sectoriales | Alta | Medio | Medio | Priorizar MVP, posponer sectoriales |
| R-18 | Estimacion 19 meses no reestimada | Alta | Medio | Medio | Reestimar tras Fase 1 con equipo real |
| R-19 | Falta de equipo/roles definidos | Alta | Alto | Alto | DA-12 |
| R-20 | Dependencia de un solo proveedor de IA | Media | Medio | Medio | API configurable + Ollama |
| R-21 | Coste de infraestructura HA subestimado | Media | Medio | Medio | Presupuesto separado, validar en Fase 66+ |
| R-22 | Pruebas de carga sin objetivos acordados | Alta | Medio | Medio | DA-13 |
| R-23 | Evidencia de fase no registrada | Media | Medio | Medio | Checklist obligatorio |
| R-24 | Cambios de normativa RD durante desarrollo | Media | Alto | Alto | Parametrizar, validar legalmente |
| R-25 | Confusion entre Compose y HA | Media | Alto | Alto | Documentar limites, no declarar HA sin prueba |
