# Clinic Service

**English** | [Русский](Home-RU)

Clinic Service is a clinic registry system: patients, medical cards, insurance, doctors, a weekly appointment calendar and the notes doctors leave in a patient's medical card. It consists of an ASP.NET Core 10 API and an Angular single-page application. Current version: **0.1.0**.

![Sign in](images/login.gif)

## What it does

| For administrators | For doctors |
|---|---|
| Create users (administrators and doctors) with an initial password | See only their own upcoming appointments in the calendar |
| Manage doctors, specialisations, insurance providers, policies | "Current appointment" tab: the visit in progress or the nearest one |
| Register patients and keep their medical cards | Start and complete an appointment |
| Book appointments for any doctor in a weekly calendar | Open the patient's medical card |
| Switch two-factor authentication on or off for any doctor | Add a note: date, complaints, diagnoses (new diagnoses go into the card automatically) |

## Pages

- [Getting started](Getting-Started) - run the API and the web app on your machine
- [User guide](User-Guide) - every screen, with animated walkthroughs
- [Architecture](Architecture) - projects, layers, versioned data
- [Security](Security) - tokens, two-factor authentication, forced password change
- [API](API) - conventions, filtering, endpoint overview
- [Development](Development) - migrations, versioning, conventions, known limitations

## Repository layout

```
CSBackEnd/    ASP.NET Core solution (API, domain, data access, DB utility)
CSFrontEnd/   Angular application
ApiDesign/    OpenAPI description (ClinicService.yaml)
UML/          Database diagram (Clinic.ncp)
DataBase/     Local SQLite database
wiki/         This documentation
```
