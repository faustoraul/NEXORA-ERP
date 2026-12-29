# Verificacion de versiones y licencias — Fase 01

**Proyecto:** NEXORA ERP V6.0
**Estado:** EN PROGRESO — fuentes oficiales propuestas, pendiente validacion humana
**Nota:** No se fija ninguna version en codigo hasta que esta tabla tenga validacion humana con fuente y fecha.

| Componente | Version propuesta | Licencia (fuente oficial) | Alerta | Validado por | Fecha |
|---|---|---|---|---|---|
| Python | 3.12 | PSF-2.0 (python.org) | Verificar soporte | PENDIENTE | PENDIENTE |
| Node | 20 LTS | MIT (nodejs.org) | Verificar fin de soporte | PENDIENTE | PENDIENTE |
| MariaDB | 11.4.x LTS | GPLv2 (mariadb.org) | - | PENDIENTE | PENDIENTE |
| Redis | 7.x | BSD-3 (<=7.2) / RSAL+SSPL (>=7.4) (redis.io) | ATENCION: cambio de licencia | PENDIENTE | PENDIENTE |
| Traefik / Nginx | DA-02 | MIT / BSD-2 (traefik.io / nginx.org) | Depende DA-02 | PENDIENTE | PENDIENTE |
| Docker Compose | v2 | Apache 2.0 (docs.docker.com) | - | PENDIENTE | PENDIENTE |
| Docker Swarm | - | Apache 2.0 (docs.docker.com) | - | PENDIENTE | PENDIENTE |
| Ollama / API IA | DA-03 | MIT / depende proveedor | Depende DA-03 | PENDIENTE | PENDIENTE |
| Tesseract | PENDIENTE | Apache 2.0 (github.com/tesseract-ocr) | - | PENDIENTE | PENDIENTE |
| MinIO | PENDIENTE | AGPLv3 (min.io) | ATENCION: AGPLv3 | PENDIENTE | PENDIENTE |
| n8n | PENDIENTE | Sustainable Use License (n8n.io) | ATENCION: no OSI | PENDIENTE | PENDIENTE |
| Prometheus | PENDIENTE | Apache 2.0 (prometheus.io) | - | PENDIENTE | PENDIENTE |
| Grafana / Loki | PENDIENTE | AGPLv3 (grafana.com) | ATENCION: AGPLv3 | PENDIENTE | PENDIENTE |
| Alertmanager | PENDIENTE | Apache 2.0 | - | PENDIENTE | PENDIENTE |
| OpenBao / Vault | DA-04 | MPL 2.0 / BUSL 1.1 (openbao.org) | Depende DA-04 | PENDIENTE | PENDIENTE |

## Alertas de licencia que requieren decision humana
1. Redis >= 7.4: RSALv2/SSPLv1 (no OSI). Alternativa: Redis 7.2 (BSD) o Valkey (BSD).
2. MinIO: AGPLv3. Evaluar implicaciones para uso comercial.
3. n8n: Sustainable Use License (no OSI). Evaluar licencia comercial si aplica.
4. Grafana/Loki: AGPLv3. Evaluar implicaciones.
5. Vault >= 3.1: BUSL 1.1 (no OSI). Alternativa: OpenBao (MPL 2.0).
