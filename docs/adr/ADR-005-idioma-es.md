# ADR-005 — Idioma ES-A (todo en espanol)

**Estado:** Aceptado
**Fecha:** 2025-01-01
**Contexto:** NEXORA ERP V6.0 — Fase 02
**Decisiones relacionadas:** DA-10

## Contexto

El proyecto se orienta a Republica Dominicana e internacionalizacion. Se requiere fijar el idioma de identificadores tecnicos, docs, UI y commits.

## Decision

Se adopta **ES-A**: todo en espanol, incluidos identificadores tecnicos.

- Tablas: `facturas`, `clientes`, `productos`, `asientos_contables`, `lotes`, `almacenes`.
- Endpoints: `/api/v1/facturas`, `/api/v1/clientes`, `/api/v1/productos`.
- Clases: `FacturaServicio`, `ClienteRepositorio`, `ProductoControlador`.
- Variables: `totalFactura`, `fechaEmision`, `empresaId`.
- Commits: en espanol.
- Docs, UI, mensajes de error: en espanol.
- i18n: preparado para futuras traducciones, pero el idioma base es espanol.

## Consecuencias

- Positivas: coherencia con el mandato y con el usuario final RD; menor friccion para equipo hispanohablante.
- Negativas: posibles problemas con acentos/ñ en identificadores SQL y rutas; menor afinidad con convenciones internacionales; coste de cambio si se migra a ES-B o EN.
- Mitigacion: usar solo ASCII en identificadores tecnicos (sin acentos ni ñ); documentar regla en `docs/adr/ADR-005-idioma-es.md`; el texto visible al usuario si puede llevar acentos.

## Regla de identificadores

- Identificadores tecnicos (tablas, columnas, endpoints, clases, variables, funciones): ASCII, sin acentos ni ñ. Ejemplo: `factura`, `cliente`, `producto`, `asiento_contable`, `total_factura`.
- Texto visible (UI, mensajes, docs): espanol con acentos y ñ. Ejemplo: "Factura inválida", "Año fiscal".

## Alternativas consideradas

- ES-B (hibrido): docs/UI en espanol, identificadores en ingles. Descartado por DA-10.
- EN total: descartado por DA-10.
