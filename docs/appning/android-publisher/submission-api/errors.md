# Errors

Authentication errors and token rules are in [`Authentication (JWT Bearer)`](../../../../README.md#authentication-jwt-bearer) and [Troubleshooting](../../../../README.md#troubleshooting).

## Error format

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

The only exception is [`:commit`](./edits.md#post-applicationspackagenameeditseditidcommit) on an Edit that is not ready: it returns the validation report, which has no `error` key.

## HTTP status

| Status | Cause |
|---|---|
| `400` | Invalid body or parameter, an Edit that can no longer be changed, or an Edit that is not ready to commit |
| `401` | Missing, malformed, expired or invalid token |
| `403` | The package is registered to another store |
| `404` | The Edit does not exist or belongs to another store or package; the language, image or track does not exist |
| `500` | Unexpected server failure |

## Common `reason` values

| `reason` | Meaning |
|---|---|
| `badRequest` | `editId` is not a UUID |
| `draftNotWritable` | The Edit was already submitted or deleted |
| `languageNotFound`, `imageNotFound`, `trackNotFound` | The language, image or track does not exist (`404`) |
| `invalidComponentData` | The value was rejected and no more specific reason applies |
| `uploadTypeNotSupported` | `uploadType` is missing or invalid |
| `imageMissing`, `imageTypeInvalid`, `imageTooLarge`, `imageDimensionsInvalid`, `imageTypeNotSupported` | Image upload errors, see [`images.md`](./images.md) |
| `iconNotPerLanguage`, `featureGraphicNotPerLanguage` | Icon or feature graphic sent to a language that is not the default |
| `apk...`, `bundleNotSupported` | APK upload errors, see [`apks.md`](./apks.md) |

Field-level reasons (`titleTooLong`, `ageRatingNotValid`, `invalidCountryCode`, ...) are listed with each endpoint: [`details.md`](./details.md), [`listings.md`](./listings.md), [`tracks.md`](./tracks.md).
