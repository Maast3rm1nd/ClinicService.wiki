# API

[Русский](API-RU)

The full contract is `ApiDesign/ClinicService.yaml` (OpenAPI 3). A running API serves the same description at `/openapi/v1.yaml` and an interactive reference at `/scalar`.

## Conventions

- JSON in camelCase; enums as **PascalCase strings** (`"InProgress"`, `"AtWork"`); `null` values are omitted.
- Dates are ISO 8601 with an offset.
- Errors: `{ "code": 422, "message": "..." }` with the matching HTTP status.
- Every resource has the same shape:

| Method | Path | Purpose |
|---|---|---|
| GET | `/<resource>` | List: `{ "data": [...] }` |
| POST | `/<resource>` | Create |
| POST | `/<resource>/filter` | Filtered list: `{ "items": [...] }` |
| GET | `/<resource>/{id}` | By `Id` |
| PUT | `/<resource>/{id}` | Update (creates a new version) |
| DELETE | `/<resource>/{id}` | Soft delete |
| POST | `/<resource>/{entityId}/restore` | Restore a deleted object |

Resources: `patients`, `medical-cards`, `policies`, `insurance-providers`, `doctors`, `specialisations`, `diagnoses`, `card-notes`, `appointments`, `schedules`, `persons` (administrators).

## Filtering

The body of `/filter` is an array of conditions `[field, operation, value]` joined by `"And"` / `"Or"`. Query parameters: `takeCount`, `sortBy`, `sortDesc`.

```json
[
  ["doctor", "Equal", "b1f699da-bf53-40e7-919f-44334e662f33"],
  "And",
  ["status", "AnyOf", ["Pending", "Confirmed", "InProgress"]],
  "And",
  ["appointmentDateTime", "GreaterThanOrEqual", "2026-10-17T12:00:00Z"]
]
```

Operations: `Equal`, `Contains`, `GreaterThan`, `GreaterThanOrEqual`, `LessThan`, `LessThanOrEqual`, `AnyOf`. Field names are case-insensitive.

## Authentication endpoints

| Endpoint | Purpose |
|---|---|
| `POST /auth/login` | Sign in. 200 with tokens, 401 invalid credentials or code, **428** password change required |
| `POST /auth/change-password` | Replace the initial password |
| `POST /auth/refresh`, `POST /auth/logout` | Rotate or revoke the refresh token |
| `GET /auth/2fa/status`, `POST /auth/2fa/setup`, `/confirm`, `/disable` | Two-factor setup for the current user |
| `PUT /doctors/{id}/two-factor` | Administrator switches two-factor on or off for a doctor |
| `GET /health` | `{ status, version, timestamp }` |

## Medical card notes

`POST /card-notes` creates a note and, in the same request, can create diagnoses:

```json
{
  "medicalCard": "<card entityId>",
  "doctor": "<doctor id>",
  "dateNote": "2026-10-17T12:30:00Z",
  "patientsComplaints": "Headache in the evening",
  "diagnoses": ["<existing diagnosis entityId>"],
  "newDiagnoses": [{ "icdCode": "E78.5", "name": "Hyperlipidemia, unspecified" }]
}
```

New diagnoses are added to the medical card's `diagnoses` list. A diagnosis with the same ICD code that the card already has is reused.
