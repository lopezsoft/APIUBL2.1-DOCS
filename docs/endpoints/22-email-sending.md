---
sidebar_position: 22
sidebar_label: 📤 Envío y Reenvío de Correos
description: "Envío de correos libres con adjuntos base64 (POST /documents/sendmail/to) y reenvío por CUFE/CUDE de documentos validados por la DIAN (POST /documents/sendmail/{trackId})."
keywords: [sendmail, sendmail/to, correo, email, reenviar factura, adjuntos, base64, trackId, cufe]
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# 📤 Envío y Reenvío de Correos {#envio-correos}

:::warning Autenticación Requerida
Incluir en todos los endpoints de esta sección el header: `Authorization: Bearer {token}`
:::

:::info Parámetro Multi-Tenant: `client_uuid`
Si operas como **Casa de Software**, envía `?client_uuid={{client_uuid}}` para enviar correos en nombre de una empresa cliente.
```http
GET {{url}}/company/customers
Authorization: Bearer {token}
```
:::

| Endpoint | Uso principal | Adjuntos | Marca blanca aplicada |
|---|---|---|---|
| [`POST /documents/sendmail/to`](#sendmail-to) | Correo libre personalizado a uno o varios destinatarios | Archivos `documents` (base64) + `attachments` | `CUSTOM` ([ver Marca Blanca](./21-email-branding.md)) |
| [`POST /documents/sendmail/{trackId}`](#sendmail-trackid) | Reenvío de un documento electrónico ya validado por la DIAN | ZIP oficial (PDF + AttachedDocument) + `attachments` del documento | `INVOICE` ([ver Marca Blanca](./21-email-branding.md)) |

> Para auditar entregas y rebotes usa [Registros de Email](./19-email-logs.md). Para reenviar correos de eventos RADIAN usa [`POST /events/sendmail/{trackId}`](./07-events-radian.md#reenvio-correo), y para revisar tu cuota anual de envíos consulta [Almacenamiento y Correos del Plan](./09-memberships-health.md#server-stats).

---

## ✉️ Envío de Correo Libre — `POST /documents/sendmail/to` {#sendmail-to}

```http
POST {{url}}/documents/sendmail/to?client_uuid={{client_uuid}}
Authorization: Bearer {token}
Content-Type: application/json
```

Permite enviar de forma asíncrona un correo libre con asunto, título, mensaje personalizado y archivos codificados en base64. Aplica la marca blanca `CUSTOM` (logo, `primary_color`, `footer_text`, `secondary_color`; ver [Marca Blanca de Correos](./21-email-branding.md)) y la configuración de remitente y copia de la empresa ([Configuración de la Empresa](./11-company.md#configuracion)).

**Parámetros:**

| Nombre | Ubicación | Requerido | Descripción |
|---|---|---|---|
| `client_uuid` | query | No | UUID del cliente (Multi-Tenant). |

**Body:**

| Campo | Tipo | Requerido | Default | Descripción |
|---|---|---|---|---|
| `email_to` | string | ✅ Sí | — | Una o varias direcciones separadas por `,` o `;` (más de 10 caracteres en total). Los espacios en blanco se eliminan automáticamente. |
| `subject` | string | No | `"Titulo del correo"` | Asunto del correo. |
| `title` | string | No | `"Titulo del correo"` | Título principal del cuerpo del correo. |
| `message` | string | No | `"Mensaje del correo"` | Texto del cuerpo del correo. |
| `documents` | array | No | `[]` | Archivos principales a adjuntar: arreglo de objetos con `name`, `content` (base64) y `mime`. |
| `attachments` | array | No | `[]` | Adjuntos adicionales del usuario (máximo 4), con la misma estructura del campo [`attachments`](/docs/billing-fields#attachments-new) de la emisión (`filename`, `content`, `content_type`). |

### Ejemplos — `/documents/sendmail/to` {#ejemplos-sendmail-to}

<Tabs>
<TabItem value="curl" label="cURL">

```bash
curl -X POST "{{url}}/documents/sendmail/to" \
  -H "Authorization: Bearer {token}" \
  -H "Accept: application/json" \
  -H "Content-Type: application/json" \
  -d '{
    "email_to": "compras@cliente-ejemplo.com;contabilidad@cliente-ejemplo.com",
    "subject": "Factura LZT836",
    "title": "Factura electrónica LZT836",
    "message": "Adjuntamos su factura electrónica y soportes.",
    "documents": [
      {
        "name": "factura-LZT836.pdf",
        "content": "JVBERi0xLjQK...",
        "mime": "application/pdf"
      }
    ],
    "attachments": [
      {
        "filename": "orden-compra.pdf",
        "content": "JVBERi0xLjQK...",
        "content_type": "application/pdf"
      }
    ]
  }'
```

</TabItem>
<TabItem value="js" label="JavaScript (Axios)">

```js
const response = await axios.post(
  `${url}/documents/sendmail/to`,
  {
    email_to: 'compras@cliente-ejemplo.com;contabilidad@cliente-ejemplo.com',
    subject: 'Factura LZT836',
    title: 'Factura electrónica LZT836',
    message: 'Adjuntamos su factura electrónica y soportes.',
    documents: [
      { name: 'factura-LZT836.pdf', content: pdfBase64, mime: 'application/pdf' }
    ],
    attachments: [
      { filename: 'orden-compra.pdf', content: attachmentBase64, content_type: 'application/pdf' }
    ]
  },
  { headers: { Authorization: `Bearer ${token}`, Accept: 'application/json' } }
);
```

</TabItem>
<TabItem value="php" label="PHP (Guzzle)">

```php
$response = $client->post("{$url}/documents/sendmail/to", [
    'headers' => [
        'Authorization' => "Bearer {$token}",
        'Accept'        => 'application/json',
    ],
    'json' => [
        'email_to'    => 'compras@cliente-ejemplo.com;contabilidad@cliente-ejemplo.com',
        'subject'     => 'Factura LZT836',
        'title'       => 'Factura electrónica LZT836',
        'message'     => 'Adjuntamos su factura electrónica y soportes.',
        'documents'   => [
            [
                'name'    => 'factura-LZT836.pdf',
                'content' => $pdfBase64,
                'mime'    => 'application/pdf',
            ],
        ],
        'attachments' => [
            [
                'filename'     => 'orden-compra.pdf',
                'content'      => $attachmentBase64,
                'content_type' => 'application/pdf',
            ],
        ],
    ],
]);
```

</TabItem>
</Tabs>

<details>
<summary>✅ Respuesta Exitosa (HTTP 200) y Errores Comunes</summary>

El envío es asíncrono: la respuesta confirma que el proceso inició y no devuelve la lista de destinatarios.

```json
{
  "message": "Se ha iniciado el proceso de envío del correo electrónico.",
  "success": true
}
```

- **HTTP 400** (`email_to` ausente o con 10 caracteres o menos): `Debe indicar, al menos un correo, a donde desea enviar el documento.`
- **HTTP 413**: Cuota de almacenamiento excedida al guardar `attachments`.
- También aplican las validaciones de destinatarios y lista de supresión descritas en [Validación de Destinatarios](#validacion-destinatarios).

</details>

---

## 🔁 Reenvío de Documento Validado — `POST /documents/sendmail/{trackId}` {#sendmail-trackid}

```http
POST {{url}}/documents/sendmail/{trackId}?client_uuid={{client_uuid}}
Authorization: Bearer {token}
Content-Type: application/json
```

Reenvía por CUFE/CUDE un documento electrónico ya validado por la DIAN (factura, nota crédito/débito, documento soporte o POS) al adquirente u otros destinatarios. Adjunta el ZIP oficial (PDF + AttachedDocument) más los adjuntos que haya cargado el usuario (el PDF no se adjunta suelto) y aplica la marca blanca `INVOICE` ([Marca Blanca de Correos](./21-email-branding.md)).

**Parámetros:**

| Nombre | Ubicación | Requerido | Descripción |
|---|---|---|---|
| `trackId` | path | ✅ Sí | CUFE/CUDE (`XmlDocumentKey`) de un documento de la empresa. |
| `client_uuid` | query | No | UUID del cliente (Multi-Tenant). |

**Body:**

| Campo | Tipo | Requerido | Descripción |
|---|---|---|---|
| `email_to` | string | ✅ Sí | Una o varias direcciones separadas por `,` o `;` (más de 10 caracteres en total). **No puede contener espacios**. |

### Ejemplos — `/documents/sendmail/{trackId}` {#ejemplos-sendmail-trackid}

<Tabs>
<TabItem value="curl" label="cURL">

```bash
curl -X POST "{{url}}/documents/sendmail/{{trackId}}" \
  -H "Authorization: Bearer {token}" \
  -H "Accept: application/json" \
  -H "Content-Type: application/json" \
  -d '{"email_to": "compras@cliente-ejemplo.com;contabilidad@cliente-ejemplo.com"}'
```

</TabItem>
<TabItem value="js" label="JavaScript (Axios)">

```js
const response = await axios.post(
  `${url}/documents/sendmail/${trackId}`,
  { email_to: 'compras@cliente-ejemplo.com;contabilidad@cliente-ejemplo.com' },
  { headers: { Authorization: `Bearer ${token}`, Accept: 'application/json' } }
);
```

</TabItem>
<TabItem value="php" label="PHP (Guzzle)">

```php
$response = $client->post("{$url}/documents/sendmail/{$trackId}", [
    'headers' => ['Authorization' => "Bearer {$token}", 'Accept' => 'application/json'],
    'json'    => ['email_to' => 'compras@cliente-ejemplo.com;contabilidad@cliente-ejemplo.com'],
]);
```

</TabItem>
</Tabs>

<details>
<summary>✅ Respuesta Exitosa (HTTP 200)</summary>

```json
{
  "message": "Se ha iniciado el proceso de envío del correo electrónico.",
  "success": true
}
```

</details>

<details>
<summary>❌ Otros errores de <code>/sendmail/&#123;trackId&#125;</code></summary>

| HTTP | `message` |
|---|---|
| 400 | `Debe indicar, al menos un correo, a donde desea enviar el documento.` |
| 404 | `El trackId del documento no existe en la base de datos.` |
| 409 | `El documento no está validado por la DIAN y no puede enviarse por correo.` |
| 404 | `No se encontró el documento para el envío de correo.` |
| 400 | `No se puede enviar un correo electrónico a consumidor final.` |
| 400 | `El documento nómina electrónica no está soportado para el envío de email.` |
| 409 | `El documento {id} ya tiene N trabajo(s) de envío en proceso. Intente más tarde.` |
| 400 | `Límite de destinatarios excedido. Máximo permitido: X, solicitados: Y` |
| 400 | `No se pudo enviar el email a ningún destinatario. Errores: ...` |
| 500 | `Error interno del servidor. Hay espacios en blanco en la lista de correos electrónicos.` (incluye `reference`) |

</details>

---

## 🛡️ Validación de Destinatarios y Lista de Supresión {#validacion-destinatarios}

Antes de encolar el correo, en **ambos endpoints** (`/sendmail/to` y `/sendmail/{trackId}`) se valida **cada** destinatario: el formato de la dirección y que su dominio pueda recibir correo. Si **una sola** dirección no puede recibir correo, se bloquea el envío completo con HTTP `400`:

```json
{
  "success": false,
  "message": "El envío fue bloqueado automáticamente porque la(s) siguiente(s) dirección(es) no puede(n) recibir correo. Verifique que estén bien escritas: compras@dominio-inexistente.com (el dominio dominio-inexistente.com no existe o no recibe correo), ventas@ (formato inválido)"
}
```

Si algún destinatario figura en la lista de supresión (por rebotes permanentes o quejas de spam anteriores), también se bloquea con HTTP `400`: `El envío fue bloqueado automáticamente porque la(s) siguiente(s) dirección(es) de destinatario(s) se encuentra(n) en nuestra lista de supresión (...)`.

Esta validación ocurre antes de buscar el documento: un correo inválido responde `400` aunque el `trackId` no exista.

---

## 🔗 Otros Endpoints Relacionados con Correos {#otros-correos}

- [Registros de Email](./19-email-logs.md) — Consultar historial de entregas, rebotes, aperturas y avisos de no entregados.
- [Marca Blanca de Correos](./21-email-branding.md) — Personalizar logo, colores y textos de correos `INVOICE`, `EVENT` y `CUSTOM`.
- [Reenvío de correo de Eventos RADIAN](./07-events-radian.md#reenvio-correo) — `POST /events/sendmail/{trackId}`.
- [Verificación de correo de cuenta](./01-intro-auth.md#verificacion-correo) — `POST /email/verification-notification`.
- [Almacenamiento y cuota de correos del plan](./09-memberships-health.md#server-stats) — `GET /memberships/server-stats/emails`.
