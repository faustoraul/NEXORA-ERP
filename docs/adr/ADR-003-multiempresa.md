# ADR-003 — Multiempresa y multisucursal

**Estado:** Aceptado
**Fecha:** 2025-01-01
**Contexto:** NEXORA ERP V6.0 — Fase 02
**Decisiones relacionadas:** RNF-S07, R-01

## Contexto

El sistema es SaaS multiempresa. El mandato exige: derivar tenant del contexto autenticado, nunca confiar en el recibido del cliente; comprobar relaciones cruzadas, cache, archivos, tareas y exportaciones; pruebas negativas de aislamiento tenant en API, workers, cache, archivos, IA y reportes.

## Decision

- Cada tabla de negocio incluye `empresa_id` (tenant) y `sucursal_id` cuando aplique.
- El tenant se deriva del contexto autenticado (token/sesion), nunca de un parametro del cliente.
- Los indices son compuestos con `empresa_id` como primera columna.
- Las consultas de repositorio aplican filtro de tenant obligatorio.
- Los archivos en MinIO se organizan por prefijo `empresa/{empresa_id}/...`.
- Las tareas Celery reciben `empresa_id` en el contexto y lo validan.
- La cache Redis usa prefijos por tenant.
- Las exportaciones y reportes filtran por tenant en servidor.
- La IA recibe solo contexto del tenant autenticado.

## Consecuencias

- Positivas: aislamiento verificable, pruebas negativas posibles.
- Negativas: disciplina obligatoria en cada consulta; riesgo de olvido.
- Mitigacion: pruebas negativas de aislamiento en CI; revision de PR; lint de repositorios.

## Alternativas consideradas

- Base de datos por tenant: descartado por coste operativo en modalidad A.
- Esquema por tenant: descartado por complejidad de migraciones.
