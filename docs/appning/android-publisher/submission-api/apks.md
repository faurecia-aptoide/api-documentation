# APKs

List and upload the APK of an Edit.

Authentication: [`Authentication (JWT Bearer)`](../../../../README.md#authentication-jwt-bearer).

## `GET /androidpublisher/v3/applications/{packageName}/edits/{editId}/apks`

```json
{
  "kind": "androidpublisher#apksListResponse",
  "apks": [
    { "versionCode": 42, "binary": { "sha1": "...", "sha256": "..." } }
  ]
}
```

`sha1` and `sha256` can be `null` for files uploaded before the hashes were stored.

## `POST /upload/androidpublisher/v3/applications/{packageName}/edits/{editId}/apks?uploadType=media`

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

## Upload errors

All are `400` responses (see [`errors.md`](./errors.md) for the format).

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
