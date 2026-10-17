# Development

[Русский](Development-RU)

## Build and run

```bash
dotnet build CSBackEnd/CSBackEnd.slnx
cd CSFrontEnd && npm install && npx ng build
```

## Versions

Backend: change `<Version>` in each `.csproj` (`WS_ClinicService`, `ClinicServiceBase`, `ClinicServiceContext`, `ClinicServiceDAL`, `ClinicServiceDBTools`). Frontend: `version` in `package.json` (and the root entries of `package-lock.json`). The API reports its version in `GET /health`, the OpenAPI `info.version` and the log on start; the web app shows both versions at the bottom of the menu and the sign-in page. Keep `info.version` in `ApiDesign/ClinicService.yaml` in step.

## Database migrations

There is one set of migrations per provider (`Migrations/Sqlite`, `Migrations/Mssql`, `Migrations/Pgsql`). Add the same change to all three:

```bash
cd CSBackEnd/ClinicServiceDAL
for c in Sqlite Mssql Pgsql; do
  dotnet ef migrations add <Name> \
    --startup-project ../WS_ClinicService --project . \
    --context ${c}ClinicDbContext --output-dir Migrations/$c
done
```

Apply to a SQLite file:

```bash
CLINIC_CONNECTION_STRING="Data Source=/full/path/clinic.db" \
dotnet ef database update --startup-project ../WS_ClinicService --project . --context SqliteClinicDbContext
```

The API also migrates automatically on start when `Database:AutoMigrate` is true. If the API is running, its output folder is locked on Windows; add `--configuration Release` to build elsewhere.

## Adding a resource (pattern)

1. Entity in `ClinicServiceContext/Entities` (derive from `SnapshotBase` for versioned data).
2. DTO and repository interface in `ClinicServiceBase`; repository in `ClinicServiceDAL/Repositories`.
3. `DbSet`, snapshot configuration in `ClinicDbContext`; migrations for all providers.
4. Requests in `WS_ClinicService/Contracts/Requests`, MediatR queries, commands and handlers in `Core/Requests`.
5. FluentValidation validators in `Core/Validators`, AutoMapper maps in `Mapping`.
6. A thin controller; restore command in `RestoreSnapshotRequests.cs`.
7. Describe it in `ApiDesign/ClinicService.yaml` and `UML/Clinic.ncp`.

## Documentation animations

The GIFs in `wiki/images` are assembled from browser screenshots of the running app (one frame per step, about 1.5 s each).

## Known limitations

- **Doctor references use `Id`.** Appointments, diagnoses and notes store the doctor's `Id`, which changes whenever the doctor is edited (a new version is created). After editing a doctor, old appointments no longer match that doctor. The planned fix is to reference doctors by `EntityId` everywhere (token `uid` claim, appointment form, filters).
- **Policies are administrator-only**, so doctors see a dash instead of the policy number in the medical card list.
- Tokens are stored in `localStorage`; an HttpOnly refresh cookie would be safer against XSS.
- The "set password by link" endpoints (`/auth/password-setup/*`) and the page `/set-password` are no longer used by user creation.
- Doctors' own calendar shows upcoming appointments only; past ones are not listed.
