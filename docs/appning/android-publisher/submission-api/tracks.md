# Tracks

The track holds the release information of an Edit: version codes, release notes per language and distribution countries. There is one track, `production`, with one release. Any other track name returns `404` with reason `trackNotFound`.

Authentication: [`Authentication (JWT Bearer)`](../../../../README.md#authentication-jwt-bearer).

Base path: `{BASE_URL}/androidpublisher/v3/applications/{packageName}/edits/{editId}/tracks`.

## `GET .../tracks`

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

## `GET .../tracks/{track}`

Returns one track: `{ "track": "production", "releases": [ ... ] }`, without the `kind` field.

## `PATCH .../tracks/production`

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

Errors: see [`errors.md`](./errors.md).
