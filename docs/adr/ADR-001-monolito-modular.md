# ADR-001 — Monolito modular

**Estado:** Aceptado
**Fecha:** 2025-01-01
**Contexto:** NEXORA ERP V6.0 — Fase 02 (Arquitectura modular)
**Decisiones relacionadas:** DA-06

## Contexto

El mandato exige un monolito modular con presentacion, controladores, servicios, dominio, repositorios e infraestructura; eventos internos y futura extraccion de microservicios. Modalidad A (una PC con Compose) para el MVP.

## Decision

Se adopta un monolito modular con las siguientes capas:

- **presentacion**: controladores HTTP, schemas de entrada/salida, serializadores.
- **servicios**: logica de aplicacion, orquestacion, transacciones.
- **dominio**: entidades, reglas de negocio, eventos de dominio.
- **repositorios**: acceso a datos, consultas, mapeos.
- **infraestructura**: BD, Redis, MinIO, integraciones externas, correo, colas.

Los modulos se comunican por interfaces internas y eventos de dominio. No se permite acceso directo de un modulo a las tablas de otro modulo sin pasar por su servicio o repositorio.

## Consecuencias

- Positivas: despliegue simple, menor coste operativo, facilidad de pruebas, migracion futura a microservicios por modulo.
- Negativas: riesgo de acoplamiento si no se respetan las fronteras; requiere disciplina de revision.
- Mitigacion: pruebas de arquitectura (import-linter o equivalente) y revision en PR.

## Alternativas consideradas

- Microservicios desde el inicio: descartado por coste operativo y por modalidad A.
- Monolito sin capas: descartado por mantenibilidad y seguridad.
