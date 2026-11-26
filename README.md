# Lost & Found App

A web-based lost and found platform for campus communities. Users can report lost or found items with a photo, location, and contact details, then manage their own reports. Built with Flask, SQLAlchemy, and Tailwind CSS.

> Final project for **PROKOM UGM / TRi 2025**.

![Python](https://img.shields.io/badge/Python-3.11+-3776AB?logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-3.1-000000?logo=flask&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.4-06B6D4?logo=tailwindcss&logoColor=white)

## Features

- **Authentication** — classic email/password signup and login, plus **Sign in with Google** (OAuth 2.0 via Authlib).
- **Create reports** — submit either a *lost* or *found* item with name, description, location, contact, and an uploaded photo.
- **Image uploads** — files are stored with UUID filenames to avoid collisions.
- **Manage your reports** — edit or delete only the reports you own.
- **Profile page** — see every report you have submitted.
- **Admin dashboard** — browse all reports and remove inappropriate ones.
- **Localized timestamps** — report times are shown in **WIB (Asia/Jakarta)**.
- **Responsive UI** — Tailwind CSS with a compiled build for production.

## Tech stack

| Layer | Technology |
| --- | --- |
| Backend | Flask 3.1 (application factory + blueprints) |
| ORM / DB | Flask-SQLAlchemy, Flask-Migrate (Alembic), SQLite |
| Auth | Session-based, plus Authlib for Google OAuth |
| Frontend | Jinja2 templates, Tailwind CSS 3.4 |
| Deployment | Docker, Fly.io (`fly.toml`, persistent volume at `/data`) |

## Getting started

### Prerequisites

- Python 3.11+
- Node.js 18+ (only needed to rebuild Tailwind CSS)

### Installation

```bash
git clone https://github.com/Raharinda/lostnfound-flask.git
cd lostnfound-flask

python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt

# install frontend tooling and build the CSS (optional if static/css/tailwind.css already exists)
npm install
npm run build
```

### Environment variables

Create a `.env` file in the project root:

```env
SECRET_KEY=change-me-to-a-random-string
GOOGLE_CLIENT_ID=your-google-client-id
GOOGLE_CLIENT_SECRET=your-google-client-secret
```

| Variable | Required | Description |
| --- | --- | --- |
| `SECRET_KEY` | Yes (in production) | Signs session cookies. Falls back to a default value if unset — **never** rely on that in production. |
| `GOOGLE_CLIENT_ID` | For Google login | OAuth client ID from Google Cloud Console. |
| `GOOGLE_CLIENT_SECRET` | For Google login | OAuth client secret. |

To enable Google login locally, add this authorized redirect URI in the Google Cloud Console:

```
http://localhost:8080/auth/google/callback
```

### Database

The app uses SQLite. Locally the database lives at `instance/data.db`; on Fly.io it lives on the persistent volume at `/data/data.db`.

```bash
flask db upgrade      # apply existing migrations
```

`run.py` also calls `db.create_all()` on startup, so a fresh clone works without running migrations.

### Run

```bash
python run.py
```

The app is served at **http://localhost:8080**.

For Tailwind development with auto-rebuild:

```bash
npm run watch
```

## Project structure

```
.
├── app/
│   ├── __init__.py            # app factory, extensions, config, blueprint registration
│   ├── models.py              # User, Report, Project models
│   ├── main/routes.py         # landing / index page
│   ├── auth/routes.py         # signup, login, logout, Google OAuth
│   ├── report/                # create, edit, delete lost & found reports
│   ├── profiles/routes.py     # user profile page
│   ├── admin/routes.py        # admin dashboard
│   └── project/routes.py      # experimental project blueprint
├── templates/                 # Jinja2 templates
├── static/                    # compiled CSS, images, uploaded photos
├── migrations/                # Alembic migrations
├── instance/data.db           # local SQLite database
├── run.py                     # entry point (port 8080)
├── Dockerfile
├── fly.toml
└── requirements.txt
```

## Routes

| Method | Path | Description |
| --- | --- | --- |
| GET | `/` | Landing page and latest reports |
| GET, POST | `/auth/signup` | Register a new account |
| GET, POST | `/auth/login` | Login with email and password |
| GET | `/auth/login/google` | Start Google OAuth flow |
| GET | `/auth/google/callback` | Google OAuth callback |
| GET | `/auth/logout` | Clear the session |
| GET, POST | `/report/` | List reports / submit a new one (login required) |
| GET, POST | `/report/edit/<id>` | Edit one of your reports |
| GET | `/report/delete/<id>` | Delete one of your reports |
| GET | `/profile/` | Your profile and your reports |
| GET | `/admin/reports` | Admin: all reports |
| GET | `/admin/reports/delete/<id>` | Admin: delete any report |

## Deployment

### Docker

```bash
docker build -t lostnfound .
docker run -p 8080:8080 --env-file .env lostnfound
```

### Fly.io

The included `fly.toml` is configured for an app named `lostnfound` with a volume mounted at `/data`, used for both the SQLite database and uploaded photos.

```bash
fly launch      # first time
fly volumes create lostnfound_data --size 1
fly secrets set SECRET_KEY=... GOOGLE_CLIENT_ID=... GOOGLE_CLIENT_SECRET=...
fly deploy
```

Add `https://<your-app>.fly.dev/auth/google/callback` as an authorized redirect URI for Google login in production.

## Known limitations

- Admin access is currently hardcoded to the user with **ID 1** (`app/admin/routes.py`).
- Delete actions are implemented as `GET` routes, so they are not CSRF-protected.
- Uploads are validated only by file extension; MIME type and size are not checked.
- `vercel.json` targets `app.py`, which does not exist in this repository — deployment relies on Docker/Fly.io instead.
- The `project` blueprint references `templates/project/index.html`, which is not included.

## Author

**Raharinda Nadhif** — [@Raharinda](https://github.com/Raharinda)

## License

No license has been specified for this project.
