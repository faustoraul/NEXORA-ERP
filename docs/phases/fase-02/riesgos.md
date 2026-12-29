# Riesgos — Fase 02

**Proyecto:** NEXORA ERP V6.0
**Estado:** BORRADOR — pendiente de aprobacion humana

| ID | Riesgo | Prob. | Impacto | Nivel | Mitigacion |
|---|---|---|---|---|---|
| R2-01 | Acoplamiento entre modulos del monolito | Media | Alto | Alto | Pruebas de arquitectura, revision de PR, ADR-001 |
| R2-02 | Fuga cruzada entre tenants por consulta sin filtro | Media | Critico | Alto | ADR-003, pruebas negativas, lint de repositorios |
| R2-03 | Docker socket montado en Traefik | Baja | Critico | Alto | Documentar riesgo, revisar en Fase 45/75, no exponer en backend |
| R2-04 | Traefik api.insecure=true en produccion | Media | Alto | Alto | Eliminar en prod, revisar en Fase 3/65 |
| R2-05 | Versiones sin pin hasta CA-08 | Alta | Medio | Medio | Completar CA-08 antes de Fase 4 |
| R2-06 | CI sin pruebas reales aun | Alta | Medio | Medio | Agregar pruebas en Fase 4+ |
| R2-07 | Falta de contratos API preliminares (CA2-04) | Alta | Medio | Medio | Generar en Fase 2 o Fase 3 |
| R2-08 | Decisiones DA-03/04/05 abiertas bloquean fases futuras | Media | Medio | Medio | Resolver antes de Fase 56/69/71 |
| R2-09 | Idioma ES-A con acentos/ñ en identificadores | Media | Medio | Medio | Regla ASCII en ADR-005 |
| R2-10 | Coste de infraestructura HA no estimado | Media | Medio | Medio | DA-12, validar en Fase 66+ |
