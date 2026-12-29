# Requisitos funcionales — Fase 01

**Proyecto:** NEXORA ERP V6.0
**Estado:** BORRADOR — pendiente de aprobación humana

## 1. MVP comercial (fases 1-65, subconjunto mínimo comercializable)

| ID | Requisito | Módulo | Fase(s) |
|---|---|---|---|
| RF-01 | Autenticación con Argon2id, JWT corto, refresh rotatorio, revocación | 5 | 5 |
| RF-02 | RBAC con denegación por defecto y permisos por empresa/sucursal | 6, 7 | 6, 7 |
| RF-03 | Aislamiento multiempresa verificable | 7, 28 | 7 |
| RF-04 | SaaS: aprovisionamiento, planes, cuotas, licencias | 8, 9, 24 | 8, 9 |
| RF-05 | Productos, categorías, inventario, almacenes, lotes, Kardex | 2, 10, 11 | 10, 11 |
| RF-06 | Compras, proveedores, cuentas por pagar | 3 | 12 |
| RF-07 | Clientes, créditos, cuentas por cobrar | 4 | 13 |
| RF-08 | POS: ventas, pagos combinados, devoluciones, recibo térmico, precios verificados en servidor | 1 | 14 |
| RF-09 | POS offline con cola persistente, UUID, idempotencia, reconciliación | 23 | 15 |
| RF-10 | Periféricos autenticados (lector, impresora, cajón) | 42 | 16 |
| RF-11 | Facturación fiscal: ITBIS configurable, NCF, e-CF, notas de crédito, PDF | 5 | 17 (BLOQUEADA por DGII) |
| RF-12 | Caja y bancos: apertura, cierre, arqueo, conciliación | 6 | 18 |
| RF-13 | Contabilidad: catálogo, asientos automáticos, diario, mayor, balances, periodos | 7 | 19 |
| RF-14 | Multimoneda RD$/USD/EUR configurable, tasas, diferencias | 33 | 20 |
| RF-15 | Dashboard financiero/comercial/operativo por empresa/sucursal/periodo | 22 | 25 |
| RF-16 | Auditoría resistente a manipulación | 20 | 60 |
| RF-17 | Centro de seguridad/SOC base (sesiones, MFA, alertas, auditoría) | 20 | 60 |
| RF-18 | Backups cifrados y restauración probada | - | 64 |
| RF-19 | Pruebas funcionales, de seguridad y de carga | - | 61-63 |
| RF-20 | Despliegue, documentación y aceptación inicial | - | 65 |

## 2. Expansion (fases 66-90 y modulos no MVP)

Productividad (tareas, calendario, Kanban, notificaciones, comunicacion, mesa de ayuda, aprobaciones, formularios, reportes, Excel, capacitacion), RRHH/nomina, CRM, ecommerce, portales, documental/OCR, firma electronica, PWA, restaurantes, fabricacion, calidad, logistica, reservas, alquileres, garantias, franquicias, IA, n8n, integraciones, infraestructura distribuida, Zero Trust, WAF/DDoS, IDS/IPS, SIEM/SOC, identidades avanzadas, secretos, DevSecOps, contenedores, ransomware, DLP, IA avanzada, fraude, pentesting, respuesta a incidentes, auditoria final.

## 3. Matriz modulo -> fase (trazabilidad)

| Modulo (45) | Fase(s) principal(es) |
|---|---|
| 1 POS | 14 |
| 2 Inventario | 11 |
| 3 Compras | 12 |
| 4 Clientes/CxC | 13 |
| 5 Facturacion fiscal | 17 |
| 6 Caja/bancos | 18 |
| 7 Contabilidad | 19 |
| 8 Tareas | 26-28 |
| 9 Calendario | 29 |
| 10 IA | 56-57 |
| 11 RRHH/nomina | 38-39 |
| 12 CRM | 40 |
| 13 n8n | 58 |
| 14 Ecommerce | 41 |
| 15 Documentos/OCR | 43-44 |
| 16 Mesa de ayuda | 32 |
| 17 Activos fijos | 23 |
| 18 Comunicacion interna | 31 |
| 19 PWA | 46 |
| 20 Seguridad/SOC | 60 |
| 21 Integraciones | 59 |
| 22 Dashboard | 25 |
| 23 POS offline | 15 |
| 24 SaaS | 8-9 |
| 25 Restaurantes | 47-48 |
| 26 Fabricacion | 49 |
| 27 Logistica | 51 |
| 28 Portales | 42 |
| 29 Aprobaciones | 33 |
| 30 Formularios | 34 |
| 31 Presupuestos | 21 |
| 32 Excel | 36 |
| 33 Multimoneda | 20 |
| 34 Cotizaciones/contratos | 22 |
| 35 Firma electronica | 45 |
| 36 Reservas | 52 |
| 37 Alquileres | 53 |
| 38 Calidad | 50 |
| 39 Garantias | 54 |
| 40 Tarjetas regalo | 24 |
| 41 Franquicias | 55 |
| 42 Perifericos | 16 |
| 43 Reportes | 35 |
| 44 Capacitacion | 37 |
| 45 Infraestructura | 66-75 |
