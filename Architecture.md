# Architecture

[Русский](Architecture-RU)

## Projects

| Project | Role |
|---|---|
| `WS_ClinicService` | Web API: controllers, MediatR handlers, validators, mapping, authentication |
| `ClinicServiceBase` | Contracts: DTOs, repository interfaces, exceptions |
| `ClinicServiceContext` | Domain entities and enums |
| `ClinicServiceDAL` | EF Core data access: contexts for SQLite, SQL Server and PostgreSQL, repositories, migrations |
| `ClinicServiceDBTools` | Console utility for database setup |
| `CSFrontEnd` | Angular application (standalone components, Angular Material) |

All backend projects share one version (`<Version>` in each `.csproj`), exposed by `GET /health` and in the OpenAPI document.

## Request flow

```
HTTP -> Controller -> MediatR request -> Handler -> Unit of work -> Repository -> EF Core -> database
                        FluentValidation (filter)   AutoMapper (entity <-> DTO)
```

Controllers stay thin: they build a request object and hand it to MediatR. Handlers hold the logic. Validation runs in an action filter; errors become a uniform `ErrorResponse` through exception middleware and an exception filter.

## Versioned (snapshot) data

Most entities are *snapshots*: patient, medical card, policy, insurance provider, specialisation, diagnosis, appointment, person and card note. A snapshot has:

| Field | Meaning |
|---|---|
| `Id` | Identifier of this version |
| `EntityId` | Identifier of the real-world object, the same for all versions |
| `Version`, `ValidFrom`, `ValidTo` | Version number and validity interval |
| `IsCurrent`, `IsDeleted` | Current flag and soft-delete flag |

An update never changes a row in place: the current version is closed and a new one is created. A delete only marks the row. `POST /<resource>/{entityId}/restore` brings a deleted object back. A global query filter makes every normal query return current, non-deleted rows only.

**References between entities** use `EntityId` (a card refers to a patient, a note refers to a card and to diagnoses). Appointments, diagnoses and notes refer to the doctor by the doctor's `Id`; see [known limitations](Development#known-limitations).

## Main entities

```
Patient 1---* MedicalCard *---0..1 Policy *---1 InsuranceProvider
MedicalCard 1---* Diagnosis
MedicalCard 1---* CardNote *---* Diagnosis
Doctor *---* Specialisation
Doctor 1---* Appointment *---1 Patient
Doctor 1---1 Schedule (list of appointments)
Person (Administrator | Doctor) 1---1 AccountSecurityState
```

The full diagram is in `UML/Clinic.ncp`.

## Appointment statuses

`Pending`, `Confirmed`, `Cancelled`, `Completed`, `Rescheduled`, `InProgress`. A doctor moves an appointment from *Pending/Confirmed* to *InProgress* and then to *Completed*.

## Frontend

- Standalone components, lazy-loaded routes, signals.
- `AuthService` keeps the current user (decoded from the access token), `authInterceptor` adds the bearer token and refreshes it once on a 401.
- Route guards: `authGuard`, `adminGuard`, `doctorGuard`.
- Enum values in `core/models/enums.ts` match what the API sends (PascalCase strings).
- The version comes from `package.json`.
