# ADR-004 — Traefik como entrada principal

**Estado:** Aceptado
**Fecha:** 2025-01-01
**Contexto:** NEXORA ERP V6.0 — Fase 02
**Decisiones relacionadas:** DA-02

## Contexto

Se requiere una entrada principal para el MVP (modalidad A, una PC con Compose) con capacidad de crecer a Swarm (modalidad C) en fases posteriores.

## Decision

Se adopta **Traefik** como entrada principal.

- Traefik se configura por etiquetas en Docker Compose.
- TLS 1.2/1.3, HSTS tras validar HTTPS.
- Redireccion HTTP -> HTTPS en produccion.
- Limites de tamano y tiempo.
- WebSockets soportados (Socket.IO).
- En Swarm futuro, Traefik usa proveedor Swarm sin cambiar la configuracion de negocio.

## Consecuencias

- Positivas: integracion nativa con Docker y Swarm, configuracion declarativa, menos friccion al migrar a C.
- Negativas: menos familiar para equipos acostumbrados a Nginx; requiere aprender etiquetas.
- Mitigacion: documentar configuracion en `infrastructure/networking/`.

## Alternativas consideradas

- Nginx: descartado por DA-02; requiere mas configuracion manual para Swarm.
