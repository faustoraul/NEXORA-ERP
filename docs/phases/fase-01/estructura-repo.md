# Estructura de repositorio y flujo Git — Fase 01

**Proyecto:** NEXORA ERP V6.0
**Estado:** BORRADOR — pendiente de aprobación humana
**Decisiones asociadas:** DA-17, DA-18

## 1. Estructura propuesta

nexora-erp/
- backend/
  - app/
    - presentation/
    - services/
    - domain/
    - repositories/
    - infrastructure/
  - migrations/
  - tests/
  - pyproject.toml
- frontend/
  - src/
  - public/
  - tests/
  - package.json
- database/
  - erd/
  - dictionary/
  - seeds/ (sin datos reales)
- infrastructure/
  - docker/
  - swarm/
  - portainer/
  - networking/
  - security/
- monitoring/
- automation/
- ai/
- storage/
- backups/
- scripts/
  - windows/
  - linux/
- tests/
  - e2e/
  - load/
- docs/
  - phases/
    - fase-01/
  - adr/
  - security/
  - runbooks/
  - registro-avance.md
- .github/workflows/
- .env.example (sin secretos)
- docker-compose.dev.yml
- docker-compose.prod.yml
- stack.yml
- README.md

## 2. Flujo Git propuesto (DA-17)

Propuesta: trunk-based con ramas cortas + PR obligatorio + CI en cada PR + proteccion de main.
Alternativa: GitFlow si el equipo lo prefiere.
No se fija hasta confirmacion humana.

## 3. Pipeline CI propuesto (Fase 82 lo consolida)

1. Lint + formato.
2. Gitleaks (secretos).
3. Semgrep (SAST).
4. SCA de dependencias.
5. Pytest (backend) + Vitest (frontend).
6. Build imagenes + Trivy scan.
7. SBOM (Syft/CycloneDX).
8. Firma Cosign + verificacion de digest.
9. Playwright (E2E) en staging autorizado.
10. DAST ZAP en staging autorizado (no en produccion).

Regla: bloquear lanzamiento por vulnerabilidades criticas/altas explotables sin remediacion o excepcion formal temporal. No ocultar hallazgos.
