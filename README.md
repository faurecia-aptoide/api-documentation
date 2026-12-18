# Appning API

The **Appning API** enables developers to **interact with Appning services** from their own systems (server-to-server).

All endpoints are authenticated using **JWT Bearer tokens** signed locally with **RS256**.

---

## **Authentication (JWT Bearer)**

### Obtain API access credentials

To obtain API access credentials, go to the Developer Portal:

- https://developers.appning.com/backoffice/settings/api-access-credentials

From there, you can download a credentials file (e.g., `serviceAccount.json`) with this structure:

```json
{
  "kid": "the-key-id",
  "privateKeyPem": "-----BEGIN PRIVATE KEY-----\n...\n-----END PRIVATE KEY-----\n",
  "clientId": "the-client-id"
}
```

- `privateKeyPem` is **private** and must remain local (**never** sent to the server).
- `kid` identifies the key used to sign the JWT.
- `clientId` identifies the client and must be used as the value for the JWT **`iss`** and **`sub`** claims.

### JWT requirements

#### Required claims (`iss` / `sub`)

The JWT **must** include:

- `iss`: must be equal to the client’s **`clientId`**
- `sub`: must be equal to the client’s **`clientId`**

#### Token validity (policy)

The server **only accepts tokens with a maximum validity of 15 minutes**:

- The JWT **must** include `iat` and `exp` (Unix epoch seconds).
- The server validates:
  - `exp` has not expired
  - `iat` is not “in the future” (with clock skew tolerance)
  - **`exp - iat <= 900`** seconds (15 minutes)

> A clock skew tolerance of ~60 seconds on the server is recommended to account for time differences between machines.

---

### Available endpoints

Below is a list of currently documented endpoints. Additional endpoints may exist depending on the services enabled for your account.

| Service | Method | Endpoint | Description | Documentation                                                                                                                                                                                                                       
|---|---|---|---|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| AndroidPublisher | POST | `/androidpublisher/v3/applications/{packageName}/oneTimeProducts:batchUpdate` | Batch create/update one-time products (monetization) | <a href="https://github.com/faurecia-aptoide/api-documentation/blob/main/docs/appning/android-publisher/monetization.onetimeproducts/batchUpdate.md">android-publisher/monetization.onetimeproducts/batchUpdate.md</a> |
| AndroidPublisher | GET | `/sellers/{uid}/inapp/oneTimeProducts/{productId}/purchaseOptions/{purchaseOptionId}/offers` | List the offers of a purchase option | <a href="https://github.com/faurecia-aptoide/api-documentation/blob/main/docs/appning/android-publisher/monetization.onetimeproducts/offers/list.md">android-publisher/monetization.onetimeproducts/offers/list.md</a> |
| AndroidPublisher | POST | `/sellers/{uid}/inapp/oneTimeProducts/{productId}/purchaseOptions/{purchaseOptionId}/offers:batchGet` | Read named offers | <a href="https://github.com/faurecia-aptoide/api-documentation/blob/main/docs/appning/android-publisher/monetization.onetimeproducts/offers/batchGet.md">android-publisher/monetization.onetimeproducts/offers/batchGet.md</a> |
| AndroidPublisher | POST | `/sellers/{uid}/inapp/oneTimeProducts/{productId}/purchaseOptions/{purchaseOptionId}/offers/{offerId}:activate` | Activate one offer | <a href="https://github.com/faurecia-aptoide/api-documentation/blob/main/docs/appning/android-publisher/monetization.onetimeproducts/offers/activate.md">android-publisher/monetization.onetimeproducts/offers/activate.md</a> |
| AndroidPublisher | POST | `/sellers/{uid}/inapp/oneTimeProducts/{productId}/purchaseOptions/{purchaseOptionId}/offers/{offerId}:deactivate` | Deactivate one offer | <a href="https://github.com/faurecia-aptoide/api-documentation/blob/main/docs/appning/android-publisher/monetization.onetimeproducts/offers/deactivate.md">android-publisher/monetization.onetimeproducts/offers/deactivate.md</a> |
| AndroidPublisher | POST | `/sellers/{uid}/inapp/oneTimeProducts/{productId}/purchaseOptions/{purchaseOptionId}/offers:batchUpdateStates` | Change the state of several offers | <a href="https://github.com/faurecia-aptoide/api-documentation/blob/main/docs/appning/android-publisher/monetization.onetimeproducts/offers/batchUpdateStates.md">android-publisher/monetization.onetimeproducts/offers/batchUpdateStates.md</a> |
| AndroidPublisher | POST | `/sellers/{uid}/inapp/oneTimeProducts/{productId}/purchaseOptions/{purchaseOptionId}/offers:batchDelete` | Delete offers permanently | <a href="https://github.com/faurecia-aptoide/api-documentation/blob/main/docs/appning/android-publisher/monetization.onetimeproducts/offers/batchDelete.md">android-publisher/monetization.onetimeproducts/offers/batchDelete.md</a> |
| AndroidPublisher | POST | `/sellers/{uid}/inapp/oneTimeProducts/purchaseOptions:batchUpdateStates` | Change purchase option states across products | <a href="https://github.com/faurecia-aptoide/api-documentation/blob/main/docs/appning/android-publisher/monetization.onetimeproducts/purchase-options/batchUpdateStates.md">android-publisher/monetization.onetimeproducts/purchase-options/batchUpdateStates.md</a> |
| AndroidPublisher | POST | `/sellers/{uid}/inapp/oneTimeProducts/{productId}/purchaseOptions:batchUpdateStates` | Change purchase option states within one product | <a href="https://github.com/faurecia-aptoide/api-documentation/blob/main/docs/appning/android-publisher/monetization.onetimeproducts/purchase-options/batchUpdateStates.md">android-publisher/monetization.onetimeproducts/purchase-options/batchUpdateStates.md</a> |
| AndroidPublisher | POST | `/sellers/{uid}/inapp/oneTimeProducts/{productId}/purchaseOptions:batchDelete` | Delete purchase options permanently | <a href="https://github.com/faurecia-aptoide/api-documentation/blob/main/docs/appning/android-publisher/monetization.onetimeproducts/purchase-options/batchDelete.md">android-publisher/monetization.onetimeproducts/purchase-options/batchDelete.md</a> |

---

### Endpoint example (Bash)

The following script loads `serviceAccount.json`, generates a JWT, and calls the endpoint with `curl`. Use it to quickly test the API from your local machine.

Run by passing your own service account and package name as arguments:

```bash
sh test-endpoint.sh ./serviceAccount-<kid>.json com.your.package
```

**Requirements:** `jq`, `openssl`, `curl`

<details>
<summary>View script - <a href="https://github.com/faurecia-aptoide/api-documentation/blob/main/test-endpoint.sh">test-endpoint.sh</a></summary>

```bash
set -euo pipefail

usage() {
  cat >&2 <<'EOF'
Usage:
  ./test-endpoint.sh <SERVICE_ACCOUNT_JSON> <PACKAGE_NAME>

Example:
  ./test-endpoint.sh ./serviceAccount-687e1dd7-957c-4728-aa5f-940894daeee5.json com.monetization.batchupdate.android
EOF
  exit 2
}

if [[ "${1:-}" == "-h" || "${1:-}" == "--help" ]]; then
  usage
fi

if [[ "$#" -ne 2 ]]; then
  echo "❌ Error: expected exactly 2 arguments, got $#" >&2
  usage
fi

SERVICE_ACCOUNT="$1"
PACKAGE_NAME="$2"

if [[ ! -f "$SERVICE_ACCOUNT" ]]; then
  echo "❌ Error: service account file not found: $SERVICE_ACCOUNT" >&2
  exit 2
fi

if ! [[ "$PACKAGE_NAME" =~ ^[A-Za-z0-9_]+(\.[A-Za-z0-9_]+)+$ ]]; then
  echo "❌ Error: invalid PACKAGE_NAME: $PACKAGE_NAME" >&2
  echo "   Expected something like: com.example.app" >&2
  exit 2
fi

BASE_URL="https://product.faa.faurecia-aptoide.com/api/8.20240517"
ENDPOINT="${BASE_URL}/androidpublisher/v3/applications/${PACKAGE_NAME}/oneTimeProducts:batchUpdate"

b64url() { openssl base64 -A | tr '+/' '-_' | tr -d '='; }

redact() {
  sed -E \
    -e 's/([Aa]uthorization: Bearer) .*/\1 [REDACTED]/' \
    -e 's/(Bearer )[A-Za-z0-9._-]+/\1[REDACTED]/g'
}

need() { command -v "$1" >/dev/null 2>&1 || { echo "❌ Missing dependency: $1" >&2; exit 1; }; }
need jq
need openssl
need curl

if ! jq -e . "$SERVICE_ACCOUNT" >/dev/null 2>&1; then
  echo "❌ Error: SERVICE_ACCOUNT is not valid JSON: $SERVICE_ACCOUNT" >&2
  exit 2
fi

for key in kid clientId privateKeyPem; do
  if ! jq -e --arg k "$key" 'has($k) and (.[$k] | type=="string") and (.[$k] | length>0)' "$SERVICE_ACCOUNT" >/dev/null; then
    echo "❌ Error: SERVICE_ACCOUNT is missing/invalid key: $key" >&2
    exit 2
  fi
done

echo "=== Config ==="
echo "BASE_URL:      ${BASE_URL}"
echo "PACKAGE_NAME:  ${PACKAGE_NAME}"
echo "ENDPOINT:      ${ENDPOINT}"
echo

KID="$(jq -r '.kid' "$SERVICE_ACCOUNT")"
CLIENT_ID="$(jq -r '.clientId' "$SERVICE_ACCOUNT")"
PRIV_KEY_PEM="$(jq -r '.privateKeyPem' "$SERVICE_ACCOUNT")"

PRIV_KEY_FILE="$(mktemp)"
cleanup() { rm -f "$PRIV_KEY_FILE"; }
trap cleanup EXIT
printf '%s\n' "$PRIV_KEY_PEM" > "$PRIV_KEY_FILE"

HEADER_JSON="$(jq -cn --arg kid "$KID" '{alg:"RS256",typ:"JWT",kid:$kid}')"

NOW="$(date +%s)"
EXP="$((NOW + 900))"
JWT_PAYLOAD_JSON="$(jq -cn \
  --arg iss "$CLIENT_ID" --arg sub "$CLIENT_ID" \
  --argjson iat "$NOW" --argjson exp "$EXP" \
  '{iss:$iss,sub:$sub,iat:$iat,exp:$exp}'
)"

HEADER_B64="$(printf '%s' "$HEADER_JSON" | b64url)"
PAYLOAD_B64="$(printf '%s' "$JWT_PAYLOAD_JSON" | b64url)"
SIGNING_INPUT="${HEADER_B64}.${PAYLOAD_B64}"

SIGNATURE_B64="$(
  printf '%s' "$SIGNING_INPUT" \
  | openssl dgst -sha256 -sign "$PRIV_KEY_FILE" \
  | b64url
)"

TOKEN="${SIGNING_INPUT}.${SIGNATURE_B64}"

echo "=== JWT ==="
echo "kid: ${KID}"
echo "clientId: ${CLIENT_ID}"
echo "iat: ${NOW}"
echo "exp: ${EXP}"
echo "(Bearer token redacted in curl logs)"
echo

PRODUCT_ID="coin_pack_etc_$(date +%s)"

REQUEST_BODY="$(jq -cn --arg packageName "$PACKAGE_NAME" --arg productId "$PRODUCT_ID" '
{
  requests: [
    {
      oneTimeProduct: {
        packageName: $packageName,
        productId: $productId,
        listings: [
          { languageCode: "fr-FR", title: "test fr 300 Pièces", description: "Recevez 300 pièces instantanément" },
          { languageCode: "en-US", title: "test en 300 Coins",  description: "Receive 300 coins instantly" }
        ],
        purchaseOptions: [
          {
            purchaseOptionId: "default",
            buyOption: {
              legacyCompatible: true,
              multiQuantityEnabled: false
            },
            regionalPricingAndAvailabilityConfigs: [
              {
                regionCode: "FR",
                price: { currencyCode: "EUR", units: "1", nanos: 880000000 },
                availability: "AVAILABLE"
              },
              {
                regionCode: "US",
                price: { currencyCode: "USD", units: "2", nanos: 980000000 },
                availability: "AVAILABLE"
              }
            ]
          }
        ],
        regionsVersion: { version: "2025/03" }
      },
      updateMask: "listings,purchaseOptions",
      allowMissing: true,
      latencyTolerance: "PRODUCT_UPDATE_LATENCY_TOLERANCE_LATENCY_TOLERANT",
      regionsVersion: { version: "2025/03" }
    }
  ]
}
')"

echo "=== Request ==="
echo "PRODUCT_ID: ${PRODUCT_ID}"
echo "POST ${ENDPOINT}"
echo "Headers:"
echo "  Authorization: Bearer [REDACTED]"
echo "  Content-Type: application/json"
echo
echo "--- Request Body (pretty) ---"
echo "$REQUEST_BODY" | jq .
echo "-----------------------------"
echo

echo "=== Response ==="

exec 3>&1
set +e
curl --fail-with-body -sS \
  -X POST "$ENDPOINT" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  --data-binary "$REQUEST_BODY" \
  -w $'\n\n=== CURL METRICS ===\nHTTP_STATUS: %{http_code}\nTOTAL_TIME: %{time_total}s\n=== END ===\n' \
  2>&1 1>&3 | redact >&2
CURL_RC=${PIPESTATUS[0]}
set -e
exec 3>&-

echo
echo "curl exit code: ${CURL_RC}"
if [[ "$CURL_RC" -ne 0 ]]; then
  echo "❌ Request failed (curl rc=${CURL_RC}). Check the response body/headers above for routing or API details." >&2
  exit "$CURL_RC"
fi

echo "✅ Done"
```

</details>

---

### Responses

#### 200 OK

Request processed successfully.

```json
[
  {
    "oneTimeProduct": {
      "packageName": "payments.qa.test18",
      "productId": "coin_pack_etc_1772464980",
      "listings": [
        {
          "languageCode": "fr-FR",
          "title": "test fr 300 Pièces",
          "description": "Recevez 300 pièces instantanément"
        },
        {
          "languageCode": "en-US",
          "title": "test en 300 Coins",
          "description": "Receive 300 coins instantly"
        }
      ],
      "purchaseOptions": [
        {
          "purchaseOptionId": "default",
          "buyOption": {
            "legacyCompatible": true,
            "multiQuantityEnabled": false
          },
          "regionalPricingAndAvailabilityConfigs": [
            {
              "regionCode": "FR",
              "price": {
                "currencyCode": "EUR",
                "units": 1,
                "nanos": 880000000
              },
              "availability": "AVAILABLE"
            },
            {
              "regionCode": "US",
              "price": {
                "currencyCode": "USD",
                "units": 2,
                "nanos": 980000000
              },
              "availability": "AVAILABLE"
            }
          ]
        }
      ],
      "regionsVersion": {
        "version": "2025/03"
      }
    },
    "updateMask": "listings,purchaseOptions",
    "allowMissing": true,
    "latencyTolerance": "PRODUCT_UPDATE_LATENCY_TOLERANCE_LATENCY_TOLERANT",
    "regionsVersion": {
      "version": "2025/03"
    }
  }
]
```

#### 400 Bad Request

Invalid payload / validation failure.

```json
{
  "error":{
    "code":400,
    "message":"An invalid value was given in the following body field: \\u201cbody\\u201d, with the following error: invalid request body.",
    "errors":[
      {
        "message":{
          "enduser":"Invalid request body.",
          "technical":"Invalid request body."
        },
        "domain":"global",
        "reason":"badRequest",
        "location":"body"
      }
    ],
    "status":"INVALID_ARGUMENT"
  }
}
```

Typical causes:
- missing required fields
- invalid types/formats
- business rules not met

#### 401 Unauthorized

Authentication failure / invalid token.

```json
{
  "error":{
    "code":401,
    "message":"The given authentication credentials, to access the targeted resource, are invalid.",
    "errors":[
      {
        "message":"The given authentication credentials, to access the targeted resource, are invalid.",
        "domain":"global",
        "reason":"required"
      }
    ],
    "status":"UNAUTHENTICATED"
  }
}
```

Typical causes:
- missing or malformed `Authorization` header
- malformed JWT
- invalid signature
- unknown or revoked `kid`
- expired token (`exp`)
- token validity greater than 15 minutes (**`exp - iat > 900`**)
- `iat` too far in the future (outside clock-skew tolerance)
- missing `iss` / `sub`
- `iss` not equal to `clientId`
- `sub` not equal to `clientId`

#### 403 Forbidden

Token is valid, but the caller lacks permission to perform this operation.

```json
{
  "error":{
    "code":403,
    "message":"Access to the targeted resource is forbidden.",
    "errors":[
      {
        "message":"Access to the targeted resource is forbidden.",
        "domain":"global",
        "reason":"accessNotConfigured"
      }
    ],
    "status":"PERMISSION_DENIED"
  }
}
```

Typical causes:
- the client identified by `iss/sub` is not authorized for this endpoint
- the endpoint requires a different access level

#### 404 Not Found

The resource was not found

```json
{
  "error":{
    "code":404,
    "message":"The targeted resource was not found.",
    "errors":[
      {
        "message":"The targeted resource was not found.",
        "domain":"global",
        "reason":"notFound"
      }
    ],
    "status":"NOT_FOUND"
  }
}
```
Typical causes:
- the package is not available to receive monetization products
- the package does not exist under the supplied service account credentials

---

### Troubleshooting

- **400**
  - validate the request body against the endpoint’s expected schema
- **401: invalid signature**
  - confirm `kid` matches the public key registered for your credentials
  - confirm the private key used to sign matches the server-side public key
- **401: invalid issuer/subject**
  - confirm `iss` and `sub` are present and both equal to the `clientId` from `serviceAccount.json`
- **401: expired token / TTL**
  - confirm `iat`/`exp` are Unix seconds
  - confirm `exp - iat <= 900`
  - ensure system clock is correct (NTP) and server clock-skew tolerance is set
- **403**
  - confirm the permissions associated with your `clientId`
- **404**
  - confirm the package name settings via https://developers.appning.com

---

## **Submission API**

The Submission API publishes apps to Appning. Work happens on a draft called an **Edit**: open an Edit for a package, change its details, listings, images, APK and release information, validate it, then commit it.

All requests use the JWT Bearer authentication described in [Authentication (JWT Bearer)](#authentication-jwt-bearer).

### Base URL

```
https://ws-console.faa.faurecia-aptoide.com/api
```

Normal requests use `{BASE_URL}/androidpublisher/v3/applications/{packageName}/edits...`.
Uploads (APK and images) use `{BASE_URL}/upload/androidpublisher/v3/applications/{packageName}/edits/{editId}/...`.

The examples in this document assume:

```bash
BASE_URL="https://ws-console.faa.faurecia-aptoide.com/api"
PKG="com.example.app"
TOKEN="<JWT generated as described in Authentication (JWT Bearer)>"
```

A token is valid for at most 15 minutes. Generate a new one when it expires. A long session, such as a large APK upload, must renew the token between calls.

### Concepts

**Edit.** A draft submission for one package. Everything you change stays inside the Edit and is submitted only when you commit it. The Edit is identified by `editId`, a UUID returned when the Edit is opened.

**Package ownership.**

| State of the package | Opening an Edit | Other requests |
|---|---|---|
| Registered to your store | Allowed | Allowed |
| Not registered to any store | Allowed | Allowed for Edits that belong to your store |
| Registered to another store | `403` | `403` |

A request with an `editId` that does not exist, or that belongs to another store or to another package, returns `404`.

**Pre-filled data.** When the package already has an approved app, a new Edit starts with the data of the last approved version. The response of `POST /edits` shows what is still missing or invalid.

**Language (`{language}`).** A BCP-47 tag made of 2 or 3 letters plus an optional region of 2 or 3 characters. Examples: `en-US`, `pt-BR`, `fil`. Tags with a script subtag, such as `sr-Latn`, are not accepted.

**Default language.** The first language of the listing. The icon, the feature graphic and the video belong to it.

**Track.** There is one track, `production`, with one release. Release notes and distribution countries are written on the track, not on the listing.

**Monetization type.** `FREE` or `PAID`. Every Edit needs one, test apps included, and the Edit cannot be committed until it is set. The first submission of a package defines its type and no later version changes it, so an Edit on a package that already has a version starts with that type and needs no call.

### Flow

```
POST   /edits                                   open an Edit, returns editId
PATCH  /edits/{editId}/details                  contact, category, age rating, developer
PATCH  /edits/{editId}/listings/{language}      title and descriptions, per language
PATCH  /edits/{editId}/tracks/production        release notes per language, countries
POST   /upload/.../listings/{language}/icon     icon
POST   /upload/.../listings/{language}/featureGraphic
POST   /upload/.../listings/{language}/screenshot   repeat for each screenshot
POST   /upload/.../edits/{editId}/apks?uploadType=media   APK
PATCH  /edits/{editId}/monetization             FREE or PAID, new package only, after the APK
POST   /edits/{editId}:validate                 report; repeat until readyToCommit is true
POST   /edits/{editId}:commit                   submit
```

The middle steps can run in any order, except that the monetization type comes after the last APK upload. Three points to keep in mind:

1. Release notes do not go on the listing. `PATCH /listings/{language}` with `releaseNotes` returns `400` with reason `releaseNotesNotSupported`. Write them with `PATCH /tracks/production`. A language needs both its listing fields and its release note to be complete.
2. The app details need six values: `contactEmail`, `contactWebsite`, `category`, `ageRating`, `developerName` and `privacyPolicyUrl`.
3. A new package needs a monetization type, and every APK upload removes it. Upload the APK first, then set the type. See [Monetization](#monetization).

After each change, `GET /edits/{editId}` or `:validate` shows what is still missing.

### End-to-end examples

Two complete runs: publishing a new app and updating an app that is already published. Both use the same variables. Set them once.

```bash
API="$BASE_URL/androidpublisher/v3/applications/$PKG"
UP="$BASE_URL/upload/androidpublisher/v3/applications/$PKG"
AUTH=(-H "Authorization: Bearer $TOKEN")
JSON=(-H "Content-Type: application/json")
```

#### Publish a new app

Use this when the package has no approved app yet. The Edit starts empty, so you fill in every part.

**1. Open an Edit**

```bash
EDIT=$(curl -sS -X POST "$API/edits" "${AUTH[@]}" "${JSON[@]}" -d '{}' | jq -r .id)
```

**2. App details**

```bash
curl -sS -X PATCH "$API/edits/$EDIT/details" "${AUTH[@]}" "${JSON[@]}" -d '{
  "contactEmail": "support@example.com",
  "contactWebsite": "https://example.com",
  "category": 1365,
  "ageRating": 12,
  "developerName": "Acme Ltd",
  "privacyPolicyUrl": "https://example.com/privacy"
}'
```

**3. Listing text**

```bash
curl -sS -X PATCH "$API/edits/$EDIT/listings/en-US" "${AUTH[@]}" "${JSON[@]}" -d '{
  "title": "My App",
  "shortDescription": "Short summary",
  "fullDescription": "Full description of the app."
}'
```

**4. Release notes and countries**

```bash
curl -sS -X PATCH "$API/edits/$EDIT/tracks/production" "${AUTH[@]}" "${JSON[@]}" -d '{
  "releases": [{
    "releaseNotes": [{ "language": "en-US", "text": "First release." }],
    "countryTargeting": { "countries": ["BR", "PT"], "includeRestOfWorld": false }
  }]
}'
```

**5. Images and APK**

```bash
curl -sS -X POST "$UP/edits/$EDIT/listings/en-US/icon?uploadType=media" "${AUTH[@]}" \
  -H 'Content-Type: image/png' --data-binary @icon.png
curl -sS -X POST "$UP/edits/$EDIT/apks?uploadType=media" "${AUTH[@]}" \
  -H 'Content-Type: application/vnd.android.package-archive' --data-binary @app-release.apk
```

**6. Monetization type**

Set it after the APK. A later APK upload removes it, so set it again after the last upload.

```bash
curl -sS -X PATCH "$API/edits/$EDIT/monetization" "${AUTH[@]}" "${JSON[@]}" -d '{ "type": "FREE" }'
```

**7. Validate, then commit**

`:validate` lists anything still missing. Fix it and validate again until `readyToCommit` is `true`.

```bash
curl -sS -X POST "$API/edits/$EDIT:validate" "${AUTH[@]}" | jq '{readyToCommit}'
curl -sS -X POST "$API/edits/$EDIT:commit" "${AUTH[@]}"
```

#### Update an existing app

Use this when the package already has an approved app. The new Edit starts with the data of its last approved version, so you send only what changes. This example publishes a new version and changes the full description.

**1. Open an Edit**

```bash
EDIT=$(curl -sS -X POST "$API/edits" "${AUTH[@]}" "${JSON[@]}" -d '{}' | jq -r .id)
```

**2. Check what the Edit already contains**

```bash
curl -sS "$API/edits/$EDIT" "${AUTH[@]}"
curl -sS "$API/edits/$EDIT/listings" "${AUTH[@]}"
```

**3. Upload the new APK**

The `versionCode` must be new. Uploading a `versionCode` that already exists returns `apkVersionCodeAlreadyExists`. The monetization type of the app does not change: the Edit already carries it, and `PATCH .../monetization` is refused with `monetizationTypeLocked`.

```bash
curl -sS -X POST "$UP/edits/$EDIT/apks?uploadType=media" "${AUTH[@]}" \
  -H 'Content-Type: application/vnd.android.package-archive' --data-binary @app-release.apk
```

**4. Write the release notes of the new version**

```bash
curl -sS -X PATCH "$API/edits/$EDIT/tracks/production" "${AUTH[@]}" "${JSON[@]}" -d '{
  "releases": [{
    "releaseNotes": [{ "language": "en-US", "text": "Bug fixes and performance improvements." }]
  }]
}'
```

**5. Change only the fields that differ**

```bash
curl -sS -X PATCH "$API/edits/$EDIT/listings/en-US" "${AUTH[@]}" "${JSON[@]}" -d '{
  "fullDescription": "Updated description of the app."
}'
```

**6. Validate, then commit**

```bash
curl -sS -X POST "$API/edits/$EDIT:validate" "${AUTH[@]}" | jq '{readyToCommit}'
curl -sS -X POST "$API/edits/$EDIT:commit" "${AUTH[@]}"
```

### Submission API endpoints

In the table, `...` stands for `/androidpublisher/v3/applications/{packageName}/edits/{editId}`. Uploads use the `/upload/androidpublisher/v3/...` prefix.

| Method | Endpoint | Description | Documentation |
|---|---|---|---|
| POST | `/androidpublisher/v3/applications/{packageName}/edits` | Open an Edit | [Edits](#edits) |
| GET | `...` | Read an Edit | [Edits](#edits) |
| POST | `...:validate` | Validate an Edit | [Edits](#edits) |
| POST | `...:commit` | Submit an Edit | [Edits](#edits) |
| GET, PATCH | `.../details` | Read or change app details | [App details](#app-details) |
| GET | `.../listings` | List store listings | [Listings](#listings) |
| GET, PATCH, DELETE | `.../listings/{language}` | Read, change or remove a listing | [Listings](#listings) |
| GET, DELETE | `.../listings/{language}/{imageType}` | List or remove images | [Images](#images) |
| DELETE | `.../listings/{language}/{imageType}/{imageId}` | Remove one image | [Images](#images) |
| POST | `/upload/...listings/{language}/{imageType}` | Upload an image | [Images](#images) |
| GET | `.../apks` | List APKs | [APKs](#apks) |
| POST | `/upload/...apks` | Upload an APK | [APKs](#apks) |
| GET | `.../tracks`, `.../tracks/{track}` | Read release information | [Tracks](#tracks) |
| PATCH | `.../tracks/{track}` | Change release notes and countries | [Tracks](#tracks) |
| GET, PATCH | `.../monetization` | Read or set the monetization type | [Monetization](#monetization) |

Errors, status codes and `reason` values: [Errors](#errors).

### Edits

An Edit is a draft submission for one package. These endpoints open, read, validate and commit it.

Base path: `{BASE_URL}/androidpublisher/v3/applications/{packageName}/edits`.

#### `POST /applications/{packageName}/edits`

Opens an Edit for the package.

- Body: ignored. Send `{}`. Unknown fields do not cause an error.
- Success: `200` (not `201`).

```json
{
  "id": "5b0c1c1e-8a6a-4d6f-9d3e-0b4c2f6a7e11",
  "expiryTimeSeconds": "0",
  "validationDiagnostics": {
    "readyToCommit": false,
    "components": []
  }
}
```

- `id`: the `editId` to use in every other request.
- `expiryTimeSeconds`: always `"0"`.
- `validationDiagnostics`: same shape as the [`:validate`](#post-applicationspackagenameeditseditidvalidate) response. It shows what is still missing.

If the package has an approved app, the Edit starts with the data of its last approved version.

Errors: `401`, `403` (package registered to another store).

#### `GET /applications/{packageName}/edits/{editId}`

Returns the same body as `POST /edits`. `editId` must be a UUID, otherwise `400` with reason `badRequest`.

Errors: `400`, `401`, `403`, `404`.

#### `POST /applications/{packageName}/edits/{editId}:validate`

Checks the Edit without changing it. No body. Call it as often as needed.

`200` response:

```json
{
  "readyToCommit": false,
  "components": [
    {
      "componentType": "<part of the submission>",
      "status": "PENDING",
      "blocking": true,
      "diagnostics": [
        { "jsonPointer": "/developer/name", "reason": "required", "message": "..." }
      ]
    }
  ]
}
```

| Field | Meaning |
|---|---|
| `readyToCommit` | `true` when nothing blocks the commit. |
| `components[]` | One entry per part of the submission. |
| `components[].componentType` | Identifies the part of the submission the entry refers to. |
| `components[].status` | State of that part. |
| `components[].blocking` | `true` when this part is required for the Edit. Only diagnostics of required parts block the commit. |
| `components[].diagnostics[]` | Problems found: `jsonPointer` (RFC 6901 path to the value), `reason` and `message`. For a part that is not required they are informational. |

Errors: `400` (`editId` is not a UUID), `401`, `403`, `404`.

#### `POST /applications/{packageName}/edits/{editId}:commit`

Submits the Edit. No body (any body is ignored). The Edit must belong to your store and to the package in the URL.

| Case | Response |
|---|---|
| The Edit is ready | `200` with `{"id": "<editId>", "expiryTimeSeconds": "0"}` |
| The Edit is not ready | `400` with the validation report as the body, with no `error` key |
| The Edit was already submitted or deleted | `400`, reason `draftNotWritable` |
| `editId` is not a UUID | `400`, reason `badRequest` |
| The Edit does not exist, or belongs to another store or package | `404` |
| The package is registered to another store | `403` |
| Missing or invalid token | `401` |

To tell the two `400` bodies apart: an error response has an `error` key (see [Errors](#errors)); the validation report does not.

After a successful commit the Edit is submitted and can no longer be changed. Committing the same Edit twice submits it once; the second call returns `draftNotWritable`.

```bash
curl -sS -X POST "$API/edits/$EDIT:commit" -H "Authorization: Bearer $TOKEN"
```

### App details

Contact, category, age rating and developer information of the Edit.

Base path: `{BASE_URL}/androidpublisher/v3/applications/{packageName}/edits/{editId}/details`.

#### `GET .../details`

Returns the details as an object. The object is empty (`{}`) when nothing was filled in.

```json
{
  "defaultLanguage": "en-US",
  "contactEmail": "support@example.com",
  "contactWebsite": "https://example.com",
  "category": 1365,
  "ageRating": 12,
  "developerName": "Acme Ltd",
  "privacyPolicyUrl": "https://example.com/privacy"
}
```

#### `PATCH .../details`

Merge patch (RFC 7396): only the keys you send change, and `null` removes a key.

| Field | Type | Rule | `reason` on `400` |
|---|---|---|---|
| `defaultLanguage` | string | BCP-47 tag, same format as `{language}`. `null` is not accepted. | `defaultLanguageNotValid` |
| `contactEmail` | string or null | Valid email address | `contactEmailNotValid` |
| `contactWebsite` | string or null | Valid URL | `contactWebsiteNotUrl` |
| `category` | integer or null | Strict integer (`"42"` is refused). The id must be an existing category; take it from the Developer Portal category list. | `categoryNotValid` |
| `ageRating` | integer or null | One of `0`, `7`, `12`, `16`, `18` (minimum age) | `ageRatingNotValid` |
| `developerName` | string or null | Up to 64 characters | `developerNameNotValid` |
| `privacyPolicyUrl` | string or null | `http` or `https` URL, up to 512 characters | `privacyPolicyUrlNotValid` |
| `contactPhone` | string or null | Not supported | `contactPhoneNotSupported` |

The details are complete when `contactEmail`, `contactWebsite`, `category`, `ageRating`, `developerName` and `privacyPolicyUrl` are all set.

```bash
curl -sS -X PATCH "$API/edits/$EDIT/details" \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" -d '{
  "contactEmail": "support@example.com",
  "contactWebsite": "https://example.com",
  "category": 1365,
  "ageRating": 12,
  "developerName": "Acme Ltd",
  "privacyPolicyUrl": "https://example.com/privacy"
}'
```

`200` response: the resulting details object.

Errors: see [Errors](#errors).

### Listings

A listing is the store text of the app in one language.

Base path: `{BASE_URL}/androidpublisher/v3/applications/{packageName}/edits/{editId}/listings`.

`{language}` is a BCP-47 tag: 2 or 3 letters plus an optional region (`en-US`, `pt-BR`, `fil`). Tags with a script subtag, such as `sr-Latn`, are not accepted.

#### Listing object

```json
{
  "language": "en-US",
  "title": "My App",
  "shortDescription": "Short summary",
  "fullDescription": "Full description of the app.",
  "video": "https://youtu.be/..."
}
```

`video` appears only on the default language (the first one), and only when set.

#### `GET .../listings`

```json
{ "listings": [ { "language": "en-US", "title": "My App", "shortDescription": "...", "fullDescription": "..." } ] }
```

#### `GET .../listings/{language}`

Returns one listing object. A language that is not in the Edit returns `404` with reason `languageNotFound`.

#### `PATCH .../listings/{language}`

Creates the language if it does not exist and changes the fields you send.

| Field | Type | Limit | `reason` on `400` |
|---|---|---|---|
| `title` | string or null | 30 characters | `titleTooLong` |
| `shortDescription` | string or null | 80 characters | `shortDescriptionTooLong` |
| `fullDescription` | string or null | 4000 characters | `fullDescriptionTooLong` |
| `video` | string or null | Valid URL | `videoNotUrl` |
| `releaseNotes` | not accepted | Write release notes with [`PATCH .../tracks/production`](#tracks) | `releaseNotesNotSupported` |

```bash
curl -sS -X PATCH "$API/edits/$EDIT/listings/en-US" \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" -d '{
  "title": "My App",
  "shortDescription": "Short summary",
  "fullDescription": "Full description of the app."
}'
```

`200` response: the resulting listing.

#### `DELETE .../listings/{language}`

Removes the language from the Edit. `200` response with `{}`. The release note of that language is kept; clear it with `PATCH .../tracks/production` and `"text": null`.

Errors: see [Errors](#errors).

### Images

Icon, feature graphic and screenshots of a listing.

#### Image types

| `imageType` | Maximum size | Dimensions | Formats |
|---|---|---|---|
| `icon` | 5 MB | 512 x 512 | JPEG, PNG |
| `featureGraphic` | 15 MB | 1024 x 500 | JPEG, PNG |
| `screenshot` | 8 MB | Validated against the store size rules | JPEG, PNG |

`icon` and `featureGraphic` belong to the default language only. Listing them on another language returns an empty list; uploading them to another language returns `400` with reason `iconNotPerLanguage` or `featureGraphicNotPerLanguage`.

These types match the route but return `400` with reason `imageTypeNotSupported`: `phoneScreenshots` (use `screenshot`), `sevenInchScreenshots`, `tenInchScreenshots`, `tvScreenshots`, `wearScreenshots` and `tvBanner`.

#### `GET /androidpublisher/v3/applications/{packageName}/edits/{editId}/listings/{language}/{imageType}`

```json
{ "images": [ { "id": "7f0e3c1a-..." } ] }
```

Each item carries the image `id`. A language that is not in the Edit returns `404` with reason `languageNotFound`.

#### `POST /upload/androidpublisher/v3/applications/{packageName}/edits/{editId}/listings/{language}/{imageType}?uploadType=...`

Uploads an image. The query parameter `uploadType` is required:

| `uploadType` | Body |
|---|---|
| `media` | The image file as the raw body. Send `Content-Type` with the image type. |
| `multipart` | `multipart/related` with JSON metadata and the file. Maximum body size 15 MB. |

```bash
curl -sS -X POST "$UP/edits/$EDIT/listings/en-US/screenshot?uploadType=media" \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: image/png" --data-binary @shot1.png
```

`200` response:

```json
{ "image": { "id": "7f0e3c1a-...", "url": "https://...", "sha1": null } }
```

- For `icon` and `featureGraphic`, the upload replaces the existing image.
- For `screenshot`, the upload adds a new image.
- `sha1` is always `null`.

#### `DELETE .../listings/{language}/{imageType}/{imageId}`

Removes one image. `200` response with `{}`. An unknown image returns `404` with reason `imageNotFound`.

#### `DELETE .../listings/{language}/{imageType}`

Removes every image of that type in the language. `200` response:

```json
{ "deleted": [ { "id": "7f0e3c1a-..." } ] }
```

Errors: see [Errors](#errors).

### APKs

List and upload the APK of an Edit.

#### `GET /androidpublisher/v3/applications/{packageName}/edits/{editId}/apks`

```json
{
  "kind": "androidpublisher#apksListResponse",
  "apks": [
    { "versionCode": 42, "binary": { "sha1": "...", "sha256": "..." } }
  ]
}
```

`sha1` and `sha256` can be `null` for files uploaded before the hashes were stored.

#### `POST /upload/androidpublisher/v3/applications/{packageName}/edits/{editId}/apks?uploadType=media`

Uploads an APK. Only `uploadType=media` is supported: the APK is the raw request body. The maximum size is 1 GB.

```bash
curl -sS -X POST "$UP/edits/$EDIT/apks?uploadType=media" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/vnd.android.package-archive" \
  --data-binary @app-release.apk
```

`200` response:

```json
{ "versionCode": 42, "binary": { "sha1": "...", "sha256": "..." } }
```

The server detects the file type from its content, not from the `Content-Type` header. An Android App Bundle (`.aab`) is not accepted.

#### Upload errors

All are `400` responses (see [Errors](#errors) for the format).

| `reason` | Cause |
|---|---|
| `uploadTypeNotSupported` | `uploadType` is missing or is not `media` |
| `apkMissing` | The body is empty |
| `apkFileInvalid` | The file is not an APK |
| `apkTooLarge` | The file exceeds 1 GB |
| `bundleNotSupported` | The file is an Android App Bundle |
| `apkInvalid` | The APK is malformed |
| `apkVersionCodeAlreadyExists` | An APK with this `versionCode` is already uploaded |
| `apkVersionCodeInvalid` | The `versionCode` is invalid |
| `apkUnsigned` | The APK is not signed |
| `apkSignatureInvalid` | The signature is invalid |
| `apkSignatureMismatch` | The signature does not match the one already registered for the package |
| `apkSignatureSchemeTooOld` | The signature scheme is too old |
| `apkDebuggable` | The APK was built as debuggable |
| `apkPackageNameMismatch` | The package name inside the APK differs from `{packageName}` |
| `apkNoUploadPermission` | The caller cannot upload an APK for this package |

`apkFileInvalid` can also be returned for failures that cannot be told apart from "not an APK".

### Tracks

The track holds the release information of an Edit: version codes, release notes per language and distribution countries. There is one track, `production`, with one release. Any other track name returns `404` with reason `trackNotFound`.

Base path: `{BASE_URL}/androidpublisher/v3/applications/{packageName}/edits/{editId}/tracks`.

#### `GET .../tracks`

```json
{
  "kind": "androidpublisher#tracksListResponse",
  "tracks": [
    {
      "track": "production",
      "releases": [
        {
          "name": "1.2.0",
          "versionCodes": ["42"],
          "status": "draft",
          "countryTargeting": { "countries": ["BR", "PT"], "includeRestOfWorld": false },
          "releaseNotes": [ { "language": "en-US", "text": "Bug fixes." } ]
        }
      ]
    }
  ]
}
```

- `name` and `versionCodes` come from the APK uploaded to the Edit.
- `status` is `draft`, or `inProgress` once the Edit is submitted.

#### `GET .../tracks/{track}`

Returns one track: `{ "track": "production", "releases": [ ... ] }`, without the `kind` field.

#### `PATCH .../tracks/production`

Changes release notes and distribution countries.

| Field | Rule | `reason` on `400` |
|---|---|---|
| `releases` | List with at most 1 item | `multipleReleasesNotSupported` |
| `releases[0].releaseNotes[].language` | BCP-47 tag | `invalidLanguageTag` |
| `releases[0].releaseNotes[].text` | String up to 500 characters, or `null` to clear the note of that language | `releaseNotesTooLong` |
| `releases[0].countryTargeting.countries[]` | 2-letter country codes | `invalidCountryCode` |
| `releases[0].countryTargeting.includeRestOfWorld` | Boolean | |
| `releases[0].status` | `draft` or `completed` only; both change nothing | `trackReleaseStatusNotSupported` |
| `releases[0].versionCodes` | Digits. Echo of the `GET` value; an error if it differs from the uploaded APK | `versionCodeNotFound` |
| `releases[0].name` | Accepted and ignored | |
| `releases[0].userFraction`, `releases[0].inAppUpdatePriority` | Not supported | `trackFieldNotSupported` |

Behavior:

- `releaseNotes` merges per language. Naming `en-GB` leaves `pt-BR` unchanged.
- Naming a language that the Edit does not have yet creates the language with only its release note. That language stays incomplete until its listing fields exist.
- `countryTargeting` replaces the previous value as a whole. `includeRestOfWorld: true` together with a non-empty `countries` returns `400` with reason `countryTargetingNotRepresentable`.

```bash
curl -sS -X PATCH "$API/edits/$EDIT/tracks/production" \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" -d '{
  "releases": [{
    "releaseNotes": [{ "language": "en-US", "text": "Bug fixes and performance improvements." }],
    "countryTargeting": { "countries": ["BR", "PT"], "includeRestOfWorld": false }
  }]
}'
```

`200` response: the track, in the `GET` format.

Errors: see [Errors](#errors).

### Monetization

The monetization type says whether the app is free or paid: `{ "type": "FREE" }` or `{ "type": "PAID" }`. The price is not set here.

The first submission of a package defines its type, and no later version changes it. A package already has a type when it has any version that is not removed: published, pending review, rejected or a test version.

#### `GET .../monetization`

Returns the type of the Edit. An Edit on a package that already has a type starts with it, so nothing needs to be set. For a new package the answer is `{}` until a type is chosen.

```json
{ "type": "FREE" }
```

#### `PATCH .../monetization`

Body: `{ "type": "FREE" }`, `{ "type": "PAID" }` or `{ "type": null }`. It is a JSON merge patch. `200` returns the stored value.

| Case | Answer |
|---|---|
| The package already has a type and the body has a `type` (`FREE`, `PAID`, the current value or `null`) | `400`, reason `monetizationTypeLocked`. Nothing is written |
| New package, `FREE` or `PAID`, and no APK is uploaded yet | `400`, reason `apkNotUploaded` |
| New package, `FREE` or `PAID`, after an APK upload | `200` |
| New package, `null` | `200`. Clears the type and needs no APK. The Edit cannot be committed until a type is set again |
| Any other value, or a value that is not a string | `400`, reason `monetizationTypeNotValid` |

These errors carry `location: /type`.

Behavior:

- On a new package, every successful APK upload removes the type. Set it again after the last upload. On a package that already has a type, an upload leaves it alone.
- Two Edits of one new package can both choose a type. The first one to be committed defines it. `:commit` of the other answers `400` with reason `monetizationTypeLocked`, submits nothing and leaves the Edit open.
- Changing a published app from paid to free is not done through this API.

Errors: see [Errors](#errors).

### Errors

Authentication errors and token rules are in [`Authentication (JWT Bearer)`](#authentication-jwt-bearer) and [Troubleshooting](#troubleshooting).

#### Error format

Submission API errors use this body:

```json
{
  "error": {
    "code": 400,
    "message": "The title field must not be greater than 30 characters.",
    "errors": [
      {
        "domain": "global",
        "reason": "titleTooLong",
        "message": "The title field must not be greater than 30 characters."
      }
    ]
  }
}
```

Some errors also carry `location` (a JSON pointer to the value) and `locationType` inside `errors[0]`. Read the `reason`, not the message text.

The only exception is [`:commit`](#post-applicationspackagenameeditseditidcommit) on an Edit that is not ready: it returns the validation report, which has no `error` key.

#### HTTP status

| Status | Cause |
|---|---|
| `400` | Invalid body or parameter, an Edit that can no longer be changed, or an Edit that is not ready to commit |
| `401` | Missing, malformed, expired or invalid token |
| `403` | The package is registered to another store |
| `404` | The Edit does not exist or belongs to another store or package; the language, image or track does not exist |
| `500` | Unexpected server failure |

#### Common `reason` values

| `reason` | Meaning |
|---|---|
| `badRequest` | `editId` is not a UUID |
| `draftNotWritable` | The Edit was already submitted or deleted |
| `languageNotFound`, `imageNotFound`, `trackNotFound` | The language, image or track does not exist (`404`) |
| `invalidComponentData` | The value was rejected and no more specific reason applies |
| `uploadTypeNotSupported` | `uploadType` is missing or invalid |
| `imageMissing`, `imageTypeInvalid`, `imageTooLarge`, `imageDimensionsInvalid`, `imageTypeNotSupported` | Image upload errors, see [Images](#images) |
| `iconNotPerLanguage`, `featureGraphicNotPerLanguage` | Icon or feature graphic sent to a language that is not the default |
| `apk...`, `bundleNotSupported` | APK upload errors, see [APKs](#apks) |
| `apkNotUploaded`, `monetizationTypeNotValid`, `monetizationTypeLocked` | Monetization errors, see [Monetization](#monetization). `monetizationTypeLocked` can also come from `:commit` |

Field-level reasons (`titleTooLong`, `ageRatingNotValid`, `invalidCountryCode`, ...) are listed with each endpoint: [App details](#app-details), [Listings](#listings), [Tracks](#tracks), [Monetization](#monetization).
