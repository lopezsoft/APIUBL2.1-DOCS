---
slug: version-3-12-0-radian-034-salud-retenciones-redondeo
title: "Version 3.12.0 - RADIAN 034, Sector Salud Res. 0948, Retenciones y API al día (3.6.4)"
authors: [lewis]
tags: [release, v3-12-0, radian, salud, retenciones, redondeo, openapi]
---

La versión **3.12.0** sincroniza toda la documentación y la especificación OpenAPI pública (`/openapi.json`) con los cambios de la API hasta **v3.6.4**, incorpora la documentación del evento RADIAN `034` (Aceptación Tácita), la alineación al Sector Salud bajo la Resolución MinSalud `000948` de 2026, el soporte de `tax_retentions`, los 249 países oficiales DIAN y las mejoras recientes de Developer Hub (`v3.10.0`) y redondeo UBL 2.1 (`v3.11.0`).

<!--truncate-->

### 1. Eventos RADIAN FEV v1.9 y Evento `034` (Aceptación Tácita)

- **Evento `034` para el emisor (`POST /events/tacit-acceptance/{trackId}`):** permite al facturador emitir la aceptación tácita sobre facturas electrónicas a crédito emitidas y validadas ante la DIAN tras transcurrir **más de 3 días hábiles colombianos** desde el evento `032` (`LGC14`/`DC24e`), con `ReceiverParty` = DIAN y nota juramentada `AAD11a`.
- **Secuencia estricta y calendario hábil colombiano (`America/Bogota`):** validación automática de los 18 festivos oficiales de Colombia en `030 → 032 → 031/033/034`, preservando la respuesta completa de la DIAN en `data` (`XmlDocumentKey`, `StatusCode`, `StatusMessage`, `ErrorMessage`) y tratando `DC24c`/`LGC62` como `REJECTED` sin cobrar consumo.
- **Conector DIAN y volumen alto:** `POST /tokens` incorpora `scopes: ["reception-connector"]` (`403 TOKEN_SCOPE_FORBIDDEN` fuera de sus rutas), se documentan `POST /events/import-bulk-keys`, `expected_receiver_nit` (`422 RECEIVER_NIT_MISMATCH`), el limitador `reception-heavy` (`429 RATE_LIMITED` con `Retry-After`) y la exportación `.zip` asíncrona (`POST /events/document-receptions/export-zip` + `GET .../export-zip/{exportId}`).

[Ver API de Eventos RADIAN](/docs/endpoints/events-radian/) · [Ver Evento 034 (Aceptación Tácita)](/docs/endpoints/events-radian/#evento-034-aceptacion-tacita)

---

### 2. Sector Salud Res. 000948 de 2026 y `<cbc:PrepaidAmount>`

- **Catálogo de conceptos de recaudo:** nuevo endpoint público `GET /health/collection-concepts` (`conceptoRecaudo` `01` a `05`) y actualización de coberturas `01`–`17` (incluyendo `16` *UPC Contributivo* y `17` *UPC Subsidiado*).
- **`prepaid_payments` (`1..4` conceptos con `@schemeID`):** acepta objeto único o arreglo de 1 a 4 conceptos con validación de unicidad (`FED061`) y sumatoria (`FAU12`), serializando `<cbc:PrepaidAmount>` (omitido en `0`) y evitando comas en `PaidAmount`.
- **`SS-Recaudo` y notas de salud:** emitir con `"health": { "operation_type": "SS-Recaudo" }` genera `<cbc:CustomizationID>SS-Recaudo</cbc:CustomizationID>` sin extensión de salud ni `InvoicePeriod`; en NC/ND (`20`/`30`) `InvoicePeriod` se serializa con `-05:00` (`CND100`/`CND101`) y `provider_code` valida 10 dígitos en XML.

[Ver campos del Sector Salud](/docs/billing-fields/#health) · [Ver `prepaid_payments`](/docs/billing-fields/#prepaid_payments) · [Ver Tablas y Catálogos](/docs/endpoints/public-dian/)

---

### 3. Retenciones (`tax_retentions`), 249 Países DIAN y `GET /acquirer`

- **Retenciones en cabecera y líneas (`tax_retentions`):** soporte para `tax_id: 5` (ReteIVA), `6` (ReteRenta/Retefuente) y `7` (ReteICA) tanto en `tax_retentions` como en `tax_totals` con deduplicación cruzada; advertencia DIAN **`DSAY13`** (Documento Soporte no admite ReteICA).
- **Catálogo de 249 países oficiales DIAN (`DSAJ17b`):** `GET /countries` y los campos de ubicación de terceros no residentes (`country_id`, `city_name`, `address`, `postal_code`) quedan alineados byte a byte con el Anexo Técnico DIAN 1.9.
- **`GET /acquirer`:** validación de dígitos sin guiones ni DV (`422`) y mapeo explícito de errores (`403 NOT_AVAILABLE_IN_SANDBOX`, `404 ACQUIRER_NOT_FOUND`, `502`/`503`/`504`).

[Ver `tax_retentions`](/docs/billing-fields/#tax_retentions) · [Ver Documento Soporte](/docs/endpoints/support-documents/) · [Ver `GET /acquirer`](/docs/endpoints/queries-status/#correos-adquirentes)

---

### 4. Nómina, Resoluciones, Habilitación y Concurrencia

- **Nómina electrónica:** `<Salud>` y `<FondoPension>` se emiten obligatoriamente incluso en `0.00` (`ZB01`, `NIE164`, `NIE166`) y `@Porcentaje` en horas extra/recargos se normaliza a 2 decimales (incluida la Ley 2466 de 2025).
- **Resoluciones, certificados y habilitación:** `date_up` cubre hasta el final del último día (`23:59:59`), el certificado `.p12`/`.pfx` valida coincidencia de titular con el NIT de la empresa y `POST /document/run-test` documenta `software_id` (requerido), `companyId` y `client_uuid`.
- **Concurrencia y Sandbox:** `DOCUMENT_POSSIBLY_SENT` incluye `XmlDocumentKey`/`data.document_key`, los reintentos con distinto contenido responden `409 ALREADY_AUTHORIZED_OTHER_CONTENT` sin sobrescribir la autorización original y las consultas SOAP directas en Sandbox responden `403 NOT_AVAILABLE_IN_SANDBOX`.

[Ver Campos de Nómina](/docs/payroll/payroll-fields/) · [Ver Errores Comunes](/docs/use-cases/common-errors/) · [Ver Quickstart Sandbox](/docs/sandbox/quickstart/#no-disponibles-sandbox)

---

### 5. Recientes en el Developer Hub (`v3.10.0` y `v3.11.0`)

- **Redondeo UBL 2.1 (`cbc:PayableRoundingAmount`):** documentación de `payable_rounding_amount` y alias `rounding` (regla `FAU14` y negativos `VLR01`) más ejemplo completo en [Factura con Ajuste por Redondeo](/docs/jsons-billing/invoice-with-rounding/).
- **Envío de correos y navegación por flujo:** nueva página dedicada [Envío y Reenvío de Correos](/docs/endpoints/email-sending/) (`POST /documents/sendmail/to` y `/{trackId}`), menú lateral reorganizado en 7 categorías, buscador global `Ctrl+K` y **AI & Skills Hub** (`SKILL.md`, `AGENTS.md`, packs modulares y `/openapi.json`).
