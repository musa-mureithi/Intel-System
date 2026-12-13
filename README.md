# Intel System

Intel System is a full-stack intelligence and personnel management application. It combines Django REST services with a React/Vite interface for authentication, operations, intelligence reports, personnel search, facial recognition, audit logging, and clearance-based access control.

## System overview

The system is divided into two applications:

- **Django backend:** REST APIs, JWT authentication, PostgreSQL integration, facial search, encrypted fields, audit logging, and administrative tools.
- **React frontend:** Browser interface for login, dashboard navigation, operations, reports, personnel search, facial/identity/DNA search, and audit log review.

```text
UI/                         React 19 + Vite frontend
  src/
    pages/                  Application screens
    hook/useSearch.jsx      Personnel text search hook
Server/CIA/                 Django project
  CIA/                      Project settings and root URLs
  Agency/                   Personnel, operations, reports, and search
  audit/                    Audit middleware, models, views, and security
  db.sqlite3                Existing SQLite file (not used by configured PostgreSQL settings)
  manage.py                 Django command-line entry point
```

## Features

### Authentication and authorization

- Django username/password authentication
- TOTP two-factor authentication with QR-code setup
- JWT access tokens and refresh tokens through Simple JWT
- Frontend route protection based on token presence and expiration
- Clearance and role checks for operations and reports
- Django superuser restriction for the audit log API

### Personnel management

The `Person` model represents personnel and associated identities:

- User account
- Full name and person type
- Unit
- Clearance type and clearance level
- Blood type
- DNA identifier
- Identity number
- Profile image
- Status
- TOTP secret
- Face embedding data

Personnel types include director, vice director, commander, intelligence analyst, field agent, soldier, informant, and civilian.

### Operations

Operations contain:

- Unique identity number
- Mission name
- Description
- Classification level
- Assigned internal personnel
- External personnel names
- Creator and updater

High-clearance users can create and update operations. Existing operation data is returned based on user clearance and high-rank status.

### Reports

Reports are linked to operations and contain:

- Author
- Subject
- Content
- Role-based clearance
- Creation and update timestamps

Directors, vice directors, commanders, and intelligence analysts can manage reports. Report visibility is filtered by clearance.

### Unified search

The unified search endpoint accepts:

- Face image upload or camera capture
- Identity number
- DNA identifier

Face searches use:

- DeepFace `Facenet` embeddings
- FAISS nearest-neighbor lookup
- Temporary local files that are removed after processing
- Cleartext and encrypted/clearance result handling

### Audit trail

The audit application records API activity, including:

- User
- Action type
- IP address and user agent
- HTTP method and endpoint
- Status code
- Resource and resource ID
- Sanitized request and response data
- Timestamp
- Old and new values where supplied

Sensitive fields such as passwords, OTP values, refresh tokens, content, and TOTP secrets are redacted in audit data.

## Technology stack

### Backend

| Component | Technology |
|---|---|
| Framework | Django 5.2 / Django REST Framework |
| Authentication | Simple JWT |
| Database | PostgreSQL |
| Face recognition | DeepFace, TensorFlow, OpenCV, Pillow |
| Vector search | FAISS |
| File storage | Cloudinary |
| Static files | WhiteNoise |
| 2FA | PyOTP and QRCode |
| Server | Gunicorn |
| Performance profiling | django-silk |

### Frontend

| Component | Technology |
|---|---|
| Library | React 19 |
| Routing | React Router 7 |
| Build tool | Vite 8 |
| HTTP | Fetch API |
| JWT handling | jwt-decode |

## Requirements

- Python 3.10 or later is recommended
- Node.js 20 or later is recommended
- PostgreSQL
- Cloudinary account for media storage
- Camera access in the browser for live facial scans

## Backend setup

From the repository root:

```powershell
cd ".\Server\CIA"
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

Create a `.env` file in `Server/CIA/`:

```dotenv
SECRET_KEY=<replace-with-a-long-random-secret>
DEBUG=True
ENCRYPTION_KEY=<Fernet-compatible-base64-key>

DB_NAME=<database-name>
DB_USER=<database-user>
DB_PASSWORD=<database-password>
DB_HOST=127.0.0.1
DB_PORT=5432

CLOUD_NAME=<cloudinary-cloud-name>
API_KEY=<cloudinary-api-key>
API_SECRET=<cloudinary-api-secret>
```

Apply migrations and create an administrator:

```powershell
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

The backend runs at `http://127.0.0.1:8000/` by default.

### Database configuration

The active Django settings connect to PostgreSQL using `DB_*` environment variables. Although `db.sqlite3` and a SQLite settings block exist in the project, those values are not active in the current configuration.

### Encryption key

`ENCRYPTION_KEY` is required because selected model fields use custom encrypted fields for sensitive mission, report, DNA, blood, and embedding data. Use a stable Fernet-compatible key and never change it without a documented migration and backup plan.

## Frontend setup

In another terminal:

```powershell
cd ".\UI"
npm install
npm run dev
```

Vite normally serves the frontend at `http://localhost:5173/`.

Before running in a different environment, set each frontend `BASE_URL` constant to the deployed or locally running Django API URL. The current source uses a development tunnel URL in several page modules. A shared environment-variable configuration is recommended.

Example with Vite:

```dotenv
VITE_API_BASE_URL=http://127.0.0.1:8000
```

Then replace the page-level URL constants with `import.meta.env.VITE_API_BASE_URL`.

## Running checks

Backend:

```powershell
cd ".\Server\CIA"
python manage.py check
python manage.py test
```

Frontend:

```powershell
cd ".\UI"
npm run lint
npm run build
```

## API reference

All endpoints except login and the public API home require a JWT bearer token unless noted otherwise. JWT format:

```text
Authorization: Bearer <access-token>
```

### Authentication

| Method | Endpoint | Access | Description |
|---|---|---|---|
| GET | `/` | Public | API welcome message |
| POST | `/login/` | Public | Password login, TOTP setup, or TOTP verification |
| POST | `/logout/` | Authenticated | Attempts to blacklist a supplied refresh token |

Login request:

```json
{
  "username": "analyst",
  "password": "password",
  "otp_code": "123456"
}
```

The login response may contain `setup_2fa`, `require_otp`, `success`, or `error`. On success, the response contains `access`, `refresh`, and `profile`.

### Dashboard

| Method | Endpoint | Access | Description |
|---|---|---|---|
| GET | `/dashboard/` | Authenticated | Current user's profile |

### Personnel

| Method | Endpoint | Access | Description |
|---|---|---|---|
| GET | `/search_person/?q=<name>` | Authenticated | Search personnel by name and apply field clearance |

### Operations

| Method | Endpoint | Access | Description |
|---|---|---|---|
| GET | `/operation/` | Authenticated | List accessible operations |
| POST | `/operation/` | Clearance level 4+ | Create an operation |
| PUT | `/operation/<id>/` | Clearance level 4+ | Update an operation |

Create/update request:

```json
{
  "identity_number": "OP-2026-001",
  "mission_name": "Operation Name",
  "description": "Operation description",
  "clearance_type": "SECRET",
  "Assigned_Personnel": "Name One, Name Two"
}
```

Clearance levels supported by the data model:

| Level | Label |
|---|---|
| 6 | Admin |
| 5 | High command |
| 4 | Command |
| 3 | Operational |
| 1 | Low |

Classification values include `UNCLASSIFIED`, `CONFIDENTIAL`, `CLASSIFIED`, `SECRET`, and `TOP-SECRET`.

### Reports

| Method | Endpoint | Access | Description |
|---|---|---|---|
| POST | `/create_report/` | High-clearance roles | Create a report |
| GET | `/list_reports/` | Authenticated | List reports visible to the user |
| GET | `/report/<id>/` | High-clearance roles | Retrieve a report |
| PUT/PATCH | `/report/<id>/` | High-clearance roles | Update a report |
| DELETE | `/report/<id>/` | High-clearance roles | Delete a report |

Create request:

```json
{
  "operation_id": 1,
  "subject": "Situation report",
  "content": "Report content",
  "role_based_access": "CONFIDENTIAL"
}
```

### Unified search

| Method | Endpoint | Access | Description |
|---|---|---|---|
| POST | `/unified_search/` | Authenticated | Search by image, identity number, or DNA ID |

Multipart form fields:

- `image_file`: image upload
- `identity_number`: exact identity number
- `dna_id`: exact DNA identifier

## Frontend routes

| Route | Purpose | Authentication |
|---|---|---|
| `/` | Public landing page | No |
| `/login` | Login and TOTP setup | No |
| `/dashboard` | Profile and operations summary | Yes |
| `/operation` | Operation manager | Yes |
| `/report` | Report manager | Yes |
| `/scan` | Unified personnel search | Yes |
| `/audit-logs` | Audit log viewer | Yes, superuser API |
| `/logout` | Logout flow | Yes |

## Security notes

- Keep `SECRET_KEY`, `ENCRYPTION_KEY`, database credentials, and Cloudinary credentials outside source control.
- The frontend stores JWT access and refresh state in browser local storage. A production deployment should evaluate secure cookie or other hardened token storage.
- JWT access lifetime is one hour; refresh lifetime is seven days.
- CORS and CSRF trusted origins are currently configured as explicit development/tunnel values. Replace these with production frontend origins.
- Audit middleware redacts sensitive fields but should be reviewed before using audit data for compliance evidence.
- Face recognition is not sufficient evidence of identity and should be used only as part of a reviewed identification process.
- The default Django REST permission requires authentication; endpoint-level restrictions still apply through role and clearance checks.

## Deployment

Render configuration files are included:

- `Server/CIA/render.yaml`: Django web service
- `UI/render.yaml`: Vite static site

Backend Render settings should provide all environment variables listed above. The build command collects static files, and Gunicorn serves `CIA.wsgi.application`.

Frontend Render settings build with `npm install && npm run build` and publish `dist`.

Before deployment:

1. Replace development and tunnel URLs with production URLs.
2. Add production frontend origins to Django CORS and CSRF settings.
3. Set `DEBUG=False`.
4. Configure PostgreSQL and Cloudinary.
5. Migrate the database.
6. Build and deploy the frontend.

## Common maintenance commands

```powershell
# Create database migrations
python manage.py makemigrations

# Apply migrations
python manage.py migrate

# Open Django shell
python manage.py shell

# Collect static files
python manage.py collectstatic --noinput

# Build frontend
npm run build
```

## Troubleshooting

### Django fails to start

- Confirm `SECRET_KEY`, `ENCRYPTION_KEY`, and all `DB_*` variables exist.
- Confirm PostgreSQL is reachable.
- Run `python manage.py check`.

### Login succeeds but JWT requests fail

- Confirm the frontend sends `Authorization: Bearer <access-token>`.
- Confirm the token has not expired.
- Confirm the frontend is using the correct backend URL.

### Camera search fails

- Use HTTPS or localhost for browser camera access.
- Grant browser camera permissions.
- Verify that a clear face is visible in the frame.

### Face search returns no match

- Confirm personnel records contain valid `face_embeddings`.
- Confirm the uploaded image contains a detectable face.
- Confirm the FAISS model dimensions match the stored embedding dimensions.

### Frontend cannot call the API

- Confirm CORS includes the frontend origin.
- Confirm the backend host is reachable.
- Check the browser network console for exact status codes.
