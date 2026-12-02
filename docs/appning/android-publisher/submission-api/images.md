# Images

Icon, feature graphic and screenshots of a listing.

Authentication: [`Authentication (JWT Bearer)`](../../../../README.md#authentication-jwt-bearer).

## Image types

| `imageType` | Maximum size | Dimensions | Formats |
|---|---|---|---|
| `icon` | 5 MB | 512 x 512 | JPEG, PNG |
| `featureGraphic` | 15 MB | 1024 x 500 | JPEG, PNG |
| `screenshot` | 8 MB | Validated against the store size rules | JPEG, PNG |

`icon` and `featureGraphic` belong to the default language only. Listing them on another language returns an empty list; uploading them to another language returns `400` with reason `iconNotPerLanguage` or `featureGraphicNotPerLanguage`.

These types match the route but return `400` with reason `imageTypeNotSupported`: `phoneScreenshots` (use `screenshot`), `sevenInchScreenshots`, `tenInchScreenshots`, `tvScreenshots`, `wearScreenshots` and `tvBanner`.

## `GET /androidpublisher/v3/applications/{packageName}/edits/{editId}/listings/{language}/{imageType}`

```json
{ "images": [ { "id": "7f0e3c1a-..." } ] }
```

Each item carries the image `id`. A language that is not in the Edit returns `404` with reason `languageNotFound`.

## `POST /upload/androidpublisher/v3/applications/{packageName}/edits/{editId}/listings/{language}/{imageType}?uploadType=...`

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

## `DELETE .../listings/{language}/{imageType}/{imageId}`

Removes one image. `200` response with `{}`. An unknown image returns `404` with reason `imageNotFound`.

## `DELETE .../listings/{language}/{imageType}`

Removes every image of that type in the language. `200` response:

```json
{ "deleted": [ { "id": "7f0e3c1a-..." } ] }
```

Errors: see [`errors.md`](./errors.md).
