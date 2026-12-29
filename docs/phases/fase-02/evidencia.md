# Evidencia — Fase 02

**Proyecto:** NEXORA ERP V6.0
**Fase:** 02 / 90 — Arquitectura modular
**Estado:** BORRADOR — pendiente de aprobacion humana

## Commits

| Commit | Mensaje | Fecha |
|---|---|---|
| 84010f7 | Fase 01: analisis de requisitos y artefactos iniciales | (fecha) |
| 0200d3c | Fase 02: arquitectura modular, ADRs, esqueleto backend/frontend, compose dev, CI | (fecha) |

## Archivos creados en Fase 02

| Archivo | Proposito |
|---|---|
| docs/adr/ADR-001-monolito-modular.md | Decision de monolito modular |
| docs/adr/ADR-002-stack-base.md | Stack tecnologico base |
| docs/adr/ADR-003-multiempresa.md | Aislamiento multiempresa |
| docs/adr/ADR-004-traefik-entrada.md | Traefik como entrada |
| docs/adr/ADR-005-idioma-es.md | Idioma ES-A |
| backend/pyproject.toml | Metadatos y dependencias backend (sin pin hasta CA-08) |
| backend/app/__init__.py | Paquete raiz |
| backend/app/presentacion/__init__.py | Capa presentacion |
| backend/app/servicios/__init__.py | Capa servicios |
| backend/app/dominio/__init__.py | Capa dominio |
| backend/app/repositorios/__init__.py | Capa repositorios |
| backend/app/infraestructura/__init__.py | Capa infraestructura |
| frontend/package.json | Esqueleto frontend (versiones PENDIENTE_VERIFICAR) |
| .env.example | Variables de entorno sin secretos |
| docker-compose.dev.yml | Compose dev minimo con Traefik, MariaDB, Redis |
| .github/workflows/ci.yml | Pipeline CI esqueleto |
| .gitignore | Ignorados de Git |
| .gitattributes | Normalizacion LF/CRLF |

## Verificaciones ejecutadas

| Verificacion | Resultado |
|---|---|
| git status en NEXORA ERP | working tree clean |
| git log --oneline -3 | 0200d3c, 84010f7 |
| git remote -v | origin https://github.com/faustoraul/NEXORA-ERP.git |
| git push | 84010f7..0200d3c main -> main |
| Carpeta temporal NEXORA-ERP-remoto | eliminada |

## Pendiente

- CA-08: verificacion de versiones y licencias — fuentes propuestas, pendiente validacion humana.
- Contratos API preliminares (CA2-04) — no generados aun.
- Aprobacion humana de Fase 2 (CA2-10).
