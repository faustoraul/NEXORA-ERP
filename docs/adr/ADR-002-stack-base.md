# ADR-002 — Stack base

**Estado:** Aceptado
**Fecha:** 2025-01-01
**Contexto:** NEXORA ERP V6.0 — Fase 02
**Decisiones relacionadas:** DA-01, DA-02, DA-06

## Contexto

Se requiere fijar el stack tecnologico del MVP. El mandato exige Python Flask, React TypeScript Vite Tailwind, MariaDB 11.4 LTS InnoDB, SQLAlchemy Alembic, Redis Celery, IndexedDB Service Workers PWA, Socket.IO, n8n, MinIO, Tesseract, Ollama o API configurable, Nginx/Traefik, Docker Compose y Swarm, Portainer, Tailscale/WireGuard, Prometheus Grafana Alertmanager Loki, GitHub Actions, Pytest Vitest Playwright.

## Decision

| Componente | Version | Licencia | Fuente |
|---|---|---|---|
| Python | 3.12 | PSF-2.0 | python.org |
| Flask | PENDIENTE verificar | BSD-3-Clause | flask.palletsprojects.com |
| SQLAlchemy | PENDIENTE verificar | MIT | sqlalchemy.org |
| Alembic | PENDIENTE verificar | MIT | alembic.sqlalchemy.org |
| MariaDB | 11.4.x LTS | GPLv2 | mariadb.org |
| Redis | 7.x | BSD-3 (<=7.2) / RSAL+SSPL (>=7.4) | redis.io |
| Celery | PENDIENTE verificar | BSD-3-Clause | docs.celeryq.dev |
| Node | 20 LTS | MIT | nodejs.org |
| React | PENDIENTE verificar | MIT | react.dev |
| TypeScript | PENDIENTE verificar | Apache 2.0 | typescriptlang.org |
| Vite | PENDIENTE verificar | MIT | vitejs.dev |
| Tailwind | PENDIENTE verificar | MIT | tailwindcss.com |
| Traefik | PENDIENTE verificar | MIT | traefik.io |
| Docker Compose | v2 | Apache 2.0 | docs.docker.com |
| Pytest | PENDIENTE verificar | MIT | pytest.org |
| Vitest | PENDIENTE verificar | MIT | vitest.dev |
| Playwright | PENDIENTE verificar | Apache 2.0 | playwright.dev |

**Nota:** las versiones exactas de cada dependencia se fijan en `pyproject.toml` y `package.json` tras verificar licencias y soporte (CA-08). No se fija ninguna version en codigo hasta tener fuente, fecha y responsable.

## Consecuencias

- Positivas: stack coherente con el mandato, ecosistema maduro, licencias verificables.
- Negativas: Redis >= 7.4 cambia licencia; MinIO AGPLv3; n8n no OSI; Grafana/Loki AGPLv3; Vault >= 3.1 BUSL. Requieren decision humana (ver verificacion-versiones.md).
- Mitigacion: evaluar alternativas (Valkey para Redis, OpenBao para Vault) antes de fijar.

## Alternativas consideradas

- PostgreSQL en lugar de MariaDB: descartado por mandato explicito ("No sustituir MariaDB sin autorizacion").
- Nginx en lugar de Traefik: descartado por DA-02.
