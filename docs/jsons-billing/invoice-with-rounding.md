---
sidebar_position: 34
---

# Factura con Redondeo (PayableRoundingAmount)

Ejemplo de documento electrónico UBL 2.1 (aplica para **Factura de Venta**, **Exportación**, **Contingencia**, **Notas Crédito/Débito**, **Documento Soporte** y **POS Electrónico**) que incluye un ajuste por redondeo mediante `payable_rounding_amount` (o su alias `rounding`).

Emite el nodo `<cbc:PayableRoundingAmount currencyID="...">` dentro de `<cac:LegalMonetaryTotal>` (o `<cac:RequestedMonetaryTotal>` en Notas Débito) justo antes de `<cbc:PayableAmount>`, permitiendo cuadrar diferencias de decimales frente a la regla **FAU14** de la DIAN y conservándose automáticamente en los reenvíos (`POST /documents/{uuid}/resend`).

## JSON de Ejemplo (Redondeo positivo +0.76)

```json title="invoice-with-rounding.json"
{
    "resolution_number": "18764112492320",
    "prefix": "LZT",
    "notes": "Factura de ejemplo con ajuste por redondeo positivo (cbc:PayableRoundingAmount).",
    "document_number": "6022",
    "report_header": {
        "uuid": "101413670038274164",
        "vars": [
            {
                "filename": "sucursal",
                "value": "Bodega Principal Cali"
            },
            {
                "filename": "direccion",
                "value": "Zona Franca Palmaseca Bodega 5"
            },
            {
                "filename": "celular",
                "value": "315 112 4411"
            }
        ]
    },
    "graphic_representation": 0,
    "send_email": 1,
    "operation_type_id": 1,
    "type_document_id": 7,
    "payments": [
        {
            "payment_method_id": 1,
            "means_payment_id": 10,
            "value_paid": "227.00"
        }
    ],
    "order_reference": {
        "reference_number": "4541212",
        "reference_date": "2025-06-01"
    },
    "document_signature": {
        "cashier": "Nombre del cajero(a)",
        "cashier_title": "Firma Cajero(a)",
        "seller": "Nombre del vendedor(a)",
        "seller_title": "Firma del vendedor(a)"
    },
    "customer": {
        "identity_document_id": "3",
        "company_name": "LOPEZ GOMEZ LEWIS OSWALDO",
        "dni": "1063279307",
        "email": "lopezsoft.com@gmail.com"
    },
    "lines": [
        {
            "invoiced_quantity": "2",
            "quantity_units_id": "1093",
            "line_extension_amount": "101.00",
            "free_of_charge_indicator": false,
            "description": "TIJERA NECROPSIA AVES",
            "code": "HMT83",
            "type_item_identifications_id": "4",
            "reference_price_id": "1",
            "price_amount": "50.50",
            "base_quantity": "1",
            "um": "M",
            "tax_totals": [
                {
                    "tax_id": "1",
                    "tax_amount": "19.19",
                    "taxable_amount": "101.00",
                    "percent": 19
                }
            ]
        },
        {
            "invoiced_quantity": "2",
            "quantity_units_id": "1093",
            "line_extension_amount": "101.00",
            "free_of_charge_indicator": false,
            "description": "TIJERA NECROPSIA AVES 2",
            "code": "HMT84",
            "type_item_identifications_id": "4",
            "reference_price_id": "1",
            "price_amount": "50.50",
            "base_quantity": "1",
            "um": "M",
            "tax_totals": [
                {
                    "tax_id": "1",
                    "tax_amount": "5.05",
                    "taxable_amount": "101.00",
                    "percent": 5
                }
            ]
        }
    ],
    "legal_monetary_totals": {
        "line_extension_amount": "202.00",
        "tax_exclusive_amount": "202.00",
        "tax_inclusive_amount": "226.24",
        "payable_rounding_amount": "0.76",
        "payable_amount": "227.00"
    },
    "tax_totals": [
        {
            "tax_id": "1",
            "tax_amount": "19.19",
            "taxable_amount": "101.00",
            "percent": 19
        },
        {
            "tax_id": "1",
            "tax_amount": "5.05",
            "taxable_amount": "101.00",
            "percent": 5
        }
    ]
}
```

## XML UBL 2.1 Generado (`<cac:LegalMonetaryTotal>`)

```xml
<cac:LegalMonetaryTotal>
    <cbc:LineExtensionAmount currencyID="COP">202.00</cbc:LineExtensionAmount>
    <cbc:TaxExclusiveAmount currencyID="COP">202.00</cbc:TaxExclusiveAmount>
    <cbc:TaxInclusiveAmount currencyID="COP">226.24</cbc:TaxInclusiveAmount>
    <cbc:PayableRoundingAmount currencyID="COP">0.76</cbc:PayableRoundingAmount>
    <cbc:PayableAmount currencyID="COP">227.00</cbc:PayableAmount>
</cac:LegalMonetaryTotal>
```

## Variantes de Prueba

### 1. Redondeo negativo (`-0.24`, excepción DIAN `VLR01`)

`cbc:PayableRoundingAmount` es la única etiqueta monetaria que admite valores negativos según el Anexo Técnico de la DIAN:

```json
"payments": [
    {
        "payment_method_id": 1,
        "means_payment_id": 10,
        "value_paid": "226.00"
    }
],
"legal_monetary_totals": {
    "line_extension_amount": "202.00",
    "tax_exclusive_amount": "202.00",
    "tax_inclusive_amount": "226.24",
    "payable_rounding_amount": "-0.24",
    "payable_amount": "226.00"
}
```

Emite en el XML: `<cbc:PayableRoundingAmount currencyID="COP">-0.24</cbc:PayableRoundingAmount>`.

### 2. Alias `rounding` (en raíz o dentro de `legal_monetary_totals`)

Si tu integración envía `"rounding": "0.76"` en la raíz del JSON (o dentro de `legal_monetary_totals`) en lugar de `payable_rounding_amount`, también es aceptado. El orden de precedencia determinista es:

1. `legal_monetary_totals.payable_rounding_amount` *(recomendado)*
2. `legal_monetary_totals.rounding` *(alias anidado)*
3. `rounding` *(alias en la raíz del JSON)*

### 3. Valor cero (`"0.00"`)

Si envías `"payable_rounding_amount": "0.00"` (con `"payable_amount": "226.24"`), o si omites el campo, la etiqueta `<cbc:PayableRoundingAmount>` **se omite** del XML.

## Notas Importantes

- **Posición XSD UBL 2.1 (`MonetaryTotalType`)**: `<cbc:PayableRoundingAmount>` se ubica después de `<cbc:PrepaidAmount>` (si existe) y justo antes de `<cbc:PayableAmount>`. En Notas Débito se incluye dentro de `<cac:RequestedMonetaryTotal>`.
- **Valores permitidos (`HTTP 422`)**: Acepta `string` o `number` numérico con punto decimal (`.`), positivo o negativo. Valores no numéricos (por ejemplo `"0,76"` o texto) son rechazados con HTTP `422`.
- **Representación gráfica PDF**: Al enviar `"graphic_representation": 1`, cuando el redondeo es distinto de cero las plantillas PDF estándar (y el PDF de recepción) muestran automáticamente la fila **`Ajuste por redondeo`** (`+ $ 0,76` o `- $ 0,24`).
- **Reenvíos**: `POST /documents/{uuid}/resend` conserva `payable_rounding_amount` al reconstruir el documento.

Para más detalles, consulta [Campos del Request — `rounding`](/docs/billing-fields#rounding) y [`legal_monetary_totals`](/docs/billing-fields#legal_monetary_totals).
