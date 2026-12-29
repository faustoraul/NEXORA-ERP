# Contratos API preliminares — Fase 02

**Proyecto:** NEXORA ERP V6.0
**Estado:** BORRADOR — pendiente de revision humana
**Nota:** Este documento es preliminar. Los contratos OpenAPI definitivos se generan en Fase 4+ con codigo real. No inventar endpoints que no existan.

## Convenciones generales

- Prefijo: /api/v1/
- Formato: JSON
- Versionado: /api/v1/
- Errores estructurados con identificador de correlacion
- Paginacion obligatoria en listados
- ETag/If-Match cuando proceda
- Idempotencia en operaciones financieras (clave de idempotencia)
- Metodos: GET, POST, PUT, PATCH, DELETE, HEAD, OPTIONS
- CONNECT/TRACE rechazados en aplicacion

## Codigos de respuesta

200 OK, 201 Created, 202 Accepted, 204 No Content, 400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found, 405 Method Not Allowed, 409 Conflict, 412 Precondition Failed, 422 Unprocessable Entity, 429 Too Many Requests, 500 Internal Server Error, 502 Bad Gateway, 503 Service Unavailable, 504 Gateway Timeout.

## Endpoints preliminares (a validar con codigo real en Fase 4+)

### Salud
- GET /health/live -> 200 sin datos sensibles
- GET /health/ready -> 200 sin datos sensibles

### Autenticacion (Fase 5)
- POST /api/v1/autenticacion/iniciar-sesion
- POST /api/v1/autenticacion/refrescar
- POST /api/v1/autenticacion/cerrar-sesion
- POST /api/v1/autenticacion/revocar-sesion

### Empresas (Fase 7-8)
- GET /api/v1/empresas
- POST /api/v1/empresas
- GET /api/v1/empresas/{empresa_id}

### Productos (Fase 10)
- GET /api/v1/productos
- POST /api/v1/productos
- GET /api/v1/productos/{producto_id}
- PUT /api/v1/productos/{producto_id}
- PATCH /api/v1/productos/{producto_id}
- DELETE /api/v1/productos/{producto_id}

### Facturas (Fase 17, BLOQUEADA por DGII)
- GET /api/v1/facturas
- POST /api/v1/facturas
- GET /api/v1/facturas/{factura_id}

## Pendiente

- OpenAPI definitivo en Fase 4+ con codigo real.
- Validar nombres de endpoints con ES-A (identificadores ASCII sin acentos).
- Validar que cada endpoint tenga autorizacion por objeto y por tenant.
