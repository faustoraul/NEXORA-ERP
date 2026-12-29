# Decisiones abiertas — Fase 01

**Proyecto:** NEXORA ERP V6.0
**Estado:** BORRADOR — pendiente de resolucion humana

| ID | Decision | Opciones | Impacto | Responsable | Estado |
|---|---|---|---|---|---|
| DA-01 | Version exacta Python/Node/MariaDB/Redis | Proponer 3.12 / 20 LTS / 11.4.x / 7.x | Fijar en Fase 2-4 | Humano | ABIERTA |
| DA-02 | Entrada principal: Traefik vs Nginx | Traefik (Swarm-friendly) vs Nginx | Fase 3, 70 | Humano | ABIERTA |
| DA-03 | Proveedor IA MVP: Ollama local vs API externa | Ollama vs API configurable | Fase 56 | Humano | ABIERTA |
| DA-04 | Gestor de secretos: OpenBao vs Vault | OpenBao (fork) vs Vault | Fase 69-70 | Humano | ABIERTA |
| DA-05 | Estrategia BD HA: Galera 3 nodos vs primaria-replica + failover | Galera vs replica controlada | Fase 71-72 | Humano | ABIERTA |
| DA-06 | Modalidad objetivo MVP: A o C desde diseno | A con Compose vs C desde diseno | Fases 1-65 | Humano | ABIERTA |
| DA-07 | Certificado DGII y ambiente e-CF | Disponible vs no disponible | Fase 17 | Humano | ABIERTA |
| DA-08 | Proveedor firma electronica | Propio vs autorizado | Fase 45 | Humano | ABIERTA |
| DA-09 | Nomina RD en MVP o parametrizable | MVP vs posterior | Fases 38-39 | Humano | ABIERTA |
| DA-10 | Idioma codigo/commits vs docs/UI | ES todo vs EN codigo + ES docs/UI | Transversal | Humano | ABIERTA |
| DA-11 | Formato de evidencia por fase | Propuesta vs plantilla propia | Transversal | Humano | ABIERTA |
| DA-12 | Presupuesto/plazo MVP y equipo | - | Planificacion | Humano | ABIERTA |
| DA-13 | Objetivos de rendimiento (RNF-P01..P05) | Propuestas | Fase 63 | Humano | ABIERTA |
| DA-14 | RPO/RTO por modalidad | - | Fases 64, 84 | Humano | ABIERTA |
| DA-15 | Umbral de cobertura de pruebas | - | Transversal | Humano | ABIERTA |
| DA-16 | Objetivo accesibilidad (WCAG 2.1 AA?) | - | Transversal | Humano | ABIERTA |
| DA-17 | Estructura de repo y flujo Git | Trunk-based vs GitFlow | Fase 1-2 | Humano | ABIERTA |
| DA-18 | Repositorio Git destino y politica de ramas | - | Fase 2 | Humano | ABIERTA |

Regla: ninguna decision abierta se resuelve por invencion. Si una fase depende de una DA no resuelta, se marca BLOQUEADA POR DECISION ABIERTA.

## Bloqueos por DA

- DA-01, DA-02, DA-06 -> bloquean Fase 2-4.
- DA-07 -> bloquea Fase 17.
- DA-08 -> bloquea Fase 45.
