# CHEFS Integration

NatCom integrates with [CHEFS](https://submit.digital.gov.bc.ca/app) (Common Hosted Form Service) in two directions:

1. **CHEFS reads code tables from NatCom.** Form dropdowns (community and park) are filled from a NatCom REST API protected by an API key.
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

Two read-only routes on the backend:

| Route | Returns | Source |
|---|---|---|
| `GET /api/v1/public/community` | `code`, `name`, `zone`, `region` | `shared.cos_geo_org_unit_flat_mvw` (one list for all agencies) |
| `GET /api/v1/public/park` | `parkGuid`, `externalId`, `name`, `legalName`, `parkAreas[]` | `shared.park` |

**Authentication.** Every request needs an `x-api-key` header matching `PUBLIC_API_KEY`. A missing or wrong key returns 401. This key is separate from the other API keys and gives no access to any other route.

**Network.** The backend is only reachable through the frontend route, so the address CHEFS uses is `https://<frontend host>/api/v1/public`.

**How it works.** Community and park live in the shared schema, so the backend asks backend-cm for them using `CASE_API_KEY`; backend-cm's role guard accepts that key.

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

## 3. Getting form submissions and staging them as complaints

### CHEFS Subscriber Service

Similar to the webEOC Subscriber Service, this service implements OnModuleInit so when the container/pod is restarted it will attempt to connect to NATS.  However this will be the CHEFS NATS installation as configured in the CHEFS_NATS_HOST environment variable.   Unlike the NatSuite NATS which connects via username and password, the CHEFS NATS uses [NKey Authentication](https://deepwiki.com/nats-io/nkeys) which is driven from the CHEFS_NATS_NKEY_SEED environment variable.

Once connected the service will attempt to setup a consumer that is listening to the public stream for the CHEFS form configured in the CHEFS_FORM_ID environment variable.   

When a form submission event is received the code will first confirm that it a completed form and not a draft submission (although the NatSuite CHEFS form is currently not configured to support draft submissions.)  As the public stream does not contain any information about the form payload, the full complaint details are then retrieved via the CHEFS API.  This was an intentional design decision over the use of the CHEFS private stream to ensure that a complaint will not be entered that is larger than the [available encrypted payload limit.](https://developer.gov.bc.ca/docs/default/Component/chefs-techdocs/Capabilities/Integrations/Event-Stream-Service/#natsio:~:text=ALSO%20IMPORTANT%20%2D%20The%20allowed%20encrypted%20message%20size%20is%20%3C%201%20Mb.) 

Each CHEFS submission contains a unique submission ID that is retrieved from the NATS message and used as a path parameter to the CHEFS submission API.   Some additional transformations are required in order to translate the CHEFS JSON format into the canonical complaint format.

### Transformations

Transforms can be found in the the CHEFS/transform directory and are driven by the index.ts file where new transforms can be registered.

| Transform | Description |
|---|---|
| `mapCoordinatesTransform` | The CHEFS map data is not configurable so we need to map it manually to the complaint format. |
| `callerNameTransform` | Concatenates First Name and Last Name into a single field. |
| `datetimePickerTransform` | WebEOC sends dates/times in the America/Vancouver timezone, and we convert that to UTC so we convert anything submitted to CHEFS into the same format. |
| `suspectDetailsTransform` | Concatenates the Suspect, Witness and Vehicle details into a single field. |
| `callDetailsTransform` | Prepends the 'Previously reported' field and appends the CHEFS Submission ID to the Call details field. |
| `violationTypeTransform` | One the chefs form the violation types are entered through a series of checkboxes labeled violation_type_# when a checkbox is selected a radio button then maps to the various violation types within NatSuite.   In some cases more than one radio button maps to a single NatSuite violation type value, in this circumstance the values are suffixed with an incrementing number.   This role of this transform is to remove all the suffixes. |

### CHEFS Form Configuration

** Top Level Form Configuration **

Under 'Event Stream Settings' the following should be set:

| Field | Value |
|---|---|
| ESS Account Name | Must be requested by CHEFS.  It's really long. |
| Enable Public Steam | Checked |

**Basic Field Configuration**

The API tab allows a user to specify how the data field will appear in the JSON returned from the CHEFS API

| Field | Value |
|---|---|
| Property Name | any name, for example `cos_caller_email` |

**Advanced Field Configuration**

For the Type of incident section there are several radio buttons that map to shared.violation_code values.  This is configured in two places in CHEFS

| CHEFS Tab | Field | Value |
|---|---|---|
| Data | `Label` | What gets displayed to the user. |
| Data | `Value` | What gets sent to the backend.   These must be unique so if multiple values map to the same violation code they must be suffixed _# where # increments from 1. |
| API| `Property Name` | violation_type_# where # increments 1, for each set of radio buttons on the form. |

**Custom Configuration / Validation**

There are two significant CHEFS customizations that have been done using advanced CHEFS functionality

1) Mutually Exclusive Checkboxes in Type of Incident section:

On the logic tab there is some advanced logic titled `Disable when another is checked`.  If at least one other checkbox (based on property name) is true it:
* disables the current checkbox
* Greys out the label to make it more evident it is disabled.

This logic is replicated for each checkbox int he section.

2) Custom component validation:

The map and the file upload component are CHEFS custom components and neither allows for custom validation, however by using two form components validation can be mimiced:

The validation text is an HTML div configured as follows:

| CHEFS Tab | Field | Value |
|---|---|---|
| Display | `HTML Tag` | `div` |
| Display | `Content` | The message to be displayed to the user, including CSS to format it. |
| Conditional | `Advanced Conditions` | JavaScript validation to determine if the text should be shown or hidden. |

A text field that will be assigned the d-none CSS so that it is validated but always hidden (input type=hidden is excluded from typical validation):

| CHEFS Tab | Field | Value |
|---|---|---|
| Display | `Label` | The label to give the field.  This SHOULD never be seen, but give it something just in case. |
| Display | `Custom CSS Class` | `d-none` |
| Data | `Calculated Value` | placeholder value for what will be passed (and ignored) through the API. |
| Validation | `Advanced Conditions` | JavaScript validation to determine if the field is valid or not.  Should look a lot like the JavaScript from the previous field. |

**WARNING:  Once you set d-none on the field it will be hard to find in CHEFS!    But if you mouse around in the space where it should be eventually the controls to edit it will show.  **

### Configuration (webeoc service)

| Variable | Purpose |
|---|---|
| `CHEFS_NATS_HOST` | Event stream address (hosted test: `wss://stream-test.apps.silver.devops.gov.bc.ca`) |
| `CHEFS_NATS_NKEY_SEED` | Credential for hosted CHEFS; when set it is used instead of user and password |
| `CHEFS_STREAM_NAME` | `CHEFS` |
| `CHEFS_FORM_ID` | The form whose submissions become complaints |
| `CHEFS_DURABLE_FORM_ID` | Suffix for the durable consumer name; must be unique per environment and per developer |
| `CHEFS_API_URL` | CHEFS API base, for example `https://chefs-test.apps.silver.devops.gov.bc.ca/app/api/v1` |
| `CHEFS_API_KEY` | The form's API key |
| `CHEFS_SEQ_RESET_VALUE` (backend) | Optional yearly reset value for the sequence, default `800000` |


## 4. Local development

// TODO - expand

Hosted CHEFS cannot reach a developer machine, so dropdowns can only be tested against a local deployment of CHEFS.

- Log in with IDIR through the dev login service.
- Register the External API with endpoint `http://host.docker.internal:3001/api/v1/public`.
- Local users have no CHEFS admin role, so approve the registration in the local CHEFS database: `update external_api set code = 'APPROVED'`.
- Dropdowns use `http://localhost:<chefs port>/app/api/v1/proxy/external` as the Data Source URL.
