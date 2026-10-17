# Security

[Русский](Security-RU)

## Sign-in and tokens

`POST /auth/login` checks the login and the password, then the second factor when it is enabled. On success it returns:

| Token | Lifetime | Notes |
|---|---|---|
| Access token (JWT, HMAC-SHA256) | 15 minutes (`Jwt:ExpiresMinutes`) | Claims: login, role (`Administrator` or `Doctor`), `uid` (user id), permissions |
| Refresh token | 30 days | Random 64 bytes; only its SHA-256 hash is stored. Single use: every refresh issues a new token and revokes the old one |

Requests carry `Authorization: Bearer <access token>`. When the access token expires, the web app calls `POST /auth/refresh` once and repeats the request. `POST /auth/logout` revokes the refresh token. The web app keeps both tokens in `localStorage`.

## Account protection

- 5 wrong passwords lock the account for 15 minutes.
- `/auth/login` and `/auth/change-password` are rate limited.
- Every security event (sign-in, failed second factor, password change, 2FA changes) is written to the audit table.

## Two-factor authentication (TOTP)

- A user sets it up under **Account security**: scan the key in an authenticator app and confirm with a code. The user can ask the application to trust the device for 30 days (HttpOnly cookie).
- An administrator can switch it on or off for a doctor with `PUT /doctors/{id}/two-factor`. Switching it on returns the shared secret once; switching it off removes the secret and revokes trusted devices.

## Initial password and forced change

1. An administrator creates a user with an initial password (`password`, at least 12 characters).
2. The account is flagged `MustChangePassword`.
3. At the first sign-in `POST /auth/login` checks the credentials (and the second factor) but returns **428** and no tokens.
4. The web app opens the "Choose a new password" page and calls `POST /auth/change-password` with the current credentials, the new password and its confirmation. The new password must differ from the current one.
5. The flag is cleared and the user signs in normally.

The credentials travel between the two screens in the router state only, never in the URL.

## Roles

| Area | Administrator | Doctor |
|---|---|---|
| Users, doctors, specialisations, insurers, policies | yes | no |
| Appointments | create and view all | the calendar shows their own upcoming appointments (the API itself does not restrict appointments by doctor) |
| Medical cards, patients, diagnoses, card notes | yes | yes |
| Two-factor switch for doctors | yes | no |
| Own account security | yes | yes |

## Configuration notes

- Set `Jwt:Secret` to a random value of 32 bytes or more and keep it out of the repository (environment variable or user secrets).
- A Debug build in the Development environment adds a convenience token (`debug-admin`) to requests that have no `Authorization` header. It does not exist in Release builds.
