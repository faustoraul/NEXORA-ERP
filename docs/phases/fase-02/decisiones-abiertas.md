# Decisiones abiertas — Fase 02

**Proyecto:** NEXORA ERP V6.0
**Estado:** BORRADOR — pendiente de resolucion humana

## Decisiones resueltas en Fase 2

| ID | Decision | Valor |
|---|---|---|
| DA-01 | Versiones base | Python 3.12, Node 20 LTS, MariaDB 11.4.x LTS, Redis 7.x |
| DA-02 | Entrada principal | Traefik |
| DA-06 | Modalidad MVP | A — una PC con Docker Compose |
| DA-10 | Idioma | ES-A — todo en espanol, incluidos identificadores tecnicos |
| DA-17 | Flujo Git | Trunk-based con ramas cortas |
| DA-18 | Repo Git | https://github.com/faustoraul/NEXORA-ERP.git, rama main |

## Decisiones abiertas que afectan Fase 2 y siguientes

| ID | Decision | Impacto | Estado |
|---|---|---|---|
| DA-03 | Proveedor IA MVP (Ollama vs API) | Fase 56 | ABIERTA |
| DA-04 | Gestor secretos (OpenBao vs Vault) | Fase 69-70 | ABIERTA |
| DA-05 | Estrategia BD HA (Galera vs replica) | Fase 71-72 | ABIERTA |
| DA-12 | Presupuesto/plazo/equipo | Planificacion | ABIERTA |
| DA-13 | Objetivos de rendimiento | Fase 63 | ABIERTA |
| DA-14 | RPO/RTO | Fases 64, 84 | ABIERTA |
| DA-15 | Umbral cobertura pruebas | Transversal | ABIERTA |
| DA-16 | Objetivo accesibilidad | Transversal | ABIERTA |
| DA-07 | Certificado DGII y ambiente e-CF | Fase 17 | DECLARADO SI — pendiente evidencia documental |
| DA-08 | Proveedor firma electronica | Fase 45 | DECLARADO — pendiente especificar |
| DA-09 | Nomina RD en MVP o posterior | Fases 38-39 | DECLARADO — pendiente especificar |

## Regla

Ninguna decision abierta se resuelve por invencion. Si una fase depende de una DA no resuelta, se marca BLOQUEADA POR DECISION ABIERTA.
