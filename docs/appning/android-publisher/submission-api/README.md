# Appning Developer API - Submission API

The Submission API publishes apps to Appning. Work happens on a draft called an **Edit**: open an Edit for a package, change its details, listings, images, APK and release information, validate it, then commit it.

All requests use JWT Bearer authentication. See [`Authentication (JWT Bearer)`](../../../../README.md#authentication-jwt-bearer).

## Structure

- [`edits.md`](./edits.md): open, read, validate and commit an Edit
- [`details.md`](./details.md): app details (contact, category, age rating, developer)
- [`listings.md`](./listings.md): store listing text per language
- [`images.md`](./images.md): icon, feature graphic and screenshots
- [`apks.md`](./apks.md): APK list and upload
- [`tracks.md`](./tracks.md): release notes and distribution countries
- [`errors.md`](./errors.md): error format, status codes and `reason` values

## Base URL

```
https://product.faa.faurecia-aptoide.com/api/8.20240517
```

Normal requests use `{BASE_URL}/androidpublisher/v3/applications/{packageName}/edits...`.
Uploads (APK and images) use `{BASE_URL}/upload/androidpublisher/v3/applications/{packageName}/edits/{editId}/...`.

The examples in this folder assume:

```bash
BASE_URL="https://product.faa.faurecia-aptoide.com/api/8.20240517"
PKG="com.example.app"
TOKEN="<JWT generated as described in Authentication (JWT Bearer)>"
```

A token is valid for at most 15 minutes. Generate a new one when it expires. A long session, such as a large APK upload, must renew the token between calls.

## Concepts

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

## Full flow

```
POST   /edits                                   open an Edit, returns editId
PATCH  /edits/{editId}/details                  contact, category, age rating, developer
PATCH  /edits/{editId}/listings/{language}      title and descriptions, per language
PATCH  /edits/{editId}/tracks/production        release notes per language, countries
POST   /upload/.../listings/{language}/icon     icon
POST   /upload/.../listings/{language}/featureGraphic
POST   /upload/.../listings/{language}/screenshot   repeat for each screenshot
POST   /upload/.../edits/{editId}/apks?uploadType=media   APK
POST   /edits/{editId}:validate                 report; repeat until readyToCommit is true
POST   /edits/{editId}:commit                   submit
```

The middle steps can run in any order. Two points to keep in mind:

1. Release notes do not go on the listing. `PATCH /listings/{language}` with `releaseNotes` returns `400` with reason `releaseNotesNotSupported`. Write them with `PATCH /tracks/production`. A language needs both its listing fields and its release note to be complete.
2. The app details need six values: `contactEmail`, `contactWebsite`, `category`, `ageRating`, `developerName` and `privacyPolicyUrl`.

After each change, `GET /edits/{editId}` or `:validate` shows what is still missing.

## End-to-end example

```bash
API="$BASE_URL/androidpublisher/v3/applications/$PKG"
UP="$BASE_URL/upload/androidpublisher/v3/applications/$PKG"
AUTH=(-H "Authorization: Bearer $TOKEN")
JSON=(-H "Content-Type: application/json")

# 1. Open an Edit
EDIT=$(curl -sS -X POST "$API/edits" "${AUTH[@]}" "${JSON[@]}" -d '{}' | jq -r .id)

# 2. App details
curl -sS -X PATCH "$API/edits/$EDIT/details" "${AUTH[@]}" "${JSON[@]}" -d '{
  "contactEmail": "support@example.com",
  "contactWebsite": "https://example.com",
  "category": 1365,
  "ageRating": 12,
  "developerName": "Acme Ltd",
  "privacyPolicyUrl": "https://example.com/privacy"
}'

# 3. Listing text
curl -sS -X PATCH "$API/edits/$EDIT/listings/en-US" "${AUTH[@]}" "${JSON[@]}" -d '{
  "title": "My App",
  "shortDescription": "Short summary",
  "fullDescription": "Full description of the app."
}'

# 4. Release notes and countries
curl -sS -X PATCH "$API/edits/$EDIT/tracks/production" "${AUTH[@]}" "${JSON[@]}" -d '{
  "releases": [{
    "releaseNotes": [{ "language": "en-US", "text": "Bug fixes and performance improvements." }],
    "countryTargeting": { "countries": ["BR", "PT"], "includeRestOfWorld": false }
  }]
}'

# 5. Images and APK
curl -sS -X POST "$UP/edits/$EDIT/listings/en-US/icon?uploadType=media" "${AUTH[@]}" \
  -H 'Content-Type: image/png' --data-binary @icon.png
curl -sS -X POST "$UP/edits/$EDIT/apks?uploadType=media" "${AUTH[@]}" \
  -H 'Content-Type: application/vnd.android.package-archive' --data-binary @app-release.apk

# 6. Validate, then commit
curl -sS -X POST "$API/edits/$EDIT:validate" "${AUTH[@]}" | jq '{readyToCommit}'
curl -sS -X POST "$API/edits/$EDIT:commit" "${AUTH[@]}"
```

## Endpoints

| Method | Path | Documentation |
|---|---|---|
| POST | `/applications/{packageName}/edits` | [`edits.md`](./edits.md#post-applicationspackagenameedits) |
| GET | `/applications/{packageName}/edits/{editId}` | [`edits.md`](./edits.md#get-applicationspackagenameeditseditid) |
| POST | `/applications/{packageName}/edits/{editId}:validate` | [`edits.md`](./edits.md#post-applicationspackagenameeditseditidvalidate) |
| POST | `/applications/{packageName}/edits/{editId}:commit` | [`edits.md`](./edits.md#post-applicationspackagenameeditseditidcommit) |
| GET, PATCH | `.../edits/{editId}/details` | [`details.md`](./details.md) |
| GET | `.../edits/{editId}/listings` | [`listings.md`](./listings.md) |
| GET, PATCH, DELETE | `.../edits/{editId}/listings/{language}` | [`listings.md`](./listings.md) |
| GET, DELETE | `.../edits/{editId}/listings/{language}/{imageType}` | [`images.md`](./images.md) |
| DELETE | `.../edits/{editId}/listings/{language}/{imageType}/{imageId}` | [`images.md`](./images.md) |
| POST | `/upload/.../edits/{editId}/listings/{language}/{imageType}` | [`images.md`](./images.md) |
| GET | `.../edits/{editId}/apks` | [`apks.md`](./apks.md) |
| POST | `/upload/.../edits/{editId}/apks` | [`apks.md`](./apks.md) |
| GET | `.../edits/{editId}/tracks`, `.../tracks/{track}` | [`tracks.md`](./tracks.md) |
| PATCH | `.../edits/{editId}/tracks/{track}` | [`tracks.md`](./tracks.md) |

In the table, `...` stands for `/applications/{packageName}`.
