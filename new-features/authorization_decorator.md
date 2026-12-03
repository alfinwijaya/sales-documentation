---
title: Authorization Decorator
status: Draft
owner: Alfin Wijaya
service: Sales Service
---

# Authorization Decorator 

Endpoints are protected by **permission keys**. Which token authorities may use a key is stored in the database, so access can change without a redeploy.

## Overview

<div class="doc-grid">
  <div class="doc-card">
    <div class="doc-card-label">✏️ Status</div>
    <div class="doc-card-value"><span class="badge gray">Draft</span></div>
  </div>
  <div class="doc-card">
    <div class="doc-card-label">👤 Owner</div>
    <div class="doc-card-value">Alfin Wijaya</div>
  </div>
  <div class="doc-card">
    <div class="doc-card-label">🧩 Related services</div>
    <div class="doc-card-value">Sales Service, Redis</div>
  </div>
</div>

<div class="doc-grid cols-2">
  <div class="doc-card">
    <div class="doc-card-label">🕒 Before</div>
    <div class="doc-card-value">There is no authorization on the endpoints. The API only checks that the token is valid, so any logged-in user can call any endpoint.</div>
  </div>
  <div class="doc-card">
    <div class="doc-card-label">✨ After</div>
    <div class="doc-card-value">Each endpoint names a stable <b>permission key</b>, for example <code>reservation.view</code>. The table <code>permission_grant</code> says which authorities may use it, and admins change it at runtime without a redeploy.</div>
  </div>
</div>

## Goals

<div class="doc-callout">
  <div class="doc-callout-title">🎯 Goals</div>
  <ul>
    <li>Change who can use an endpoint without a redeploy.</li>
    <li>Deny by default: a key with no active grant is closed to everyone except the admin roles.</li>
    <li>Let service callers that carry no roles be granted by their OAuth client.</li>
    <li>Keep an audit trail of who created or changed every grant.</li>
  </ul>
</div>

## How it works

The decorator sits under the route decorator and reads the logged-in user from the request. It does not query the database on every request: it uses a copy kept in memory, which is refreshed when it expires or is reloaded.

```mermaid
flowchart TD
  A[Request with token] --> B[Token is validated]
  B --> C{Token has an admin role?}
  C -- Yes --> OK[Allowed]
  C -- No --> D[Principals = authorities + client:client_id]
  D --> E[Allowed set = grants of the key from cache]
  E --> F{Any principal in the allowed set?}
  F -- Yes --> OK
  F -- No --> X[403 and a warning log]
```

<div class="doc-steps">
  <div class="doc-step">
    <span class="doc-step-num">1</span>
    <div class="doc-step-body">
      <div class="doc-step-title">Admin roles pass</div>
      <div class="doc-step-desc">A token with <code>superadmin</code>, <code>all_project</code> or <code>all_company</code> is allowed without any grant. These roles live in the code, not in the table.</div>
    </div>
  </div>
  <div class="doc-step">
    <span class="doc-step-num">2</span>
    <div class="doc-step-body">
      <div class="doc-step-title">Build the principals</div>
      <div class="doc-step-desc">The token's authorities, plus one extra value <code>client:&lt;client_id&gt;</code> built from the token's <code>client_id</code>.</div>
    </div>
  </div>
  <div class="doc-step">
    <span class="doc-step-num">3</span>
    <div class="doc-step-body">
      <div class="doc-step-title">Look up the key</div>
      <div class="doc-step-desc">The cache returns every active authority granted to the key. An unknown key, or a key with no active grant, returns an empty set.</div>
    </div>
  </div>
  <div class="doc-step">
    <span class="doc-step-num">4</span>
    <div class="doc-step-body">
      <div class="doc-step-title">Decide</div>
      <div class="doc-step-desc">If at least one principal is in the set, the request goes on. Otherwise the answer is <code>403</code>.</div>
    </div>
  </div>
</div>

?> A route can list several keys. The user needs **any one** of them. No keys at all means no access, except for the admin roles.

## Using the decorator

```python
from configs.permissions import require_permission
from utils.constants import ReservationPermission

@router.get("")
@require_permission(ReservationPermission.VIEW)
async def get(request: Request, ...):
    ...
```

!> **Important:** The endpoint must take `request: Request`. The decorator reads the user from it. Without it every call returns `403`. The decorator must sit **below** `@router.get(...)`, otherwise FastAPI registers the unprotected function.

## Permission keys

Every key the code can enforce is listed in `PERMISSION_KEYS` in `utils/constants.py`. A new key must be added there, or the admin API refuses grants for it.

| Key | Initial grants | Protects |
| :--- | :--- | :--- |
| `reservation.view` | `reservation_view` | Plain reads: list, kanban, cashier, payments, detail, customer, outstanding payment, status summary |
| `reservation.export` | `reservation_view` | `POST /reservation/export_excel` |
| `reservation.edit` | `reservation_edit` | Create, update, anjak, active unit price, renewal flag, calculators, file upload, replace and delete |
| `reservation.cancel` | `reservation_edit`, `reservation_cancel_confirm_1`, `reservation_cancel_confirm1` | `PUT /reservation/cancel/{id}` |
| `reservation.confirm_2` | `reservation_confirm_2` | `PUT /reservation/process_confirm_2/...` |
| `reservation.extend_confirm_1` | `reservation_extend_confirm_1_edit` | `PUT /reservation/extend_expiry_date/{id}` |
| `reservation.extend_in_review` | `sad_reservation_extend_in_review_edit` | `PUT /reservation/extend_in_review_expiry_date/{id}` |
| `reservation.sales_marketing` | `VS_SALES_MARKETING`, `VS_SALES_MARKETING_ADMIN` | The `/reservation/sales_marketing` routes |
| `reservation.service` | none, granted per environment by OAuth client | `POST /reservation/pubsub`, `PUT /reservation/ar_update_status/{id}`, `GET /reservation/tenancy/customer/{unit_id}` |
| `reservation_extension_history.view` | The four `*_extend_*_view` and `*_edit` authorities | All three `reservation_extension_history` routes |

<details class="scalar-detail">
<summary>Routes per key</summary>

| Key | Routes |
| :--- | :--- |
| `reservation.view` | `GET /`, `/kanban_view`, `/kanban_board`, `/no_page`, `/cashier`, `/cashier_no_page`, `/cashier_by_id/{id}`, `/payments`, `/status/summary`, `/{id}`, `/confirmation_progress/{id}`, `/customer/{id}`, `/outstanding_payment/{id}` |
| `reservation.edit` | `POST /`, `/calculate_perdana`, `/calculate_riil`, `/file/{id}/{document_type_id}`, `/lead_file/{lead_id}/{document_type_id}`. `PUT /anjak`, `/{id}`, `/file/{document_id}`, `/active_unit_price/{id}`, `/update_is_data_renewal/{id}/{lead_id}`. `DELETE /file/{document_id}` |
| `reservation.sales_marketing` | `GET /sales_marketing`, `/sales_marketing/no_page`, `/sales_marketing/{id}`. `POST /sales_marketing`, `/sales_marketing/export_excel` |

</details>

!> **Warning:** Cancel is granted to `reservation_edit` and also to the two confirm 1 cancel authorities. The role sheet spells one of them `reservation_cancel_confirm1`, without the underscore. Both spellings are granted. Check which one a real token carries.

## Who calls the API

<div class="doc-grid cols-2">
  <div class="doc-card">
    <div class="doc-card-label">👤 People</div>
    <div class="doc-card-value">Matched by their <b>authorities</b> against the grants.</div>
  </div>
  <div class="doc-card">
    <div class="doc-card-label">🤖 Services</div>
    <div class="doc-card-value">Matched by their <b>OAuth client</b>, or allowed as admin when the token is an Azure service token.</div>
  </div>
</div>

| Caller | Token | Result |
| :--- | :--- | :--- |
| Person with roles | Azure, authorities in the token | Allowed when one authority is granted the key |
| Person with no roles | Azure, empty authorities and a `preferred_username` | <span class="badge red">403</span> |
| Backend using an Azure app token | Azure, no `preferred_username`, empty authorities | Becomes <code>superadmin</code>, so it is allowed everywhere |
| Cloud Tasks and other services on the shared OAuth token | OAuth, `authorities: []`, a `client_id` | <span class="badge red">403</span> until a grant `client:<client_id>` exists for the key |

?> Azure service tokens need no grant, because the Azure check turns empty authorities into `superadmin` when there is no `preferred_username`. Only the OAuth token needs a `client:` grant.

### Granting a service client

<div class="doc-steps">
  <div class="doc-step">
    <span class="doc-step-num">1</span>
    <div class="doc-step-body">
      <div class="doc-step-title">Find the client id</div>
      <div class="doc-step-desc">Take <code>client_id</code> from the OAuth <code>check_token</code> response of that environment. Staging can fall back to the production auth server, so check the denial log for the id that really arrives.</div>
    </div>
  </div>
  <div class="doc-step">
    <span class="doc-step-num">2</span>
    <div class="doc-step-body">
      <div class="doc-step-title">Create the grant</div>
      <div class="doc-step-desc">Key <code>reservation.service</code>, authority <code>client:&lt;client_id&gt;</code>. One row per environment database.</div>
    </div>
  </div>
  <div class="doc-step">
    <span class="doc-step-num">3</span>
    <div class="doc-step-body">
      <div class="doc-step-title">Watch the log</div>
      <div class="doc-step-desc">Every denial writes a warning. Use it to find a caller that still needs a grant.</div>
    </div>
  </div>
</div>

```text
Permission denied: keys=['reservation.service'] client_id=ACPCnp... authorities=[] path=/reservation/pubsub
```

!> **Important:** All services that share one OAuth token share one `client_id`. A grant for the client lets all of them use the key, and they can't be told apart.

## Data model

### Permission Grant

One row per key and authority. A key with several authorities has several rows.

| Field | Type | Description |
| :--- | :--- | :--- |
| `id` | `string` | ULID |
| `permission_key` | `string` | Key used in code, for example `reservation.view`. Max 100 characters |
| `authority` | `string` | Token authority granted the key, or `client:<client_id>` for a service. Max 100 characters |
| `is_active` | `bool` | `false` revokes the grant and keeps the row |
| `created_by` | `string` | Who created the grant |
| `updated_by` | `string` | Who last changed it |
| `created_at` | `datetime` | Created time |
| `updated_at` | `datetime` | Last change time |

?> The pair `permission_key` and `authority` is unique. A key can have many authorities, and an authority can unlock many keys.

## Cache and reload

Each worker keeps the grants in memory. A change reaches the workers in one of these ways.

<div class="doc-grid cols-2">
  <div class="doc-card">
    <div class="doc-card-label">⚡ Admin API</div>
    <div class="doc-card-value">Create and update reload the current worker at once and tell the others through Redis, within about a second.</div>
  </div>
  <div class="doc-card">
    <div class="doc-card-label">🛠 Manual SQL edit</div>
    <div class="doc-card-value">Nothing tells the workers. Call <code>POST /permission_grant/reload</code>, or wait for the cache to expire.</div>
  </div>
</div>

```mermaid
sequenceDiagram
  participant Admin
  participant API as Worker handling the call
  participant DB
  participant Redis
  participant Other as Other workers
  Admin->>API: POST or PUT grant
  API->>DB: save the grant
  API->>API: reload own cache
  API->>Redis: publish reload signal
  Redis-->>Other: signal
  Other->>DB: reload cache
```

| Setting | Value |
| :--- | :--- |
| Cache lifetime | `86400` seconds (24 hours) |
| Retry after a failed reload | `10` seconds, the old grants keep being used |
| Redis channel | `sales_permission{PUBSUB_PUBLISHER_SUFFIX}` |

!> **Warning:** The cache lifetime is 24 hours. A grant edited directly in the database does not apply until `POST /permission_grant/reload` is called or the instance restarts. If Redis is down, only the worker that handled the call reloads at once. The others reload when their cache expires.

<details class="scalar-detail">
<summary>If a reload fails</summary>

- A failed reload keeps the last good grants and retries after 10 seconds.
- If the very first load fails, there are no grants to fall back on, so the request fails with `500` instead of being allowed.
- After an admin write, a failed reload never fails the request. The grant is saved, and the response shows `cache_reloaded: false`.

</details>

## API endpoints

All routes are under `/permission_grant` and limited to the admin roles. They are never protected by a grant, so a bad edit can't lock everyone out of managing grants.

### List

<div class="api-card">
  <div class="endpoint-bar">
    <span class="method get">GET</span>
    <code>/permission_grant</code>
  </div>
  <p class="api-desc">Paginated list of grants. Default order is permission key, then authority.</p>
</div>

**Query parameters**

| Parameter | Type | Description |
| :--- | :--- | :--- |
| `permission_key` | `string` | Exact key |
| `authority` | `string` | Exact authority, ignoring case |
| `is_active` | `bool` | Only active or only inactive grants |
| `search` | `string` | Matches part of the key or the authority |
| `order_by` | `enum` | `permission_key`, `authority`, `is_active`, `created_at`, `updated_at` |
| `is_descending` | `bool` | Reverse the order |
| `page`, `size` | `int` | Pagination |

**Responses**
- <span class="badge green">200</span> Data fetched
- <span class="badge red">403</span> Caller is not an admin

<details class="scalar-detail">
<summary>Response Payload — <code>GET /permission_grant</code></summary>

```json
{
  "message": "Data paginated correctly",
  "meta": {},
  "data": {
    "items": [
      {
        "id": "string",
        "permission_key": "reservation.view",
        "authority": "reservation_view",
        "is_active": true,
        "created_by": "string",
        "updated_by": "string",
        "created_at": "datetime",
        "updated_at": "datetime"
      }
    ],
    "total": 0,
    "page": 1,
    "size": 50,
    "pages": 0,
    "next_page": 0,
    "previous_page": 0
  }
}
```

</details>

### Create

<div class="api-card">
  <div class="endpoint-bar">
    <span class="method post">POST</span>
    <code>/permission_grant</code>
  </div>
  <p class="api-desc">Grants an authority, or a service client, a permission key. Reloads the caches after saving.</p>
</div>

**Validation**
- `permission_key` must be in `PERMISSION_KEYS`. A typo returns `422` with the list of known keys.
- `authority` must be one token made of letters, digits and `_ . : -`. Spaces are trimmed first.
- The pair must not exist yet. If it exists but is inactive, the `409` message points to `PUT` to reactivate it.

**Responses**
- <span class="badge green">201</span> Created
- <span class="badge red">403</span> Caller is not an admin
- <span class="badge yellow">409</span> The grant already exists
- <span class="badge yellow">422</span> Unknown key, or the authority has the wrong format

<details class="scalar-detail" open>
<summary>Request Payload — <code>POST /permission_grant</code></summary>

```json
{
  "permission_key": "reservation.service",
  "authority": "client:ACPCnpAtzq..."
}
```

</details>

<details class="scalar-detail">
<summary>Response Payload — <code>POST /permission_grant</code></summary>

```json
{
  "message": "Permission grant created",
  "meta": {
    "cache_reloaded": true,
    "signal_sent": true
  },
  "data": {
    "id": "string",
    "permission_key": "reservation.service",
    "authority": "client:ACPCnpAtzq...",
    "is_active": true,
    "created_by": "string",
    "updated_by": "string",
    "created_at": "datetime",
    "updated_at": "datetime"
  }
}
```

</details>

### Activate or deactivate

<div class="api-card">
  <div class="endpoint-bar">
    <span class="method put">PUT</span>
    <code>/permission_grant/{id}</code>
  </div>
  <p class="api-desc">Turns a grant on or off. Only <code>is_active</code> can change. To grant a different authority, create a new grant and deactivate the old one.</p>
</div>

?> Create the new grant **before** deactivating the old one, so users of the old authority never lose access in between.

**Responses**
- <span class="badge green">200</span> Updated
- <span class="badge red">403</span> Caller is not an admin
- <span class="badge yellow">404</span> Grant not found
- <span class="badge yellow">422</span> `is_active` is missing

<details class="scalar-detail" open>
<summary>Request Payload — <code>PUT /permission_grant/{id}</code></summary>

```json
{
  "is_active": false
}
```

</details>

### Reload

<div class="api-card">
  <div class="endpoint-bar">
    <span class="method post">POST</span>
    <code>/permission_grant/reload</code>
  </div>
  <p class="api-desc">Reloads the caches of this worker and signals every other worker. Call it after editing grants directly in the database.</p>
</div>

**Responses**
- <span class="badge green">200</span> Reloaded
- <span class="badge red">403</span> Caller is not an admin

<details class="scalar-detail">
<summary>Response Payload — <code>POST /permission_grant/reload</code></summary>

```json
{
  "message": "Authorization caches reloaded",
  "meta": {},
  "data": {
    "permission_key_count": 0,
    "grant_count": 0,
    "signal_sent": true
  }
}
```

</details>

!> There is no delete endpoint on purpose. Deactivating keeps the history, and deleting the last grant of a key would silently lock that endpoint for everyone except admins.

## Error handling

| Code | Meaning | Client action |
| :--- | :--- | :--- |
| <span class="badge red">403</span> | The caller has no authority granted the key. The message is `You do not have access to perform this action` | Hide the action for this user, or add the grant |
| <span class="badge yellow">404</span> | Grant not found | Refresh the list |
| <span class="badge yellow">409</span> | The key and authority pair already exists | Reactivate the existing grant instead |
| <span class="badge yellow">422</span> | Unknown permission key, wrong authority format, or missing field | Fix the input. The message lists the known keys |
| <span class="badge red">500</span> | Unexpected backend error | Retry later. If it keeps failing, contact the backend team |

## Rollout

<div class="doc-steps">
  <div class="doc-step">
    <span class="doc-step-num">1</span>
    <div class="doc-step-body">
      <div class="doc-step-title">Apply the migrations</div>
      <div class="doc-step-desc">Create the <code>permission_grant</code> table and seed the initial grants from the table above.</div>
    </div>
  </div>
  <div class="doc-step">
    <span class="doc-step-num">2</span>
    <div class="doc-step-body">
      <div class="doc-step-title">Grant the service client</div>
      <div class="doc-step-desc">Insert <code>reservation.service</code> with <code>client:&lt;client_id&gt;</code> in every environment <b>before</b> the deploy. Otherwise Cloud Tasks, AR and Tenancy get <code>403</code> on the three service routes.</div>
    </div>
  </div>
  <div class="doc-step">
    <span class="doc-step-num">3</span>
    <div class="doc-step-body">
      <div class="doc-step-title">Deploy the code</div>
      <div class="doc-step-desc">Every Reservation route and the extension history routes start enforcing their key. A key with no seed row denies everyone except admins.</div>
    </div>
  </div>
  <div class="doc-step">
    <span class="doc-step-num">4</span>
    <div class="doc-step-body">
      <div class="doc-step-title">Watch the denial log</div>
      <div class="doc-step-desc">Look for <code>Permission denied</code> warnings and add a grant for any caller that is missing one.</div>
    </div>
  </div>
</div>

## Configuration

| Variable | Description |
| :--- | :--- |
| `REDIS_URL` | Redis used to tell the other workers to reload |
| `REDIS_TIMEOUT_SECONDS` | Redis connect and publish timeout |
| `PUBSUB_PUBLISHER_SUFFIX` | Environment suffix on the Redis channel name |

## Known limits

- **Not everything is protected yet.** Only the Reservation routes and the extension history routes use permission keys. Every other endpoint, including the Cloud Task routes (`/cloud_task/*`), still only checks that the token is valid, and `/noauth/*` has no check at all.
- **Extension history for viewers.** Users who only hold `reservation_view` get `403` if a screen loads extension history for them. Add a grant for `reservation_view` on `reservation_extension_history.view` if needed.
- **Azure tokens without `preferred_username`.** The check that turns empty authorities into `superadmin` depends on that claim being absent. A person with no roles whose token lacks it would also become `superadmin`. Confirm that real user tokens always carry it.
- **Shared OAuth client.** Services that share one OAuth token can't be given different access.

## Testing

- **Unit tests:** The decorator with allow, deny, admin bypass, several keys, client grants and the denial log.
- **Route table test:** Every Reservation and extension history route is protected with the intended key. A new route must be added to the table.
- **Key registry test:** Every key used by a route is registered, and every registered key is used by a route.
- **Admin API tests:** Admin-only access, validation errors, audit fields and the reload after every write.
