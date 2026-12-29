# Modelo de amenazas — Fase 01

**Proyecto:** NEXORA ERP V6.0 — Enterprise Security Edition
**Fase:** 01 / 90
**Estado:** BORRADOR — pendiente de aprobación humana
**Nota:** Este documento no declara cumplimiento ni seguridad probada.

## 1. Activos críticos

| ID | Activo | Clasificación | Impacto si se compromete |
|---|---|---|---|
| A-01 | Credenciales de usuarios (hashes Argon2id, refresh tokens) | Restringida | Suplantación, acceso total |
| A-02 | Datos fiscales (NCF, e-CF, ITBIS, facturas) | Confidencial/Restringida | Sanción DGII, fraude fiscal |
| A-03 | Datos contables y financieros | Confidencial | Fraude, pérdida de integridad |
| A-04 | Datos personales de clientes/empleados | Confidencial | Incumplimiento Ley 172-13 RD (a verificar) |
| A-05 | Secretos de infraestructura | Restringida | Compromiso total |
| A-06 | Backups y binlogs | Restringida | Ransomware, pérdida de datos |
| A-07 | Documentos y archivos (MinIO) | Confidencial | Fuga de información |
| A-08 | Datos de tenants | Confidencial | Fuga cruzada entre empresas |
| A-09 | Configuración de infraestructura | Restringida | Control de infraestructura |
| A-10 | Registros de auditoría | Restringida | Ocultamiento de incidentes |
| A-11 | Modelos/consultas de IA y prompts | Interna | Fuga vía IA |
| A-12 | Cola offline POS (IndexedDB) | Confidencial | Manipulación de ventas |

## 2. Actores y superficies de ataque

| Actor | Motivación | Superficie principal |
|---|---|---|
| Usuario malicioso autenticado | Escalar privilegios, ver otros tenants | API REST, UI, exportaciones |
| Atacante externo no autenticado | Acceso, DDoS, fuerza bruta | Login, webhooks, portal público, WAF |
| Insider (empleado) | Fraude, fuga | POS, caja, contabilidad, exportaciones |
| Tenant malicioso (SaaS) | Acceder a otro tenant | API, caché, archivos, tareas, reportes, IA |
| Proveedor/integración comprometida | Movimiento lateral | n8n, webhooks, Gmail, WhatsApp, DGII, pagos |
| Dispositivo periférico falsificado | Inyectar ventas/pagos | Agentes locales POS |
| Atacante en red interna | Movimiento lateral | Redis, MariaDB, Docker API, Portainer |
| Proceso de IA manipulado (prompt injection) | Ejecutar herramientas no autorizadas | Asistente IA, reportes |
| Cliente offline manipulado | Alterar precios/stock/crédito | POS offline, IndexedDB |

## 3. Análisis STRIDE por módulo crítico

| Módulo | S (Spoofing) | T (Tampering) | R (Repudiation) | I (Info disclosure) | D (DoS) | E (Elevation) |
|---|---|---|---|---|---|---|
| Autenticación (5) | Fuerza bruta, passkey replay | Refresh token robado | Falta de log de login | Enumeración de usuarios | Rate limit ausente | MFA bypass |
| POS (14, 15, 16) | Periférico falsificado | Precio manipulado en cliente | Venta sin auditoría | Fuga de datos de tarjeta | Cola offline saturada | Aprobar descuento sin permiso |
| Fiscal (17) | e-CF falso | Alteración de NCF | Factura sin trazabilidad | Fuga de datos fiscales | Bloqueo DGII | Emisión sin autorización |
| Contabilidad (19) | Asiento manual no autorizado | Alteración de asiento confirmado | Sin reversión auditada | Fuga de balances | — | Cierre de periodo sin permiso |
| Multiempresa (7, 28) | Token de otro tenant | IDOR en IDs | — | Fuga cruzada | — | Escalada a superadmin |
| Caja/Bancos (18) | Arqueo manipulado | Diferencia oculta | Sin log de cierre | — | — | Ajuste sin aprobación |
| IA (56, 57, 86) | Prompt injection | Herramienta no autorizada | Sin log de consulta | Fuga vía contexto | Coste de tokens | Acción financiera autónoma |
| Infraestructura (45, 75) | Acceso a Portainer | Cambio de stack | Sin auditoría de despliegue | Fuga de secretos | — | Docker socket expuesto |
| Offline (15, 76) | Cliente modificado | Cola alterada | Sin reconciliación | Datos locales | Límite no aplicado | Crédito/stock sin validación |

## 4. Riesgos iniciales

| ID | Riesgo | Prob. | Impacto | Nivel | Mitigación propuesta (fase) |
|---|---|---|---|---|---|
| R-01 | Fuga cruzada entre tenants | Media | Crítico | Alto | Tenant derivado del contexto autenticado, pruebas negativas (7, 77) |
| R-02 | Docker socket montado en backend público | Baja | Crítico | Alto | Servicio administrativo aislado, nunca en backend (45, 75) |
| R-03 | Cumplimiento DGII no verificado | Alta | Crítico | Alto | Bloqueo de Fase 17 hasta certificado y ambiente de certificación |
| R-04 | Prompt injection en IA | Media | Alto | Alto | Herramientas limitadas, aprobación humana (27, 86) |
| R-05 | Manipulación de POS offline | Media | Alto | Alto | IDs únicos, validación servidor, límites (30, 76) |
| R-06 | Secretos filtrados en repo | Media | Crítico | Alto | Gitleaks, Vault/OpenBao, rotación (61, 69, 70) |
| R-07 | Backup no restaurable | Media | Crítico | Alto | Pruebas de restauración, 3-2-1, inmutable (33, 34, 71, 84) |
| R-08 | Dependencia de proveedor de firma electrónica | Alta | Medio | Medio | DECISIÓN ABIERTA DA-08 |
| R-09 | Normativa laboral RD no validada | Alta | Alto | Alto | Parametrizable + validación legal externa (38, 39) |
| R-10 | HA mal implementada (creer que Compose = HA) | Media | Alto | Alto | Documentar límites, no declarar HA sin prueba (66-74) |
| R-11 | Licencias de componentes no verificadas | Media | Medio | Medio | Verificar antes de fijar versiones (CA-08) |
| R-12 | Coste de IA/OCR sin control | Media | Medio | Medio | Cuotas por empresa, límites (36) |
| R-13 | Enumeración de usuarios / fuerza bruta | Media | Medio | Medio | Rate limit distribuido, detección por cuenta/IP (15, 56) |
| R-14 | Webhook replay | Media | Alto | Alto | Firma + protección replay (26) |
| R-15 | Fraude interno con doble aprobación ausente | Media | Alto | Alto | Segregación de funciones, doble aprobación (35, 78) |

## 5. Supuestos de seguridad (no afirmaciones)

- No se declara cumplimiento de OWASP ASVS, NIST CSF, CIS, ISO 27001 ni PCI DSS. Son referencias de diseño.
- No se declara alta disponibilidad. Las modalidades A/B no son HA.
- No se declara seguridad probada hasta que existan pruebas ejecutadas con evidencia registrada.
