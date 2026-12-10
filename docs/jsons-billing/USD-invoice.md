---
sidebar_position: 17
---
# Factura en USD

A continuación se muestra un ejemplo de un JSON que representa una factura nacional (`type_document_id: 7`) con referencia en dólares. Este JSON se puede utilizar para pruebas o para simular una factura real.

:::info Contrato de moneda (`COP` → `USD`)
- `currency_id: 272` es **Peso Colombiano (COP)**; todos los importes del JSON deben expresarse en **COP** y el PDF los convierte automáticamente dividiendo por `exchange_rate`.
- `payment_exchange_rate.currency_id: 188` corresponde a **USD** (habilitada en **Ajustes → Monedas**).
- Desde **API v3.7.5**, `base_rate` es opcional porque el backend asigna `exchange_rate` automáticamente en `<cbc:SourceCurrencyBaseRate>` para cumplir la regla DIAN `FAR03`; en versiones anteriores o por compatibilidad debe enviarse igual a `exchange_rate`.
:::

```json title="invoice_usd.json"
{
  "resolution_number":"18764074347312",
  "prefix":"LZT",
  "document_number":"2055",
  "operation_type_id": 1,
  "type_document_id": 7,
  "currency_id": 272,
  "payments": [
    {
      "payment_method_id": 1,
      "means_payment_id": 42,
      "value_paid": "4243.80"
    }
  ],
  "payment_exchange_rate": {
    "exchange_rate": "4243.80",
    "rate_date": "2025-05-05",
    "currency_id": 188
  },
  "lines": [
    {
      "invoiced_quantity": "1.00",
      "quantity_units_id": "1093",
      "um": "UNI",
      "line_extension_amount": "4243.80",
      "free_of_charge_indicator": false,
      "description": "HONORARIOS REPRESENTACION LEGAL ECUADOR",
      "code": "999-001",
      "type_item_identifications_id": "4",
      "reference_price_id": "1",
      "price_amount": "4243.80",
      "base_quantity": 1.00
    }
  ],
  "customer": {
    "country_id": "239",
    "identity_document_id": "10",
    "type_organization_id": 1,
    "company_name": "AMAZON",
    "dni": "444444055",
    "address": "NORTE DE VIRGINIA H10",
    "city_name": "VIRGINIA",
    "postal_code": "110121"
  },
  "legal_monetary_totals": {
    "line_extension_amount": "4243.80",
    "tax_exclusive_amount": "0",
    "tax_inclusive_amount": "4243.80",
    "payable_amount": 4243.80
  }
}
```

