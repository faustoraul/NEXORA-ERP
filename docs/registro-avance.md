# Registro de avance — NEXORA ERP V6.0

| Fase | Nombre | Estado | Evidencia | Fecha | Aprobado por |
|---|---|---|---|---|---|
| 01 | Análisis de requisitos | APROBADA | docs/phases/fase-01/ | (fecha) | Humano (A1) |
| 02 | Arquitectura modular | NO INICIADA | — | — | — |

## Bloqueos activos
- Fase 17: BLOQUEADA por DEP-RD-01, DEP-RD-02 (certificado y ambiente e-CF DGII declarados por usuario, pendiente evidencia documental).
- Fase 45: BLOQUEADA por DA-08 (proveedor firma electronica declarado, pendiente especificar).
- Fase 38-39: RIESGO por DEP-RD-05 (normativa laboral RD declarada, pendiente evidencia documental).
- Fases 2-4: BLOQUEADAS por DA-18 (repo destino).

## Decisiones resueltas
- DA-01: Python 3.12, Node 20 LTS, MariaDB 11.4.x LTS, Redis 7.x (aprobado B1).
- DA-02: Traefik como entrada principal (aprobado DA02).
- DA-06: Modalidad A — una PC con Docker Compose para MVP (aprobado).
- DA-10: Idioma ES — todo en espanol (aprobado; pendiente confirmar variante ES-A vs ES-B).
- DA-17: Flujo Git Trunk-based con ramas cortas, main protegida, PR obligatorio, CI en cada PR (aprobado).
- DA-07: Declarado SI por usuario — pendiente evidencia documental.
- DA-08: Declarado por usuario — pendiente especificar proveedor.
- DA-09: Declarado por usuario — pendiente especificar MVP vs posterior.

## Decisiones abiertas que bloquean avance
- DA-18: Repo Git destino -> Fase 2.
- DA-12: Presupuesto/plazo/equipo -> planificacion.
- Variante de DA-10: ES-A (ES total) vs ES-B (ES hibrido) -> pendiente confirmar.

## CA-08 Verificacion de versiones
Estado: EN PROGRESO — fuentes oficiales propuestas, pendiente validacion humana.
