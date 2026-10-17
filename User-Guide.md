# User guide

[Русский](User-Guide-RU)

The application has two roles: **Administrator** and **Doctor**. The menu on the left shows only what the role may use. The bottom of the menu shows the versions of the web app and of the API.

## Signing in

![Sign in](images/login.gif)

Enter the login and the password. If two-factor authentication is enabled for the account, enter the 6-digit code from the authenticator app in the third field. After the first sign-in the application offers to set up two-factor authentication; you can skip it and do it later under **Account security**.

![Account security](images/account-security.jpg)

## First sign-in: choose your own password

An administrator creates every account and sets an initial password. When a new user signs in for the first time, the application does not let them in until they choose a new password (at least 12 characters, entered twice).

![First sign-in](images/first-login-password-change.gif)

---

## Administrator

### Create a user

**New user** creates an administrator or a doctor. A doctor also needs at least one specialisation and a work status.

![Create a doctor](images/admin-create-user.gif)

Give the initial password to the user in person; they must change it at the first sign-in.

### Schedule

The weekly calendar shows appointments of all doctors, or of one doctor chosen in the filter. Appointment colour shows its status.

![Schedule](images/schedule-admin.jpg)

| Colour | Status |
|---|---|
| Amber | Pending |
| Blue | Confirmed |
| Teal | In progress |
| Green | Completed |
| Purple | Rescheduled |

Cancelled appointments are hidden. Click **New appointment** (or an empty hour) to book a visit.

![New appointment](images/admin-new-appointment.gif)

### Doctors and two-factor authentication

The **Doctors** table lists doctors with their specialisations and work status. The **2FA** switch turns two-factor authentication on or off for a doctor. When you turn it on, the application shows the shared key once; give it to the doctor so they can add it to an authenticator app. Turning it off removes the key and the doctor's trusted devices.

![Doctors and 2FA](images/admin-doctors-2fa.gif)

### Reference data

| Page | Content |
|---|---|
| Policies | Policy number, type (mandatory, voluntary, mixed), insurer, description |
| Insurance providers | Name, licence number, phone |
| Specialisations | Specialisations and the number of doctors in each |
| Patients | Patient directory: birth date, phone, blood group, allergies |
| Medical cards | Card number, patient, policy number and diagnoses |

![Policies](images/policies.jpg)

![Insurance providers](images/insurance-providers.jpg)

![Specialisations](images/specialisations.jpg)

![Patients](images/patients.jpg)

![Medical cards](images/medical-cards-admin.jpg)

---

## Doctor

### Current appointment

The **Current appointment** tab shows the visit that is in progress or, if there is none, the nearest one (a visit that started up to 30 minutes ago still counts as current). **Start appointment** moves it to *In progress*; **Complete appointment** finishes it. **Open medical card** goes to the patient's card.

The **Schedule** shows only your own upcoming appointments.

![Schedule and current appointment](images/doctor-current-appointment.gif)

### Adding a note to a medical card

In a medical card press **New note**. Fill in the date of the visit, the patient's complaints and the diagnoses:

- pick diagnoses that are already in the card, and/or
- add new ones as an ICD code and a name.

A new diagnosis is created and added to the patient's card automatically. If the card already has a diagnosis with the same ICD code, it is reused. Diagnoses are always shown as "code - name".

![Add a note](images/doctor-card-note.gif)

![Medical cards for a doctor](images/medical-cards-doctor.jpg)

Doctors cannot see the policy number in the list (policies are an administrator-only section), so that column shows a dash.
