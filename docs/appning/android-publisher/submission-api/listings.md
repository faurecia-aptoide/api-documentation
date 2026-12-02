# Listings

A listing is the store text of the app in one language.

Authentication: [`Authentication (JWT Bearer)`](../../../../README.md#authentication-jwt-bearer).

Base path: `{BASE_URL}/androidpublisher/v3/applications/{packageName}/edits/{editId}/listings`.

`{language}` is a BCP-47 tag: 2 or 3 letters plus an optional region (`en-US`, `pt-BR`, `fil`). Tags with a script subtag, such as `sr-Latn`, are not accepted.

## Listing object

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

## `GET .../listings`

```json
{ "listings": [ { "language": "en-US", "title": "My App", "shortDescription": "...", "fullDescription": "..." } ] }
```

## `GET .../listings/{language}`

Returns one listing object. A language that is not in the Edit returns `404` with reason `languageNotFound`.

## `PATCH .../listings/{language}`

Creates the language if it does not exist and changes the fields you send.

| Field | Type | Limit | `reason` on `400` |
|---|---|---|---|
| `title` | string or null | 30 characters | `titleTooLong` |
| `shortDescription` | string or null | 80 characters | `shortDescriptionTooLong` |
| `fullDescription` | string or null | 4000 characters | `fullDescriptionTooLong` |
| `video` | string or null | Valid URL | `videoNotUrl` |
| `releaseNotes` | not accepted | Write release notes with [`PATCH .../tracks/production`](./tracks.md) | `releaseNotesNotSupported` |

```bash
curl -sS -X PATCH "$API/edits/$EDIT/listings/en-US" \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" -d '{
  "title": "My App",
  "shortDescription": "Short summary",
  "fullDescription": "Full description of the app."
}'
```

`200` response: the resulting listing.

## `DELETE .../listings/{language}`

Removes the language from the Edit. `200` response with `{}`. The release note of that language is kept; clear it with `PATCH .../tracks/production` and `"text": null`.

Errors: see [`errors.md`](./errors.md).
