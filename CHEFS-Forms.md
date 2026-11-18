# CHEFS Integration

NatCom integrates with [CHEFS](https://submit.digital.gov.bc.ca/app) (Common Hosted Form Service) in two directions:

1. **CHEFS reads code tables from NatCom.** Form dropdowns (community, park, violation type, species) are filled from a NatCom REST API protected by an API key.
2. **NatCom receives form submissions from CHEFS.** Each completed submission becomes a complaint, through the same staging pipeline used for WebEOC.

```mermaid
flowchart LR
  subgraph CHEFS
    F[Form] --> P[External API proxy]
    F --> ES[Event stream]
    API[Submissions API]
  end
  subgraph NatCom
    PUB["backend: /api/v1/public"]
    W[webeoc service]
    ST[backend: complaint staging]
  end
  P -- "GET + x-api-key" --> PUB
  ES -- "submission created" --> W
  W -- "fetch submission" --> API
  W -- "publish complaint (NATS)" --> ST
```

## 1. Public code table API

Four read-only routes on the backend, each returning a full list with no parameters.

| Route | Returns | Source |
|---|---|---|
| `GET /api/v1/public/community` | `code`, `name`, `zone`, `region` | `shared.cos_geo_org_unit_flat_mvw` (one list for all agencies) |
| `GET /api/v1/public/park` | `parkGuid`, `externalId`, `name`, `legalName`, `parkAreas[]` | `shared.park` |
| `GET /api/v1/public/violation` | `violation`, `shortDescription`, `longDescription`, `displayOrder`, `isActive` | `complaint.violation_code`, active only |
| `GET /api/v1/public/species` | `species`, `shortDescription`, `longDescription`, `displayOrder`, `isActive`, `isLargeCarnivore`, `isDisplayedOnComplaint` | `shared.species_code`, active only |

**Authentication.** Every request needs an `x-api-key` header matching `PUBLIC_API_KEY`. A missing or wrong key returns 401. This key is separate from the other API keys and gives no access to any other route.

**Network.** The backend is only reachable through the frontend route, so the address CHEFS uses is `https://<frontend host>/api/v1/public`.

**How it works.** Violation types are read directly by the backend. Community, park and species live in the shared schema, so the backend asks backend-cm for them using `CASE_API_KEY`; backend-cm's role guard accepts that key.

Code: `backend/src/v1/public/`, `backend/src/auth/publicapikey.guard.ts`.

### Configuration

| Variable | Service | Purpose |
|---|---|---|
| `PUBLIC_API_KEY` | backend | Key that CHEFS sends in `x-api-key` |
| `CASE_API_KEY` | backend, backend-cm | Key the backend uses to call backend-cm |

Nothing fails at startup if these are missing; the routes return 401 or 500 instead.

## 2. Using the API from a CHEFS form

CHEFS calls the API from its own server through its External API proxy, so the key is never visible in the browser. See the CHEFS guide [Getting Live Data in Your Forms](https://developer.gov.bc.ca/docs/default/component/chefs-techdocs/Capabilities/Integrations/Getting-Live-Data-in-Your-Forms/).

### Register the External API (once per form)

Manage Form → External APIs → **+**

| Field | Value |
|---|---|
| Name | any name, for example `NatCom` |
| Endpoint URL | `https://<frontend host>/api/v1/public` |
| Send API Key | checked |
| API Key Header Name | `x-api-key` |
| API Key Value | the `PUBLIC_API_KEY` for that environment |
| Send User Information | unchecked |

NOTE: The API will show a status of **Submitted** and must be approved by the CHEFS team. Until it is **Approved**, calls return a 407 error.

### Configure each dropdown

Use the **Select** component from **Advanced Fields** (the Basic Fields "Select List" cannot load from a URL). On its **Data** tab:

| Setting | Value |
|---|---|
| Data Source Type | URL |
| Data Source URL | `https://submit.digital.gov.bc.ca/app/api/v1/proxy/external` (prod) or `https://chefs-test.apps.silver.devops.gov.bc.ca/app/api/v1/proxy/external` (test) |
| Request header `X-CHEFS-PROXY-DATA` | `{{sessionStorage.getItem('X-CHEFS-PROXY-DATA')}}` |
| Request header `X-CHEFS-EXTERNAL-API-NAME` | the Name from the registration |
| Request header `X-CHEFS-EXTERNAL-API-PATH` | `/community`, `/park`, `/violation` or `/species` |
| Data Path | empty |

| Resource | Value Property | Item Template |
|---|---|---|
| community | `name` | `<span>{{ item.name }}</span>` |
| park | `parkGuid` | `<span>{{ item.name }}</span>` |
| violation | `violation` | `<span>{{ item.longDescription }}</span>` |
| species | `species` | `<span>{{ item.shortDescription }}</span>` |

Community stores the **name**, not the code, because the complaint import matches the incoming community by name (see Known gaps).

Proxy errors: 400 means a header is missing or the name does not match, 407 not approved, 502 NatCom rejected or did not answer the call.

## 3. Form submissions staged as complaints

// TODO

### Configuration (webeoc service)

| Variable | Purpose |
|---|---|
| `CHEFS_NATS_HOST` | Event stream address (hosted test: `wss://stream-test.apps.silver.devops.gov.bc.ca`) |
| `CHEFS_NATS_WEBSOCKETS` | `true` for hosted CHEFS, which only accepts websockets |
| `CHEFS_NATS_NKEY_SEED` | Credential for hosted CHEFS; when set it is used instead of user and password |
| `CHEFS_NATS_USER`, `CHEFS_NATS_PASSWORD` | Credentials for a local CHEFS |
| `CHEFS_STREAM_NAME` | `CHEFS` |
| `CHEFS_FORM_ID` | The form whose submissions become complaints |
| `CHEFS_DURABLE_FORM_ID` | Suffix for the durable consumer name; must be unique per environment and per developer |
| `CHEFS_API_URL` | CHEFS API base, for example `https://chefs-test.apps.silver.devops.gov.bc.ca/app/api/v1` |
| `CHEFS_API_KEY` | The form's API key |
| `CHEFS_SEQ_RESET_VALUE` (backend) | Optional yearly reset value for the sequence, default `800000` |

## 4. Local development

Hosted CHEFS cannot reach a developer machine, so dropdowns can only be tested against a local deployment of CHEFS.

- Log in with IDIR through the dev login service.
- Register the External API with endpoint `http://host.docker.internal:3001/api/v1/public`.
- Local users have no CHEFS admin role, so approve the registration in the local CHEFS database: `update external_api set code = 'APPROVED'`.
- Dropdowns use `http://localhost:<chefs port>/app/api/v1/proxy/external` as the Data Source URL.
