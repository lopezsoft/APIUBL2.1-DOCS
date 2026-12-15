---
sidebar_position: 2
title: Validador Técnico DIAN
description: Validador nativo del Sandbox que verifica el XML firmado real frente a esquemas XSD UBL 2.1 y reglas del Anexo Técnico DIAN (Rechazos 99 vs Notificaciones 00).
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# 🛡️ Validador Técnico DIAN — MATIAS API Sandbox

El Sandbox incorpora un **validador nativo del Anexo Técnico DIAN** que analiza el **XML firmado real** generado por MATIAS API (Factura Electrónica, Exportación, Contingencia, Sector Salud, POS Electrónico, Documento Soporte, Notas Crédito/Débito, Nómina Electrónica y Eventos RADIAN `ApplicationResponse`) antes de devolver la respuesta simulada.

Esto permite detectar inconsistencias aritméticas, errores de esquema XML UBL 2.1, tarifas tributarias ilegales, códigos DANE incoherentes, rangos de resolución vencidos o desajustes en notas antes de dar el paso a **Producción**.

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
| **`strict`** *(por defecto)* | Aplica validación XSD UBL 2.1 oficial y todas las reglas del Anexo Técnico DIAN. Cualquier rechazo bloqueante responde `StatusCode: "99"`. | Pruebas finales de integración ERP y certificación antes de pasar a Producción. |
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

## 📋 Catálogo de Reglas Validadas en Sandbox {#catalogo-de-reglas}

### 1. Esquema XSD, Sobre DIAN y Firma Digital

| Código Regla | Severidad | Qué valida |
|:---:|:---:|---|
| `FAD06` | Rechazo | Validación estructural contra los esquemas XSD oficiales DIAN UBL 2.1 (`Invoice`, `CreditNote`, `DebitNote`, `ApplicationResponse`) y presencia de `DianExtensions`. |
| `IFE044` | Rechazo | Presencia y estructura completa de firma digital XAdES-EPES (`ds:SignatureValue` y `ds:X509Certificate`). |
| `FAB27` | Rechazo | Formato SHA-384 hexadecimal (96 caracteres) de `SoftwareSecurityCode`. |
| `FAB28` | Notificación | Verifica que `AuthorizationProviderID` corresponda al NIT de la DIAN (`800197268`). |
| `FAD07` | Rechazo | Consistencia entre `ProfileExecutionID` (`1` o `2`) y `cbc:UUID/@schemeID`. |
| `FAD09B` | Rechazo | Vigencia de fechas de la resolución (`StartDate`–`EndDate`), coincidencia de prefijo autorizado y consecutivo dentro del rango (`From`–`To`). |
| `FAD11` | Rechazo | Formato válido `YYYY-MM-DD` en `IssueDate` y hora colombiana obligatoria `-05:00` en `IssueTime`. |
| `FAD12` / `DEEAD01` | Rechazo | Estructura SHA-384 hexadecimal de 96 caracteres del CUFE/CUDE/CUDS en `cbc:UUID`. |
| `FAD13` | Rechazo | Inclusión del CUFE/CUDE/CUDS dentro de la URL de `sts:QRCode`. |
| `FAD16` | Rechazo | Coincidencia entre `cbc:LineCountNumeric` y el número real de líneas del documento. |

### 2. Aritmética de Líneas y Totales Monetarios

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

### 3. Impuestos, Tarifas, Partes y DANE

| Código Regla | Severidad | Qué valida |
|:---:|:---:|---|
| `FAZ09` | Rechazo | Tarifas legales permitidas en Colombia: IVA (`01`: `0%`, `5%`, `19%`) e INC (`04`: `2%`, `4%`, `8%`, `16%`, o `0%` solo cuando la base es `0.00`). |
| `FAT01` | Rechazo | Prohíbe reportar retenciones (`05` ReteIVA, `06` ReteRenta, `07` ReteICA) dentro de `cac:TaxTotal` (deben ir en `cac:WithholdingTaxTotal`). |
| `FAT02` | Rechazo | Cuadre entre `TaxAmount` de cada bloque y la suma de sus `TaxSubtotal`. |
| `FAS01A` | Rechazo | Cuadre aritmético de cada `TaxSubtotal` (`TaxableAmount × Percent / 100` o `BaseUnitMeasure × PerUnitAmount` en nominales) y conciliación entre cabecera y suma de líneas. |
| `FAJ43B` / `DAJ48` / `FAJ54` | Rechazo / Notif. | Dígito de verificación Módulo 11 de NIT (`schemeName="31"`) para emisor, adquirente y consorcios. Si tu petición JSON envió explícitamente un `customer.dv` incorrecto, la API lo corrige antes de generar el XML y el sandbox emite una **Notificación `DAJ48`** para que lo ajustes en tu ERP. |
| `FAK24` / `DSAK25` | Rechazo | Coherencia geográfica DANE en direcciones colombianas (`CO`): los primeros 2 dígitos del municipio (`05001`) deben corresponder al departamento (`05`). |
| `FAK04` | Notificación | Advierte si se usa Consumidor Final (`222222222222`) con `type_organization_id` distinto de Persona Natural (`2`). |
| `FAK36` | Notificación | Advierte si el adquirente identificado no tiene `customer.email` para entrega electrónica. |

### 4. Pagos, Divisas, Notas, Documento Soporte, POS, Nómina y RADIAN

| Documento / Dominio | Reglas validadas |
|---|---|
| **Pagos y Divisas** | `FAN01` (forma de pago `1` Contado / `2` Crédito), `FAN03` (tabla oficial de medios de pago), `FAN04` (`PaymentDueDate` obligatorio en crédito y `>= IssueDate`), `FAR01`/`FAR03`/`FAR06` (`PaymentExchangeRate` y `CalculationRate > 0` cuando la moneda es distinta de `COP`), `FAR07` (notifica si factura de exportación `02` tiene país adquirente `CO`). |
| **Notas Crédito (`91`) y Débito (`92`)** | `CAD02`/`DAD02` (`CustomizationID` válido), `CAB01`/`DAB01` (`BillingReference` obligatorio salvo `22`/`32`), `CAB02`/`DAB02` (prohíbe `BillingReference` cuando `CustomizationID` es `22`/`32`), `CAD09`/`DAD09` (`InvoicePeriod` en notas sin referencia), `CAB04`/`DAB04` (fecha de factura referenciada `<= IssueDate`), `CAK01`/`DAK01` (`DiscrepancyResponse/ResponseCode`), `CBG04`/`DEEAD02` (notificación si el CUFE/CUDE referenciado aún no figura autorizado en el Sandbox). |
| **Documento Soporte (`05`) y Nota Ajuste (`95`)** | `DSD02` (`CustomizationID` `10` residente / `11` no residente), `DSAJ25b` (prohíbe vendedor `222222222222` o tipo de documento inválido), `DSAJ26` (país vendedor `CO` en residente vs distinto de `CO` en no residente), `DSAY13` (solo permite tributos `01`, `05`, `06`), `DSAE02` (`InvoicePeriod` en líneas de DS), `DSD04` (referencia CUDS SHA-384 y código de corrección `1`–`5`, más notificación si el DS referenciado no está en Sandbox). |
| **Documento Equivalente POS (`20`)** | `DEEAE01` (extensiones obligatorias `FabricanteSoftware`, `BeneficiosComprador` y `PuntoVenta`), `DEEAF01` (tope legal de **5 UVT** antes de impuestos), `DEEAE02` (notificación si `SubTotal` en `PuntoVenta` difiere de `LineExtensionAmount`). |
| **Nómina (`102`) y Ajuste (`103`)** | `NIE024` (CUNE SHA-384), `NIE025` (CUNE en `CodigoQR`), `NIE032` (DV del empleador), `NIE014` (DANE de generación, empleador y trabajador), `NIE016` (coherencia de `Periodo` y `TiempoLaborado >= 1`), `NIE018` (`TRM > 0` en moneda no COP), `NIE130`/`NIE133`/`NIE134` (cuadre de `DevengadosTotal`, `DeduccionesTotal` y `ComprobanteTotal`), `NAE01`/`NAE02`/`NAE03` (`TipoNota` `1`/`2`, predecesor y notificación si el CUNE predecesor no existe en Sandbox). |
| **Eventos RADIAN (`ApplicationResponse`)** | `AAH01` (código permitido `030`, `031`, `032`, `033`, `034`), `AAH09` (CUFE/CUDE referenciado SHA-384), `AAH10` (`IssuerParty/Person` obligatorio en `030`/`032`), `AAH11` (`ResponseCode/@listID` `01`–`04` obligatorio en `031`), `AAG01e`/`AAG02` (en `034`, receptor obligatorio DIAN `800197268` y prohibido `IssuerParty/Person`). |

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
| **Referencias previas (NC/ND, Ajuste DS/Nómina, RADIAN)** | Busca el CUFE/CUDE/CUNE en tu historial local del Sandbox; si no existe emite **Notificación**. | Rechaza si el documento referenciado no está autorizado ante la DIAN o pertenece a otro contribuyente. |
| **Ventanas de fecha/hora** | Valida formato ISO y zona horaria `-05:00` (`FAD11`). | Aplica márgenes exactos de días calendario/hábiles respecto al reloj oficial DIAN (`FAD11`, `DC24c`, `LGC14`). |
