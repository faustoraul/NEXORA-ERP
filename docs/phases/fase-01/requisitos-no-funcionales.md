# Requisitos no funcionales — Fase 01

**Proyecto:** NEXORA ERP V6.0
**Estado:** BORRADOR — pendiente de aprobación humana

## 1. Seguridad (derivados de los 80 controles)

| ID | RNF | Criterio verificable | Control(es) |
|---|---|---|---|
| RNF-S01 | Contrasenas con Argon2id | Hash verificable, parametros documentados | 1 |
| RNF-S02 | MFA para admin y acciones sensibles | Prueba de login sin MFA rechazado | 2 |
| RNF-S03 | HTTPS obligatorio en produccion | HTTP redirige o rechaza | 3, 4 |
| RNF-S04 | JWT corto con validacion emisor/audiencia/algoritmo | Prueba de token alterado rechazado | 5 |
| RNF-S05 | Refresh rotatorio con deteccion de reutilizacion | Prueba de reuso revoca familia | 6 |
| RNF-S06 | RBAC denegacion por defecto | Prueba de acceso no autorizado -> 403 | 9, 10 |
| RNF-S07 | Aislamiento multiempresa | Prueba cruzada entre tenants -> 404/403 | 28, 77 |
| RNF-S08 | Consultas parametrizadas | SAST sin SQLi critico | 13 |
| RNF-S09 | Rate limiting distribuido | Prueba de rafaga -> 429 | 15 |
| RNF-S10 | CORS origenes explicitos | Prueba de origen no permitido rechazado | 16 |
| RNF-S11 | Secretos fuera de codigo | Gitleaks sin hallazgos en CI | 17, 61 |
| RNF-S12 | Cifrado de datos sensibles | Revision de campos cifrados documentada | 18 |
| RNF-S13 | Autorizacion por objeto (anti-IDOR/BOLA) | Pruebas negativas por objeto | 19 |
| RNF-S14 | Limites de archivos y cuarentena | Prueba de archivo sobredimensionado/malicioso | 20, 68 |
| RNF-S15 | Auditoria resistente a manipulacion | Verificacion de integridad de log | 22 |
| RNF-S16 | Precios verificados en servidor | Prueba de precio manipulado en cliente -> rechazo | 23 |
| RNF-S17 | Idempotencia transaccional | Prueba de doble envio -> un solo efecto | 25 |
| RNF-S18 | Webhooks firmados + anti-replay | Prueba de replay rechazado | 26 |
| RNF-S19 | IA con herramientas limitadas + aprobacion humana | Prueba de prompt injection sin accion no autorizada | 27, 86 |
| RNF-S20 | Backups cifrados + restauracion probada | Evidencia de restauracion en entorno aislado | 33, 34, 71 |
| RNF-S21 | Contenedores sin privilegios, caps minimas, FS solo lectura | Revision de docker inspect | 46 |
| RNF-S22 | Docker API/Portainer no publicos | Escaneo de puertos externo -> cerrado | 42, 43 |
| RNF-S23 | CSP restrictiva, nosniff, Referrer-Policy | Cabeceras verificadas | 74 |
| RNF-S24 | TLS entre servicios criticos, mTLS donde viable | Configuracion documentada y probada | 75 |
| RNF-S25 | Clasificacion de informacion | Matriz de clasificacion documentada | 72 |
| RNF-S26 | DLP en exportaciones/logs | Prueba de exportacion sin fuga entre tenants | 73, 85 |

## 2. Rendimiento y capacidad

| ID | RNF | Criterio (a acordar en Fase 63) |
|---|---|---|
| RNF-P01 | Objetivos de latencia API | DECISION ABIERTA DA-13 — proponer p95 < 300 ms en CRUD tipicas |
| RNF-P02 | Throughput POS | DECISION ABIERTA DA-13 — proponer >= 50 ventas/min por caja en hardware de referencia |
| RNF-P03 | Carga concurrente | DECISION ABIERTA DA-13 — proponer 200 usuarios concurrentes MVP |
| RNF-P04 | Tamano de respuesta API | Paginacion obligatoria, limite maximo configurable |
| RNF-P05 | Tiempo de reconciliacion offline | DECISION ABIERTA DA-13 |

## 3. Disponibilidad y recuperacion

| ID | RNF | Criterio |
|---|---|---|
| RNF-A01 | Modalidad A/B no es HA | Documentado explicitamente |
| RNF-A02 | RPO/RTO | DECISION ABIERTA DA-14 — acordar por modalidad |
| RNF-A03 | Restauracion probada | Evidencia en Fase 64 y 84 |
| RNF-A04 | Failover controlado (fases 71-74) | Prueba documentada antes de declarar |
| RNF-A05 | Healthchecks | /health/live y /health/ready sin datos sensibles |

## 4. Observabilidad

| ID | RNF | Criterio |
|---|---|---|
| RNF-O01 | Metricas Prometheus | Exportadores configurados, retencion definida |
| RNF-O02 | Logs centralizados Loki | Redaccion de secretos verificada |
| RNF-O03 | Alertas Alertmanager | Reglas probadas con alerta simulada |
| RNF-O04 | Correlacion de solicitudes | Identificador de correlacion en respuestas y logs |
| RNF-O05 | Errores estructurados | Esquema JSON documentado |

## 5. Accesibilidad, UI e i18n

| ID | RNF | Criterio |
|---|---|---|
| RNF-U01 | Diseno oscuro, compacto, ligeramente transparente, responsive | Revision visual + pruebas Playwright |
| RNF-U02 | Accesibilidad | DECISION ABIERTA DA-16 — proponer WCAG 2.1 AA como objetivo |
| RNF-U03 | Atajos de teclado | Documentados y probados |
| RNF-U04 | Estados de carga y error | Componentes reutilizables |
| RNF-U05 | Idioma UI | DECISION ABIERTA DA-10 — espanol por defecto, i18n preparado |
| RNF-U06 | PWA instalable | Manifest + Service Worker verificados |

## 6. Mantenibilidad y calidad

| ID | RNF | Criterio |
|---|---|---|
| RNF-M01 | Cobertura de pruebas | DECISION ABIERTA DA-15 — proponer umbral minimo por modulo |
| RNF-M02 | Migraciones reversibles cuando sea posible | Prueba de upgrade/downgrade |
| RNF-M03 | Contratos API versionados /api/v1/ | OpenAPI publicado |
| RNF-M04 | ADRs | Registro de decisiones arquitectonicas |
| RNF-M05 | SBOM por version | CycloneDX/SPDX generado en CI |
| RNF-M06 | Firma de imagenes | Cosign + verificacion de digest |

## 7. Semantica HTTP y API

| ID | RNF | Criterio |
|---|---|---|
| RNF-H01 | Metodos GET/POST/PUT/PATCH/DELETE/HEAD/OPTIONS | Pruebas por endpoint |
| RNF-H02 | CONNECT/TRACE rechazados en aplicacion | Prueba -> 405 |
| RNF-H03 | Codigos 200/201/202/204/400/401/403/404/405/409/412/422/429/500/502/503/504 | Pruebas por semantica |
| RNF-H04 | ETag/If-Match | Prueba de conflicto -> 412/409 |
| RNF-H05 | Paginacion, filtros, busqueda, ordenamiento | Contrato documentado |
| RNF-H06 | Idempotencia en operaciones financieras | Clave de idempotencia obligatoria |
