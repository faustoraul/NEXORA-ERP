# Registro de avance — NEXORA ERP V6.0

| Fase | Nombre | Estado | Evidencia | Fecha | Aprobado por |
|---|---|---|---|---|---|
| 01 | Análisis de requisitos | APROBADA | docs/phases/fase-01/ | 2025-01-01 | Humano (A1) |
| 02 | Arquitectura modular | APROBADA | docs/phases/fase-02/ | 2025-01-01 | Humano |
| 03 | Configuración Docker | NO INICIADA | — | — | — |

## Bloqueos activos
- Fase 17: BLOQUEADA por DEP-RD-01, DEP-RD-02 (certificado y ambiente e-CF DGII declarados por usuario, pendiente evidencia documental).
- Fase 45: BLOQUEADA por DA-08 (proveedor firma electronica declarado, pendiente especificar).
- Fase 38-39: RIESGO por DEP-RD-05 (normativa laboral RD declarada, pendiente evidencia documental).

## Decisiones resueltas
- DA-01: Python 3.12, Node 20 LTS, MariaDB 11.4.x LTS, Redis 7.x.
- DA-02: Traefik como entrada principal.
- DA-06: Modalidad A — una PC con Docker Compose para MVP.
- DA-10: Idioma ES-A — todo en espanol, incluidos identificadores tecnicos.
- DA-17: Flujo Git Trunk-based con ramas cortas.
- DA-18: Repo https://github.com/faustoraul/NEXORA-ERP.git, rama main.
- DA-07: Declarado SI por usuario — pendiente evidencia documental.
- DA-08: Declarado por usuario — pendiente especificar proveedor.
- DA-09: Declarado por usuario — pendiente especificar MVP vs posterior.

## Decisiones abiertas
- DA-12: Presupuesto/plazo/equipo -> planificacion.
- DA-03: Proveedor IA MVP (Ollama vs API) -> Fase 56.
- DA-04: Gestor secretos (OpenBao vs Vault) -> Fase 69-70.
- DA-05: Estrategia BD HA (Galera vs replica) -> Fase 71-72.
- DA-13: Objetivos de rendimiento -> Fase 63.
- DA-14: RPO/RTO -> Fases 64, 84.
- DA-15: Umbral cobertura pruebas -> transversal.
- DA-16: Objetivo accesibilidad -> transversal.

## CA-08 Verificacion de versiones
Estado: EN PROGRESO — fuentes oficiales propuestas, pendiente validacion humana.
