# MATIAS API (UBL 2.1) — Developer Hub & AI-Ready Documentation (v3.14.0)

Plataforma oficial de documentación técnica y Developer Hub para **MATIAS API v3.0.2 (Anexo Técnico DIAN 1.9 / UBL 2.1)**, optimizada para desarrolladores y agentes de Inteligencia Artificial (**Claude Code, Cursor, Antigravity, GitHub Copilot y Windsurf**).

---

## 🚀 Inicio Rápido

```bash
# Modo desarrollo (abre automáticamente en http://localhost:3080)
npm start

# Compilar para producción (genera artefactos AI, OpenAPI y sitio estático)
npm run build

# Servir el build de producción y abrir el navegador inmediatamente en http://localhost:3080
npm run serve
```

---

## ✨ Novedades v3.14.0

- **Validador Técnico DIAN 2026 Fase 2 — Motor de 15 Reglas (`docs/sandbox/dian-validator.md`, `docs/sandbox/quickstart.md`, alineado con backend `v3.9.0`–`v3.9.1`):** Documentada la cobertura completa con Nómina Electrónica XSD **V1.0.6** (`NIE001`/`NAE001`), catálogos oficiales OASIS Genericode `.gc` DIAN 2026 (DANE 33/1.123 incl. `27493`, 77 medios de pago, 1.093 unidades UN/ECE incl. `MGM`, 179 monedas, 249 países, 23 tributos, 12 documentos fiscales y `TaxLevelCode` con `R-99-PN`), calibración **IBUA (`34`) por cada 100 mL**, IVA transitorio `16%` como notificación (`FAZ09`), verificación criptográfica exacta SHA-384 de `SoftwareSecurityCode` / `SoftwareSC`, **Sector Salud** (Res. 0948/2026 + DT2 v001 + `SS-Recaudo` + exclusión `NUMERO_CONTRATO`/`NUMERO_POLIZA`), **Operaciones Especiales** (AIU/Mandatos/Transporte en FEV, Consorcios, Exportación), **Documentos Equivalentes V1.3** (`20`–`60` sin tope obsoleto de 5 UVT en POS Electrónico y notas de ajuste `93`/`94`) y reglas stateful con `SANDBOX_DIAN_VALIDATOR_REFERENCE_LOOKUP=true` (`CAD10`, secuencia RADIAN `LGC*` y ventana de 3 días hábiles colombianos `DC24c`).
- **Artefactos AI Hub & Build (`static/ai/*`, `llms.txt`):** Regenerados mediante `npm run build` y sincronizados a `v3.14.0`.

## ✨ Novedades v3.13.0

- **Validador Técnico DIAN UBL 2.1 nativo en Sandbox (`docs/sandbox/dian-validator.md`, `sidebars.ts`, alineado con backend `v3.8.0`):** Documentación integral de la validación real del XML firmado contra esquemas XSD oficiales (`UBL-*-2.1.xsd`) y reglas del Anexo Técnico 1.9, DS (`05`/`95`), POS (`20`, tope 5 UVT), Nómina (`102`/`103`) y RADIAN (`030`–`034`), diferenciando **Rechazos (`99`)** de **Notificaciones (`00`)** e incorporando los modos `X-Sandbox-Validation-Mode: strict | relaxed | off` y precedencia con `X-Sandbox-Force-Status`.
- **Sincronización Sandbox, Consultas, RADIAN y OpenAPI Público (`static/openapi.json`, `docs/sandbox/*`, `docs/endpoints/*`, `docs/response-json.md`):** Actualizadas guías de Sandbox, comportamiento consistente de `POST /status/document/{trackId}`, notas de validación RADIAN y especificación pública OpenAPI (`192 operaciones públicas`) con los nuevos headers de Sandbox.
- **Artefactos AI Hub & Build (`static/ai/*`, `llms.txt`):** Actualizado `plugins/llms-txt/index.js` (inclusión de `sandbox/dian-validator` en `quickstart-auth-sandbox` e instrucciones `SKILL.md`) y regenerados mediante `npm run build` sincronizados a `v3.13.0`.

## ✨ Novedades v3.12.1

- **Alineación completa de moneda, exportación y reglas DIAN `FAR03`/`FAD15a` con API `v3.7.5`:** Corregido el contrato en `billing-fields.md`, ejemplos JSON (`invoice-exportation.md`, `USD-invoice-exportation.md`, `USD-invoice.md`, `EURO-invoice.md`), `export-scenarios.md`, `common-errors.md`, FAQ de portada y plugin `llms-txt` (`currency_id: 272` COP e importes en COP, divisa destino `188`/`213` en `payment_exchange_rate`, `base_rate` opcional igual a `exchange_rate`, y tablas reales de monedas e `identity_document_id`).
- **Artefactos AI & Build (`static/ai/*`, `llms.txt`):** Regenerados y sincronizados a `v3.12.1`.

## ✨ Novedades v3.12.0

- **Sincronización integral con API 3.6.0–3.6.4 (`/openapi.json` y guías):** Documento del evento RADIAN `034` (`POST /events/tacit-acceptance/{trackId}`), secuencia FEV v1.9, calendario hábil, `scopes: ["reception-connector"]`, `POST /events/import-bulk-keys`, `expected_receiver_nit`, `export-zip` asíncrono (`202`), Sector Salud Res. 0948/2026 (`GET /health/collection-concepts`, coberturas `01`–`17`, `prepaid_payments` `1..4`, `SS-Recaudo`, `<cbc:PrepaidAmount>`), `tax_retentions` (`DSAY13`), 249 países DIAN (`DSAJ17b`), nómina (`<Salud>`/`<FondoPension>` en `0.00`, `@Porcentaje` 2 decimales), `GET /acquirer` (`404`/`502`/`503`/`504`), `POST /document/run-test`, concurrencia (`DOCUMENT_POSSIBLY_SENT` con `XmlDocumentKey`, `409 ALREADY_AUTHORIZED_OTHER_CONTENT`) y matriz `403 NOT_AVAILABLE_IN_SANDBOX`.
- **Portada, Novedades y Buscador `Ctrl+K`:** Contador actualizado a 22 módulos en Home, nuevos atajos curados (`RADIAN 034` y `tax_retentions`), rutas corregidas en `plugins/llms-txt/index.js` y nota de versión en `blog/` (Novedades).
- **Artefactos AI & Build (`static/ai/*`, `llms.txt`):** Regeneración completa sincronizada a `v3.12.0` (`SKILL.md`, `AGENTS.md`, `CLAUDE.md`, `.cursorrules`, `copilot-instructions.md` y 6 packs modulares).

## ✨ Novedades v3.11.0

- **Redondeo UBL 2.1 (`cbc:PayableRoundingAmount`):** Soporte documental de `payable_rounding_amount` y alias `rounding`, precedencia, excepción DIAN `VLR01`, fórmula `FAU14`, OpenAPI (`/openapi.json`) y ejemplo completo en `docs/jsons-billing/invoice-with-rounding.md`.
- **Página Dedicada de Envío y Reenvío de Correos (`docs/endpoints/22-email-sending.md`):** Documentación separada con ejemplos cURL/JS/PHP, validaciones de destinatarios/lista de supresión y manejo de errores para `POST /documents/sendmail/to` y `POST /documents/sendmail/{trackId}`.
- **Reorganización del Menú Lateral y Buscador `Ctrl+K`:** Menú `Endpoints API` estructurado en 7 categorías por flujo de integración (`sidebars.ts`), etiquetas unificadas en `sidebar_label`, nuevos atajos curados `Ctrl+K` y actualización de packs IA (`plugins/llms-txt/index.js`).

## ✨ Novedades v3.10.0

- **Developer Hub (Home Rediseñado):** Buscador instantáneo en el Hero, Ruta de Integración en 4 pasos, matriz de capacidades UBL 2.1 con enlaces directos a Endpoints + JSONs y Centro de Autogestión Top Soporte.
- **Buscador Global Instantáneo (`Ctrl+K` / `/`):** Modal nativo indexado por páginas y secciones H2/H3 con filtros por categoría y atajos a errores frecuentes DIAN (`404`, `409`, `422`, `503`, Regla `90`, `client_uuid`, Sector Salud).
- **AI & Skills Hub (`/docs/ai-ready`):**
  - **Skill Oficial (`SKILL.md`):** `/ai/matias-api-skill/SKILL.md` e instaladores CLI de 1 comando (`/ai/install-skill.sh`, `/ai/install-skill.ps1`).
  - **Reglas para IDEs:** `AGENTS.md`, `CLAUDE.md`, `.cursorrules` y `copilot-instructions.md`.
  - **6 Context Packs Modulares (`/ai/packs/*.md`):** Paquetes ligeros por módulo para no saturar la ventana de contexto del LLM.
  - **Generador Interactivo de Prompts:** Construye prompts listos para pegar según tu lenguaje (PHP/Laravel, Node.js/TypeScript, Python, C#/.NET, Java, Go) y módulo a integrar.
- **Sistema Visual Estilo Starlight / Mintlify:** Tipografía técnica optimizada, modo oscuro de alto contraste, pestañas tipo *Segmented Control* y herramientas interactivas compatibles con tema claro/oscuro.

---

## 📦 Scripts Disponibles

```bash
npm start                 # Servidor de desarrollo en http://localhost:3080 (abre navegador automáticamente)
npm run build             # Compila el sitio y autogenera llms.txt, SKILL.md, reglas IDE y packs IA
npm run serve             # Sirve el build compilado en http://localhost:3080 y abre el navegador de inmediato
npm run openapi:public    # Regenera static/openapi.json aplicando scripts/openapi-overrides.json
npm run typecheck         # Verifica tipos TypeScript (tsc)
npm run clear             # Limpia caché de Docusaurus (.docusaurus / build)
```

---

## 🎯 Estructura del Proyecto

```text
APIUBL2.1-DOCS/
├── docs/                       ← Documentación técnica Markdown/MDX
│   ├── endpoints/              ← 21 módulos de referencia de endpoints REST
│   ├── sandbox/                ← Guías de Quickstart, Valores Mágicos y Postman
│   ├── jsons-billing/          ← Ejemplos JSON de Facturación, Exportación, AIU, Salud y Consorciados
│   ├── jsons-pos/              ← Ejemplos JSON de POS Electrónico y Notas de Ajuste
│   ├── jsons-support-document/ ← Ejemplos JSON de Documento Soporte y Notas
│   ├── payroll/                ← Nómina Electrónica y Notas de Ajuste/Eliminación
│   └── use-cases/              ← Errores Comunes DIAN, Webhooks y Escenarios Especiales
├── plugins/
│   └── llms-txt/               ← Plugin generador de llms.txt, SKILL.md, reglas IDE, packs IA y searchIndex
├── src/
│   ├── components/
│   │   ├── AiHub/              ← Centro interactivo de descargas IA, CLI y Prompt Builder
│   │   ├── AiPageActions/      ← Barra "Usar con IA" en cada página (Copiar/Descargar .md y Skill)
│   │   ├── HomepageFeatures/   ← Tarjetas modulares del Developer Hub
│   │   └── Interactive/        ← Validador NIT (Módulo 11), Validador JSON UBL 2.1 y Calculadora
│   ├── css/
│   │   └── custom.css          ← Design System Starlight/Mintlify + Dark Mode
│   ├── pages/
│   │   └── index.tsx           ← Developer Hub (Home)
│   └── theme/
│       └── SearchBar/          ← Buscador instantáneo Ctrl+K con filtros y soporte rápido
├── static/
│   ├── ai/                     ← Artefactos IA autogenerados (SKILL.md, packs, reglas IDE, instaladores)
│   └── openapi.json            ← Contrato OpenAPI 3.0 público
├── docusaurus.config.ts
├── sidebars.ts
└── package.json
```

---

## 📝 Licencia

Todos los derechos reservados © 2026 LOPEZSOFT SAS - MATIAS API.
