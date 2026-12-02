# Edits

An Edit is a draft submission for one package. These endpoints open, read, validate and commit it.

Authentication: [`Authentication (JWT Bearer)`](../../../../README.md#authentication-jwt-bearer).

Base path: `{BASE_URL}/androidpublisher/v3/applications/{packageName}/edits`.

## `POST /applications/{packageName}/edits`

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

## `GET /applications/{packageName}/edits/{editId}`

Returns the same body as `POST /edits`. `editId` must be a UUID, otherwise `400` with reason `badRequest`.

Errors: `400`, `401`, `403`, `404`.

## `POST /applications/{packageName}/edits/{editId}:validate`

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

## `POST /applications/{packageName}/edits/{editId}:commit`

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

To tell the two `400` bodies apart: an error response has an `error` key (see [`errors.md`](./errors.md)); the validation report does not.

After a successful commit the Edit is submitted and can no longer be changed. Committing the same Edit twice submits it once; the second call returns `draftNotWritable`.

```bash
curl -sS -X POST "$API/edits/$EDIT:commit" -H "Authorization: Bearer $TOKEN"
```
