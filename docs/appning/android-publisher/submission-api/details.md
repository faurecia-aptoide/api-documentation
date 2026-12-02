# App details

Contact, category, age rating and developer information of the Edit.

Authentication: [`Authentication (JWT Bearer)`](../../../../README.md#authentication-jwt-bearer).

Base path: `{BASE_URL}/androidpublisher/v3/applications/{packageName}/edits/{editId}/details`.

## `GET .../details`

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

## `PATCH .../details`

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

Errors: see [`errors.md`](./errors.md).
