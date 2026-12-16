---
sidebar_position: 2
title: Validador Técnico DIAN
description: Validador nativo del Sandbox (15 reglas del Anexo Técnico DIAN 2026) que verifica XML UBL 2.1, Nómina V1.0.6, Sector Salud, Documentos Equivalentes V1.3, catálogos oficiales y estado RADIAN/NC antes de Producción.
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# 🛡️ Validador Técnico DIAN — MATIAS API Sandbox

El Sandbox incorpora un **validador nativo de 15 reglas alineado con el Anexo Técnico DIAN 2026** que analiza el **XML firmado real** generado por MATIAS API (Factura Electrónica, Exportación, Contingencia, Sector Salud, POS Electrónico, Documentos Equivalentes V1.3, Documento Soporte, Notas Crédito/Débito, Nómina Electrónica V1.0.6 y Eventos RADIAN `ApplicationResponse`) antes de devolver la respuesta simulada.

Esto permite detectar inconsistencias aritméticas, errores de esquema XML UBL 2.1 y Nómina V1.0.6, tarifas tributarias ilegales, códigos de los catálogos oficiales DIAN (`.gc`), errores del Sector Salud (Res. 0948/2026), operaciones especiales (AIU, Mandatos, Consorcios, Transporte), desajustes en saldos de Notas Crédito o secuencias RADIAN fuera de plazo antes de dar el paso a **Producción**.

:::info Cero impacto en Producción
El validador técnico local **opera exclusivamente en el entorno Sandbox** (`{{SANDBOX_URL}}`). En Producción, cada documento se firma con el certificado digital oficial de la empresa y se transmite directamente a los servicios web de la DIAN, ignorando las cabeceras de control del Sandbox.
:::

---

## 🔄 Rechazos vs Notificaciones (Paridad con la DIAN) {#rechazos-vs-notificaciones}

Al igual que el validador oficial de la DIAN, los hallazgos se dividen en dos severidades en el objeto `response`:

| Severidad | Formato en `response.ErrorMessage.string` | `IsValid` | `StatusCode` | ¿Autoriza el documento? |
|---|---|:---:|:---:|:---:|
| **Rechazo** | `Regla: {CODIGO}, Rechazo: ...` | `"false"` | `"99"` | ❌ **No** — debe corregirse |
| **Notificación** | `Regla: {CODIGO}, Notificación: ...` | `"true"` | `"00"` | ✅ **Sí** — autoriza con alertas preventivas |

### Ejemplo 1: Rechazo técnico en Sandbox (`IsValid: "false"`, `StatusCode: "99"`)

Cuando existe un error estructural, aritmético o tributario (por ejemplo una tarifa de IVA del `18%` no permitida en Colombia), el sandbox responde como lo haría la DIAN en producción:

```json
{
  "uuid": "dde72910-eb42-11ef-9b27-f02f74cac485",
  "message": "Documento rechazado por validaciones DIAN (Sandbox).",
  "send_to_queue": 0,
  "XmlDocumentKey": "a1b2c3d4e5f67890...",
  "response": {
    "ErrorMessage": {
      "string": [
        "Regla: FAZ09, Rechazo: La tarifa 18% para el tributo '01' en cabecera no es válida en Colombia (permitidas: 0, 5, 19).",
        "Regla: FAZ09, Rechazo: La tarifa 18% para el tributo '01' en línea no es válida en Colombia (permitidas: 0, 5, 19)."
      ]
    },
    "IsValid": "false",
    "StatusCode": "99",
    "StatusDescription": "Error de validación en documento",
    "StatusMessage": "Regla: FAZ09, Rechazo: La tarifa 18% para el tributo '01' en cabecera no es válida en Colombia (permitidas: 0, 5, 19).",
    "XmlDocumentKey": "a1b2c3d4e5f67890...",
    "XmlFileName": "fvSETP990000001"
  },
  "success": true
}
```

### Ejemplo 2: Documento autorizado con Notificaciones (`IsValid: "true"`, `StatusCode: "00"`)

Algunos hallazgos son preventivos (por ejemplo: emitir una Nota Crédito en Sandbox referenciando un CUFE no autorizado previamente en el ambiente de pruebas, omitir el correo de un adquirente identificado o enviar `customer.dv` errado cuando la API lo recalcula automáticamente). En ese caso el documento **se autoriza (`StatusCode: "00"`)**, pero recibes las notificaciones en `response.ErrorMessage.string`:

```json
{
  "response": {
    "ErrorMessage": {
      "string": [
        "Regla: CBG04, Notificación: El documento referenciado con CUFE/CUDE [f2a09fc9...] no figura como autorizado previamente en el sandbox; en producción la DIAN rechazará la nota si el UUID no existe."
      ]
    },
    "IsValid": "true",
    "StatusCode": "00",
    "StatusDescription": "Procesado Correctamente.",
    "StatusMessage": "La Nota crédito electrónica NC1, ha sido autorizada.",
    "XmlDocumentKey": "c1d2e3f4...",
    "XmlFileName": "ncSETP990000002"
  },
  "success": true
}
```

---

## ⚙️ Modos de Validación (`X-Sandbox-Validation-Mode`) {#modos-de-validacion}

Puedes controlar el nivel de exigencia del validador por petición usando la cabecera HTTP opcional **`X-Sandbox-Validation-Mode`** en endpoints de emisión (`POST /invoice`, `/notes/*`, `/ds/*`, `/ep/*`, `/auto-increment/*`) y eventos RADIAN (`POST /events/send/{trackId}`, `POST /events/tacit-acceptance/{trackId}`):

| Valor | Comportamiento | Cuándo usarlo |
|---|---|---|
| **`strict`** *(por defecto)* | Aplica validación XSD oficial (UBL 2.1 y Nómina V1.0.6) y las 15 reglas del Anexo Técnico DIAN 2026. Cualquier rechazo bloqueante responde `StatusCode: "99"`. | Pruebas finales de integración ERP y certificación antes de pasar a Producción. |
| **`relaxed`** | Degrada los rechazos de negocio a **`Notificación`** (autoriza con `StatusCode: "00"` conservando las alertas en `ErrorMessage.string`). Los archivos ZIP/XML corruptos o mal formados siguen rechazándose con `FAD06` / `99`. | Pruebas iniciales de flujo cuando tu ERP aún está ajustando cálculos o catálogos. |
| **`off`** | Omite el validador técnico y responde `ACCEPTED` (`00`), manteniendo el comportamiento clásico del Sandbox. | Pruebas de regresión rápidas sin validación XML. |

### Precedencia con Magic Values

1. **`X-Sandbox-Force-Status`** *(máxima prioridad)*: si envías un [Magic Value](./magic-values.md), se devuelve exactamente esa respuesta simulada sin ejecutar el validador XML.
2. **`X-Sandbox-Validation-Mode`**: cuando no hay Magic Value, define el modo aplicado (`strict`, `relaxed` u `off`).
3. **Valor por defecto (`strict`)**: si no se envían cabeceras especiales, el Sandbox valida el XML firmado real de forma estricta.

<Tabs>
<TabItem value="curl" label="cURL">

```bash
# Modo por defecto (strict): valida XSD + Anexo Técnico DIAN
curl -X POST "{{SANDBOX_URL}}/invoice" \
  -H "Authorization: Bearer {token}" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -d @factura.json

# Modo relaxed: autoriza (00) pero reporta hallazgos de negocio como Notificación
curl -X POST "{{SANDBOX_URL}}/invoice" \
  -H "Authorization: Bearer {token}" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -H "X-Sandbox-Validation-Mode: relaxed" \
  -d @factura.json
```

</TabItem>
<TabItem value="js" label="JavaScript (Axios)">

```javascript
const { data } = await axios.post(`${SANDBOX_URL}/invoice`, payload, {
  headers: {
    Authorization: `Bearer ${token}`,
    Accept: 'application/json',
    'X-Sandbox-Validation-Mode': 'strict', // 'strict' | 'relaxed' | 'off'
  },
});

if (data.response.IsValid === 'true') {
  console.log('Autorizado:', data.XmlDocumentKey);
  if (Array.isArray(data.response.ErrorMessage?.string) && data.response.ErrorMessage.string.length) {
    console.warn('Notificaciones DIAN:', data.response.ErrorMessage.string);
  }
} else {
  console.error('Rechazado por DIAN:', data.response.ErrorMessage?.string);
}
```

</TabItem>
<TabItem value="php" label="PHP (Guzzle)">

```php
$response = $client->post("{$sandboxUrl}/invoice", [
    'headers' => [
        'Authorization'             => "Bearer {$token}",
        'Accept'                    => 'application/json',
        'X-Sandbox-Validation-Mode' => 'strict', // 'strict' | 'relaxed' | 'off'
    ],
    'json' => $payload,
]);
```

</TabItem>
</Tabs>

---

## 📋 Catálogo de Reglas Validadas en Sandbox (Motor de 15 Reglas) {#catalogo-de-reglas}

### 1. Esquemas XSD, Sobre DIAN y Firma Digital (`XsdSchemaRule`, `DianEnvelopeAndCryptoRule`)

| Código Regla | Severidad | Qué valida |
|:---:|:---:|---|
| `FAD06` | Rechazo | Validación estructural contra los esquemas XSD oficiales DIAN UBL 2.1 (`Invoice`, `CreditNote`, `DebitNote`, `ApplicationResponse`) y presencia de `DianExtensions`. |
| `NIE001` / `NAE001` | Rechazo | Validación estructural contra los esquemas XSD oficiales de Nómina Electrónica **V1.0.6** (`NominaIndividualElectronicaXSDV1.0.6.xsd` y `NominaIndividualDeAjusteElectronicaXSDV1.0.6.xsd`). |
| `IFE044` | Rechazo | Presencia y estructura completa de firma digital XAdES-EPES (`ds:SignatureValue` y `ds:X509Certificate`). |
| `FAB27` | Rechazo | Formato SHA-384 hexadecimal (96 caracteres) y **verificación criptográfica exacta** de `SoftwareSecurityCode` (`SHA-384(SoftwareID + PIN + NumeroDocumento)`) y de `ProveedorXML/@SoftwareSC` (`SHA-384(SoftwareID + PIN + Numero)`) cuando el PIN del software está disponible en el contexto. |
| `FAB28` | Notificación | Verifica que `AuthorizationProviderID` corresponda al NIT de la DIAN (`800197268`). |
| `FAD07` | Rechazo | Consistencia entre `ProfileExecutionID` (`1` o `2`) y `cbc:UUID/@schemeID` (y `@Ambiente` en Nómina). |
| `FAD09B` | Rechazo | Vigencia de fechas de la resolución (`StartDate`–`EndDate`), coincidencia de prefijo autorizado y consecutivo dentro del rango (`From`–`To`). |
| `FAD11` | Rechazo | Formato válido `YYYY-MM-DD` en `IssueDate` y hora colombiana obligatoria `-05:00` en `IssueTime`. |
| `FAD12` / `DEEAD01` | Rechazo | Estructura SHA-384 hexadecimal de 96 caracteres del CUFE/CUDE/CUDS en `cbc:UUID`. |
| `FAD13` | Rechazo | Inclusión del CUFE/CUDE/CUDS dentro de la URL de `sts:QRCode`. |
| `FAD16` | Rechazo | Coincidencia entre `cbc:LineCountNumeric` y el número real de líneas del documento. |

### 2. Aritmética de Líneas y Totales Monetarios (`LineAndMonetaryMathRule`)

| Código Regla | Severidad | Qué valida |
|:---:|:---:|---|
| `VLR01` | Rechazo | Rechaza valores monetarios negativos en líneas, totales, cargos/descuentos, tributos y anticipos. |
| `FAV01` / `FAV02` | Rechazo | Cantidades de línea mayores que cero (`> 0`); líneas gratuitas (`FreeOfChargeIndicator=true`) deben informar `LineExtensionAmount=0.00`. |
| `FAW01` / `FAW02` | Rechazo | `BaseQuantity > 0`; ítems gratuitos deben tener `PriceAmount=0.00` e informar `PricingReference/AlternativeConditionPrice/PriceAmount > 0`. |
| `FAV09` | Rechazo / Notif. | Cuadre por línea entre `LineExtensionAmount` y `(cantidad × precio) + cargos - descuentos`. |
| `FAD04` | Rechazo | `LegalMonetaryTotal/LineExtensionAmount` igual a la suma de `LineExtensionAmount` de todas las líneas. |
| `FAU02` | Rechazo | `TaxExclusiveAmount` igual a las bases gravables reportadas (sin doble conteo cuando una misma línea grava varios impuestos porcentuales, como IVA `01` + ICUI `35`). |
| `FAU06` | Rechazo | `TaxInclusiveAmount` igual a `LineExtensionAmount + total TaxTotal`. |
| `FAU08` / `FAU10` / `FAU12` | Rechazo | Coincidencia de `AllowanceTotalAmount`, `ChargeTotalAmount` y `PrepaidAmount` con la suma de sus bloques de detalle. |
| `FAU14` | Rechazo / Notif. | `PayableAmount` igual a `TaxInclusiveAmount - AllowanceTotalAmount + ChargeTotalAmount - PrepaidAmount + PayableRoundingAmount`. Si detecta que tu ERP restó retenciones (`WithholdingTaxTotal`), emite un mensaje explícito aclarando que **las retenciones UBL 2.1 son informativas y no se restan de `PayableAmount`**. |

### 3. Impuestos, Catálogos Oficiales DIAN 2026, Partes y DANE (`TaxConsistencyAndRatesRule`, `OfficialCatalogsRule`, `PartiesAndDaneRule`)

| Código Regla | Severidad | Qué valida |
|:---:|:---:|---|
| `FAZ09` | Rechazo / Notif. | Tarifas legales permitidas en Colombia: IVA (`01`: `0%`, `5%`, `19%`) e INC (`04`: `2%`, `4%`, `8%`, `16%`, o `0%` solo cuando la base es `0.00`). La tarifa IVA `16%` emite **Notificación** transitoria (contratos estatales celebrados antes de la Ley 1819 de 2016); cualquier otra tarifa inválida (ej. `18%`, `21%`) genera **Rechazo**. |
| `FAT01` | Rechazo | Prohíbe reportar retenciones (`05` ReteIVA, `06` ReteRenta, `07` ReteICA) dentro de `cac:TaxTotal` (deben ir en `cac:WithholdingTaxTotal`). |
| `FAT02` | Rechazo | Cuadre entre `TaxAmount` de cada bloque y la suma de sus `TaxSubtotal`. |
| `FAS01A` | Rechazo | Cuadre aritmético de cada `TaxSubtotal`, incluyendo calibración nominal **IBUA (`34`) por cada 100 mL** (`(BaseUnitMeasure / 100) × PerUnitAmount`), además del cálculo directo nominal y tributos porcentuales entre cabecera y suma de líneas. |
| `FAT03` | Rechazo | Verifica códigos de tributo contra el catálogo oficial DIAN 2026 (**23 tributos**, incluyendo `30`, `32`–`36` e `ZY`). |
| `FAD15` / `NIE018` | Rechazo | Valida `DocumentCurrencyCode` y `TipoMoneda` contra las **179 monedas ISO 4217** del catálogo oficial DIAN. |
| `FAV04` / `FAV08` | Rechazo / Notif. | Valida `@unitCode` contra los **1.093 códigos UN/ECE** oficiales (incluyendo `ML`, `MLT`, `GRS`, `MGM`) con `FAV04`; advierte con `FAV08` si `StandardItemIdentification/cbc:ID/@schemeID` no es habitual (`001`, `010`, `020`, `999`). |
| `FAJ43` / `FAK20` | Rechazo | Valida el tipo de documento fiscal (`@schemeName`, Tabla 13.2.1) de emisor y adquirente contra los **12 códigos oficiales** (incluyendo `47` PEP y `48` PPT). |
| `FAJ26` / `FAK26` | Rechazo / Notif. | Valida `TaxLevelCode` contra el catálogo oficial vigente (**6 responsabilidades** con `R-99-PN`). El código heredado `O-99` emite **Notificación** recomendando migrar a `R-99-PN`; cualquier otro código inexistente se rechaza. |
| `FAJ19` / `FAK19` | Rechazo | Valida los códigos de país ISO 3166-1 alpha-2 (**249 países**) en direcciones físicas y fiscales de emisor/adquirente (y en Nómina `NIE014`). |
| `FAJ43B` / `DAJ48` / `FAJ54` | Rechazo / Notif. | Dígito de verificación Módulo 11 de NIT (`schemeName="31"`) para emisor, adquirente y consorcios. Si tu petición JSON envió explícitamente un `customer.dv` incorrecto, la API lo corrige antes de generar el XML y el sandbox emite una **Notificación `DAJ48`** para que lo ajustes en tu ERP. |
| `FAJ24` / `FAK24` / `DSAK25` | Rechazo | Coherencia geográfica DANE contra el catálogo oficial (**33 departamentos y 1.123 municipios**, incluyendo `27493` Nuevo Belén de Bajirá): valida existencia real de departamento/municipio y prefijo de 2 dígitos. |
| `FAK04` | Notificación | Advierte si se usa Consumidor Final (`222222222222`) con `type_organization_id` distinto de Persona Natural (`2`). |
| `FAK36` | Notificación | Advierte si el adquirente identificado no tiene `customer.email` para entrega electrónica. |

### 4. Sector Salud, Operaciones Especiales, Equivalentes V1.3, Notas, DS, Nómina y RADIAN

| Documento / Dominio | Reglas validadas |
|---|---|
| **Pagos y Divisas** (`PaymentAndCurrencyRule`) | `FAN01` (forma de pago `1` Contado / `2` Crédito), `FAN03` (catálogo completo de **77 medios de pago**: 75 de `MediosPago-2.1.gc` + `71`/`72`), `FAN04` (`PaymentDueDate` obligatorio en crédito y `>= IssueDate`), `FAR01`/`FAR03`/`FAR06` (`PaymentExchangeRate` y `CalculationRate > 0` cuando la moneda es distinta de `COP`), `FAR07` (notifica si factura de exportación `02` tiene país adquirente `CO`). |
| **Sector Salud 2026** (`HealthSectorRule` — Res. 0948/2026 + DT2 v001 + DIAN 1.9) | `SS01` (`CustomizationID` `SS-CUFE`, `SS-CUDE`, `SS-POS`, `SS-SNum`, `SS-Recaudo`, `SS-Reporte`, `SS-SinAporte`), excepción **`SS-Recaudo`** (`SSR01` prohíbe extensión `Interoperabilidad/Sector Salud`; `SSR02` recomienda `InformationContentProviderParty`), `FED001` (extensión `Sector Salud`), `FED015` (`CODIGO_PRESTADOR` de **10 dígitos**), `FED020` (`MODALIDAD_PAGO` `01`–`04`), `FED025`/`FED026` (`COBERTURA_PLAN_BENEFICIOS` SISPRO `01`–`17` y `salud_cobertura.gc`), `FED136` (`NUMERO_CONTRATO` y `NUMERO_POLIZA` mutuamente excluyentes, o `FACTURA_SIN_CONTRATO` `01`–`07`), `FED061`/`FED104`/`FED105`/`FAU12` (`PrepaidPayment` máx. 4 bloques sin `@schemeID` repetido, solo `01`–`04` excluyendo `05`, y cuadre con `PrepaidAmount`), `FED010`/`CND100`/`DND100` (`InvoicePeriod` obligatorio en facturas y NC/ND del sector salud). |
| **Operaciones Especiales FE 1.9** (`SpecialOperationsAndEquivalentsRule`) | Aplicadas exclusivamente a facturas FEV (`01`/`03`/`04`): **AIU (`09`)**: `FAU_AIU` (notifica si no se identifica Administración/Imprevistos/Utilidad); **Mandatos (`11`)**: `FAM01` (`@schemeID` `0`/`1`), `FAM02` (`InformationContentProviderParty/.../cbc:ID` obligatorio) y `FAM03` (DV de NIT mandante); **Transporte (`12`)**: `FATR01` (descripción en línea de mandato transporte); **Consorcios/UT (`ShareholderParty`)**: `FAJ53` (NITs únicos, `%` en `(0, 100]` y suma `<= 100%`); **Exportación (`02`)**: `FAE01` (`DeliveryTerms`) y `FAE02` (tarifa IVA `0%` esperada). |
| **Documentos Equivalentes POS (`20`) y V1.3** (`PosDocumentRule`, `SpecialOperationsAndEquivalentsRule`) | En **POS Electrónico (`20`)** (sin límite de UVT bajo Res. 000165 de 2023): `DEEAE01` (`FabricanteSoftware`, `BeneficiosComprador`, `PuntoVenta`) y `DEEAE02` (`SubTotal` en `PuntoVenta`). En **Equivalentes V1.3 (`25`, `27`, `30`, `32`, `35`, `40`, `45`, `50`, `55`, `60`)**: `DEEAE01` exige `FabricanteSoftware` (rechazo en SPD `60` y notificación en los demás) y `DESPD01` recomienda `AccountingCostCode` en SPD `60`. |
| **Notas Crédito (`91`/`94`) y Débito (`92`/`93`)** (`CreditDebitNoteRule`, `StatefulSandboxRule`) | `CAD02`/`DAD02` (`CustomizationID` válido en FEV o códigos de documento equivalente `20`–`60` en notas de ajuste DEE), `CAB01`/`DAB01` (`BillingReference` obligatorio salvo `22`/`32` en FEV), `CAB02`/`DAB02` (prohíbe `BillingReference` en notas FEV sin referencia `22`/`32`), `CAD09`/`DAD09` (`InvoicePeriod` en notas sin referencia), `CAB04`/`DAB04` (fecha de factura referenciada `<= IssueDate`), `CAK01`/`DAK01` (`DiscrepancyResponse/ResponseCode`), `CBG04`/`DEEAD02` (notificación si el CUFE/CUDE referenciado aún no figura autorizado en el Sandbox), y **`CAD10` (stateful)** que rechaza cuando la suma de NC previas + NC actual supera el `PayableAmount` de la factura referenciada. |
| **Documento Soporte (`05`) y Nota Ajuste (`95`)** (`SupportDocumentRule`) | `DSD02` (`CustomizationID` `10` residente / `11` no residente), `DSAJ25b` (prohíbe vendedor `222222222222` o tipo de documento inválido), `DSAJ26` (país vendedor `CO` en residente vs distinto de `CO` en no residente), `DSAY13` (solo permite tributos `01`, `05`, `06`), `DSAE02` (`InvoicePeriod` en líneas de DS), `DSD04` (referencia CUDS SHA-384 y código de corrección `1`–`5`, más notificación si el DS referenciado no está en Sandbox). |
| **Nómina (`102`) y Ajuste (`103`)** (`PayrollRule`, `XsdSchemaRule`, `OfficialCatalogsRule`) | `NIE001`/`NAE001` (validación XSD oficial **V1.0.6**), `FAB27` (hash `ProveedorXML/@SoftwareSC`), `NIE024` (CUNE SHA-384), `NIE025` (CUNE en `CodigoQR`), `NIE032` (DV del empleador), `NIE014` (DANE 1.123 municipios y país ISO), `NIE016` (coherencia de `Periodo` y `TiempoLaborado >= 1`), `NIE018` (moneda ISO 4217 y `TRM > 0`), `NIE130`/`NIE133`/`NIE134` (cuadre de `DevengadosTotal`, `DeduccionesTotal` y `ComprobanteTotal`), `NAE01`/`NAE02`/`NAE03` (`TipoNota` `1`/`2`, predecesor y notificación si el CUNE predecesor no existe en Sandbox). |
| **Eventos RADIAN (`ApplicationResponse`)** (`RadianEventRule`, `StatefulSandboxRule`) | Estáticas: `AAH01` (código permitido `030`, `031`, `032`, `033`, `034`), `AAH09` (CUFE/CUDE referenciado SHA-384), `AAH10` (`IssuerParty/Person` obligatorio en `030`/`032`), `AAH11` (`ResponseCode/@listID` `01`–`04` obligatorio en `031`), `AAG01e`/`AAG02` (en `034`, receptor obligatorio DIAN `800197268` y prohibido `IssuerParty/Person`). **Stateful en Sandbox**: `LGC62` (prohíbe eventos RADIAN en facturas de Contado), `LGC09` (`032` exige `030` previo), `LGC12` (`031`/`033` exigen `030` y `032`), `LGC13` (exclusividad entre Reclamo `031` y Aceptación `033`/`034`), y `DC24c` (ventana legal de **3 días hábiles colombianos** desde `032`). |

---

## 🔍 Consulta de Estado Consistente en Sandbox (`POST /status/document/{trackId}`)

Si emites un documento en Sandbox y resulta **rechazado** (`StatusCode: "99"`), consultar posteriormente su estado mediante `POST /status/document/{trackId}` conserva fielmente ese rechazo (con su `ErrorMessage` real y código `99`) en lugar de devolver un `StatusCode: "00"` falso. Solo los documentos aprobados retornan `IsValid: "true"` y `StatusCode: "00"`.

---

## 🌐 Alcance frente a Producción (Qué solo valida la DIAN real)

El validador local cubre estructura XSD, firma, criptografía de estructura, aritmética, tributos, catálogos locales y coherencia del propio XML y tus pruebas locales. Al pasar a **Producción**, la DIAN adicionalmente verifica en tiempo real:

| Aspecto | Validación en Sandbox | Validación en Producción (DIAN) |
|---|---|---|
| **RUT y correo oficial** | Verifica formato y DV Módulo 11 (alerta `FAK36` / `DAJ48`). | Cruza razón social (`FAJ43A`) y correo registrado en el RUT (`FAJ71`). |
| **Certificado digital** | Verifica firma XAdES con Test Cert o certificado de pruebas. | Valida cadena CA acreditada ONAC, vigencia y listas de revocación CRL/OCSP (`IFE043`). |
| **Resoluciones de numeración** | Valida rango y vigencia declarados en `InvoiceControl`. | Valida existencia y estado activo de la autorización oficial en los servidores DIAN. |
| **Referencias previas y estado (NC/ND, Ajuste DS/Nómina, RADIAN)** | Con `SANDBOX_DIAN_VALIDATOR_REFERENCE_LOOKUP=true`, verifica saldo acumulado de Notas Crédito (`CAD10`), secuencia RADIAN (`LGC62`, `LGC09`, `LGC12`, `LGC13`) y ventana de **3 días hábiles colombianos** (`DC24c`). Si el documento referenciado aún no está en tu historial local del Sandbox, emite **Notificación** preventiva. | Rechaza si el documento referenciado no está autorizado ante la DIAN, pertenece a otro contribuyente o incumple el ciclo RADIAN oficial. |
| **Ventanas de fecha/hora y criptografía** | Valida formato ISO, zona horaria `-05:00` (`FAD11`), ventana hábil de 3 días RADIAN (`DC24c`) y hash SHA-384 exacto de `SoftwareSecurityCode` / `SoftwareSC` (`FAB27`). | Aplica márgenes exactos de días calendario/hábiles respecto al reloj oficial de los servidores DIAN (`FAD11`, `DC24c`, `LGC14`). |
