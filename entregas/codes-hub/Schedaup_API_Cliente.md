# Schedaup API: guía para clientes

Con esta API puedes:

- **Comprar códigos digitales**: tarjetas de regalo, PSN, Steam, etc. Los códigos llegan en la misma respuesta.
- **Hacer recargas directas a juegos**: diamantes, gemas, etc. Se acreditan en la cuenta del jugador.

Todo se paga con tu **saldo prepagado**.

---

## 1. Datos de conexión

| | |
|---|---|
| **URL base** | `https://schedaup-api-production.up.railway.app` |
| **Formato** | JSON (`Content-Type: application/json`) |
| **Autenticación** | HTTP Basic: `client_id` como usuario y `client_secret` como contraseña |
| **IP** | Solo se aceptan peticiones desde las IP que nos indicaste (lista blanca) |

Ejemplo de cabecera:

```
Authorization: Basic base64(client_id:client_secret)
```

```bash
curl -u "TU_CLIENT_ID:TU_CLIENT_SECRET" https://schedaup-api-production.up.railway.app/v1/ping
```

> Guarda el `client_secret` en tu servidor. Nunca lo pongas en una app o página web que vean tus usuarios.

### Límites

- Cada cliente tiene un máximo de peticiones por minuto (por defecto 60). Si lo pasas, recibes `429 rate_limited` con la cabecera `Retry-After: 60`.
- Si una IP falla la autenticación muchas veces en un minuto (20), queda bloqueada durante ese minuto.

### Credenciales de prueba (sandbox)

Podemos darte credenciales de prueba. Usan la misma URL y las mismas rutas, pero las recargas son simuladas: no llegan a ningún juego. Ver [sección 7](#7-pruebas-sandbox).

---

## 2. Conceptos importantes

### `request_id`: nunca se cobra dos veces

Cada compra o recarga lleva un `request_id` que generas tú (recomendado: un UUID).

- Si repites la petición con el **mismo** `request_id`, por ejemplo porque se cortó tu conexión, recibes **la misma** orden o recarga y **no se cobra de nuevo**.
- Si usas un `request_id` que ya usaste con **otro** producto, recibes `409 request_id_conflict`.
- Caracteres permitidos: letras, números y `. _ : -`. Máximo 100.

Ante un timeout o un error de red, **reintenta siempre con el mismo `request_id`**. Nunca generes uno nuevo para la misma compra.

### Formato de errores

Todos los errores tienen esta forma:

```json
{
  "error": "insufficient_balance",
  "message": "Saldo insuficiente",
  "details": {}
}
```

Usa el campo `error` (código fijo) para decidir qué hacer. `message` es texto para mostrar o guardar en tus logs.

---

## 3. Cuenta

### `GET /v1/ping`: comprobar credenciales

Sirve para comprobar tus credenciales y ver con qué IP te recibimos.

```json
{ "ok": true, "client": "MI_TIENDA", "ip": "190.12.34.56", "sandbox": false }
```

### `GET /v1/balance`: saldo

```json
{ "balance": 250.00, "currency": "USD" }
```

---

## 4. Códigos digitales

### `GET /v1/catalog`: productos

Devuelve solo los productos habilitados para ti, con tu precio y el stock disponible.

| Parámetro | Descripción |
|---|---|
| `name` | Filtra por nombre (contiene) |
| `sku` | SKU exacto |
| `brand` | Marca exacta |
| `in_stock` | `true` = solo con stock |
| `page`, `page_size` | Paginación (`page_size` máx. 100, por defecto 50) |

```json
{
  "products": [
    {
      "sku": "PSN-20-US",
      "name": "PlayStation Network $20 USA",
      "brand": "PlayStation",
      "category": "Gift Cards",
      "region": "US",
      "price": 19.20,
      "currency": "USD",
      "available": true,
      "stock": 35
    }
  ],
  "page": 1,
  "page_size": 50,
  "total": 1
}
```

### `POST /v1/orders`: comprar

La compra es inmediata: si hay saldo y stock, **los códigos vienen en la respuesta**.

```json
{
  "request_id": "6f1c2a8e-3b7d-4c55-9d1e-0a2b3c4d5e6f",
  "product_sku": "PSN-20-US",
  "quantity": 2
}
```

`quantity`: de 1 a 100.

Respuesta:

```json
{
  "order_id": "ORD-000123",
  "request_id": "6f1c2a8e-3b7d-4c55-9d1e-0a2b3c4d5e6f",
  "status": "completed",
  "product_sku": "PSN-20-US",
  "product_name": "PlayStation Network $20 USA",
  "quantity": 2,
  "unit_price": 19.20,
  "total": 38.40,
  "currency": "USD",
  "codes": [
    { "code": "XXXX-XXXX-XXXX", "pin": null, "serial": null, "expires_at": null },
    { "code": "YYYY-YYYY-YYYY", "pin": null, "serial": null, "expires_at": null }
  ],
  "created_at": "2026-12-02T15:04:05Z",
  "balance_after": 211.60
}
```

Si la compra falla (sin saldo o sin stock), **no se cobra nada** y puedes reintentar con el mismo `request_id`.

| HTTP | `error` | Qué significa |
|---|---|---|
| 404 | `product_not_found` | Ese SKU no está habilitado para ti |
| 409 | `request_id_conflict` | Ese `request_id` ya se usó con otro producto o cantidad |
| 422 | `insufficient_balance` | No te alcanza el saldo |
| 422 | `insufficient_stock` | No hay suficientes códigos. `details.available` dice cuántos hay |

### `GET /v1/orders/{request_id}`: consultar una orden

Devuelve la misma estructura que la compra. Si no existe, responde `404 order_not_found`.

### `GET /v1/orders`: historial

Parámetros: `start_date` y `end_date` (`AAAA-MM-DD`, la fecha final se incluye), `page` y `page_size` (máx. 100).

```json
{ "orders": [ { "...": "igual que una orden" } ], "page": 1, "page_size": 50, "total": 12 }
```

---

## 5. Recargas directas a juegos

### Flujo

```
1. GET  /v1/topups/catalog    → qué recargas tienes y qué datos pide cada una
2. GET  /v1/topups/servers    → (solo si pide "server") lista de servidores
3. POST /v1/topups/validate   → compruebas la cuenta del jugador y ves su nombre (no cobra)
4. POST /v1/topups            → haces la recarga con el validation_id (cobra)
5. GET  /v1/topups/{id}       → si quedó "processing", consultas cómo terminó
```

### Datos de la cuenta del jugador

Cada recarga indica en `account_fields` qué datos pide el juego. Solo hay tres combinaciones:

| `account_fields` | Qué enviar | Ejemplo de juego |
|---|---|---|
| `["user_id"]` | Solo el ID del jugador | Free Fire, PUBG Mobile |
| `["user_id", "server"]` | ID + servidor (de la lista de `/v1/topups/servers`) | Genshin Impact, Honkai |
| `["user_id", "zone_id"]` | ID + zona (texto que el jugador ve en su perfil) | Mobile Legends |

Los nombres de los campos son exactamente `user_id`, `zone_id` y `server` (no `server_id`). Máximo 64 caracteres cada uno. Si falta uno que el juego pide, recibes `422 missing_account_fields`. Los campos que el juego no pide se ignoran.

### `GET /v1/topups/catalog`: recargas

```json
{
  "products": [
    {
      "sku": "MLBB-86",
      "name": "Mobile Legends 86 Diamantes",
      "game": "Mobile Legends",
      "price": 1.45,
      "currency": "USD",
      "available": true,
      "account_fields": ["user_id", "zone_id"]
    },
    {
      "sku": "GENSHIN-60",
      "name": "Genshin Impact 60 Cristales",
      "game": "Genshin Impact",
      "price": 0.95,
      "currency": "USD",
      "available": true,
      "account_fields": ["user_id", "server"]
    }
  ],
  "total": 2
}
```

`available: false` = esa recarga no se puede hacer en este momento.

### `GET /v1/topups/servers?product_sku=GENSHIN-60`: servidores

Solo para recargas cuyo `account_fields` incluye `server`. Para las demás devuelve una lista vacía.

```json
{
  "servers": [
    { "id": "os_usa", "name": "America" },
    { "id": "os_euro", "name": "Europe" },
    { "id": "os_asia", "name": "Asia" }
  ]
}
```

En `account.server` envía el `id`.

### `POST /v1/topups/validate`: validar la cuenta (no cobra)

```json
{
  "product_sku": "MLBB-86",
  "account": { "user_id": "123456789", "zone_id": "2001" }
}
```

Cuenta válida:

```json
{
  "valid": true,
  "validation_id": "a3f9c1e0b7d24c5e8f6a1b2c3d4e5f60",
  "product_sku": "MLBB-86",
  "account": { "user_id": "123456789", "zone_id": "2001" },
  "user_name": "ProPlayer99",
  "name_verified": true,
  "server_name": null,
  "expires_in": 300
}
```

- **`user_name`**: el nombre del jugador. Muéstraselo a tu cliente para que confirme que es su cuenta antes de recargar.
- **`name_verified`**:
  - `true` = el nombre viene del juego.
  - `false` = la cuenta existe pero no se pudo obtener el nombre (`user_name` viene `null`). Tú decides si sigues sin nombre.
- **`validation_id`**: dura **5 minutos** (`expires_in`) y sirve para **una sola** recarga.

La cuenta no existe:

```json
{ "valid": false, "product_sku": "MLBB-86", "account": { "user_id": "123456789", "zone_id": "2001" } }
```

### `POST /v1/topups`: hacer la recarga (cobra)

```json
{
  "request_id": "b7e2d1c4-0f3a-4e8b-9c2d-1a2b3c4d5e6f",
  "product_sku": "MLBB-86",
  "validation_id": "a3f9c1e0b7d24c5e8f6a1b2c3d4e5f60"
}
```

El saldo se descuenta al empezar. Respuesta:

```json
{
  "topup_id": "TOP-000045",
  "request_id": "b7e2d1c4-0f3a-4e8b-9c2d-1a2b3c4d5e6f",
  "status": "completed",
  "product_sku": "MLBB-86",
  "product_name": "Mobile Legends 86 Diamantes",
  "account": { "user_id": "123456789", "zone_id": "2001" },
  "user_name": "ProPlayer99",
  "price": 1.45,
  "currency": "USD",
  "error": null,
  "created_at": "2026-12-02T15:10:00Z",
  "completed_at": "2026-12-02T15:10:04Z",
  "balance_after": 210.15
}
```

#### Estados (`status`)

| `status` | Qué significa | Qué hacer |
|---|---|---|
| `completed` | La recarga llegó al jugador | Listo |
| `processing` | Se está confirmando con el juego | Consulta `GET /v1/topups/{request_id}` cada 30-60 s |
| `failed` | No se hizo. **El saldo ya se devolvió** | El motivo viene en `error`. Puedes validar de nuevo y reintentar con un `request_id` nuevo |
| `under_review` | No se pudo confirmar si llegó. El saldo queda retenido y nuestro equipo lo revisa | Espera: terminará en `completed`, o en `failed` con devolución |
| `refunded` | Estaba completada y se devolvió el saldo | — |

> Nunca vuelvas a recargar por tu cuenta una recarga en `processing` o `under_review`: podría llegar dos veces. Consulta su estado hasta que termine.

### `GET /v1/topups/{request_id}`: consultar una recarga

Devuelve la misma estructura. Si estaba en `processing`, pregunta en ese momento cómo va. Si no existe, responde `404 topup_not_found`.

### `GET /v1/topups`: historial

Parámetros: `start_date`, `end_date` (`AAAA-MM-DD`, inclusive), `page` y `page_size` (máx. 100).

```json
{ "topups": [ { "...": "igual que una recarga" } ], "page": 1, "page_size": 50, "total": 8 }
```

### Errores de recargas

| HTTP | `error` | Qué significa |
|---|---|---|
| 404 | `product_not_found` | Ese SKU de recarga no está habilitado para ti |
| 422 | `not_available` | La recarga no está disponible en este momento |
| 422 | `missing_account_fields` | Faltan datos de la cuenta. `details.required` y `details.missing` dicen cuáles |
| 422 | `insufficient_balance` | No te alcanza el saldo (no se cobra nada y el `validation_id` sigue sirviendo) |
| 422 | `role_required` | El juego pide elegir un personaje: esa recarga no se puede hacer por la API |
| 409 | `request_id_conflict` | Ese `request_id` ya se usó con otra recarga |
| 410 | `validation_expired` | El `validation_id` venció (5 min), ya se usó o es de otro producto. Valida de nuevo |
| 502 | `provider_error` | El proveedor respondió con un error. Intenta de nuevo |
| 503 | `provider_unavailable` | El proveedor no responde. Intenta en unos segundos |
| 503 | `topups_unavailable` | Las recargas están desactivadas temporalmente |

---

## 6. Avisos por webhook (recargas)

Si nos das una URL `https://`, te enviamos un `POST` **cada vez que una de tus recargas cambia de estado**: `completed`, `failed`, `under_review` o `refunded`. Así te enteras del resultado aunque tu petición ya haya vencido, sin tener que consultar.

### Lo que recibes

```
POST https://tu-dominio.com/webhooks/schedaup
Content-Type: application/json
X-Schedaup-Event: topup.updated
X-Schedaup-Event-Id: topup_123_completed
X-Schedaup-Timestamp: 1767452404
X-Schedaup-Signature: sha256=5f2b8c...
```

```json
{
  "event": "topup.updated",
  "event_id": "topup_123_completed",
  "created_at": "2026-12-03T15:10:05Z",
  "topup": {
    "topup_id": "TOP-20261203-000123",
    "request_id": "b7e2d1c4-0f3a-4e8b-9c2d-1a2b3c4d5e6f",
    "status": "completed",
    "product_sku": "MLBB-86",
    "product_name": "Mobile Legends 86 Diamantes",
    "account": { "user_id": "123456789", "zone_id": "2001" },
    "user_name": "ProPlayer99",
    "price": 1.45,
    "currency": "USD",
    "error": null,
    "created_at": "2026-12-03T15:09:20Z",
    "completed_at": "2026-12-03T15:10:04Z"
  }
}
```

El objeto `topup` es el mismo que devuelve `GET /v1/topups/{request_id}`. Búscalo por `request_id` y actualiza el estado en tu sistema.

### Qué tienes que hacer

1. **Responde `200`** (cualquier 2xx) lo antes posible. Si no respondes 2xx, reintentamos a los 1 min, 5 min, 30 min, 2 h, 6 h y 12 h.
2. **Verifica la firma** con la clave (`webhook_secret`) que te damos. Así sabes que el aviso es nuestro: calcula `HMAC-SHA256(webhook_secret, "<X-Schedaup-Timestamp>.<cuerpo tal cual llegó>")` en hexadecimal y compáralo con lo que viene después de `sha256=`.
3. **No proceses dos veces el mismo aviso:** `X-Schedaup-Event-Id` es único por recarga y estado. Si ya lo procesaste, responde 200 y no hagas nada.

Si te llega `completed` de una recarga que tu sistema había dado por vencida, actualízala a completada: **el jugador sí la recibió**.

### Verificar la firma

**Node.js (Express):**

```js
const crypto = require("crypto");
app.post("/webhooks/schedaup", express.raw({ type: "application/json" }), (req, res) => {
  const body = req.body.toString("utf8");                // el cuerpo tal cual llegó
  const ts = req.get("X-Schedaup-Timestamp");
  const expected = "sha256=" + crypto.createHmac("sha256", process.env.SCHEDAUP_WEBHOOK_SECRET)
    .update(`${ts}.${body}`).digest("hex");
  const got = req.get("X-Schedaup-Signature") || "";
  if (got.length !== expected.length || !crypto.timingSafeEqual(Buffer.from(got), Buffer.from(expected))) {
    return res.sendStatus(401);
  }
  const { topup } = JSON.parse(body);
  // actualizar en tu sistema la recarga topup.request_id con topup.status
  res.sendStatus(200);
});
```

**PHP:**

```php
$body = file_get_contents('php://input');
$ts = $_SERVER['HTTP_X_SCHEDAUP_TIMESTAMP'] ?? '';
$expected = 'sha256=' . hash_hmac('sha256', $ts . '.' . $body, getenv('SCHEDAUP_WEBHOOK_SECRET'));
if (!hash_equals($expected, $_SERVER['HTTP_X_SCHEDAUP_SIGNATURE'] ?? '')) { http_response_code(401); exit; }
$data = json_decode($body, true);
// actualizar $data['topup']['request_id'] con $data['topup']['status']
http_response_code(200);
```

**Python:**

```python
import hashlib, hmac
def firma_valida(body: bytes, timestamp: str, signature: str, secret: str) -> bool:
    expected = "sha256=" + hmac.new(secret.encode(), timestamp.encode() + b"." + body, hashlib.sha256).hexdigest()
    return hmac.compare_digest(expected, signature or "")
```

> Calcula la firma sobre el cuerpo **tal cual llega**, antes de convertirlo a JSON. Si lo vuelves a serializar, la firma ya no coincide.

### Aviso de prueba

Cuando configuremos tu URL podemos enviarte un aviso de prueba con `"event": "webhook.test"` para que confirmes que te llega y que la firma se verifica. Si recibes un evento que no conoces, responde 200 e ignóralo.

---

## 7. Pruebas (sandbox)

Con credenciales de prueba, las recargas no llegan a ningún juego. El resultado depende de **los últimos 4 dígitos del `user_id`**:

| `user_id` termina en | Resultado |
|---|---|
| `0002` | `failed` (se devuelve el saldo) |
| `0003` | `processing`; pasa a `completed` si la consultas 30 s después |
| `0004` | `under_review` |
| `0005` | `processing`; pasa a `failed` (con devolución) 30 s después |
| `0006` | El proveedor "no responde": `processing` y luego `completed` |
| `0008` | Validar responde `503 provider_unavailable` |
| `0009` | Validar responde `valid: false` (la cuenta no existe) |
| cualquier otro | `completed` |

En sandbox:

- `GET /v1/ping` devuelve `"sandbox": true`.
- `GET /v1/topups/servers` devuelve dos servidores de prueba.
- `POST /v1/orders` responde `403 sandbox_not_supported`, porque las compras de códigos entregan códigos reales.
- El saldo, los precios, el `request_id` y el `validation_id` de un solo uso funcionan igual que en producción.

---

## 8. Errores generales

| HTTP | `error` | Qué significa |
|---|---|---|
| 401 | `unauthorized` | `client_id` o `client_secret` incorrectos |
| 403 | `account_suspended` | Tu cuenta no está activa |
| 403 | `ip_blocked` | Tu IP no está autorizada. El mensaje dice con qué IP llegaste: pídenos que la agreguemos |
| 422 | `validation_error` | El cuerpo de la petición tiene datos inválidos. `details.fields` dice cuáles |
| 429 | `rate_limited` | Demasiadas peticiones: espera un minuto |
