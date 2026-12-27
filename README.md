# Campus Fix-It

Campus Fix-It is a role-based campus maintenance reporting system built with Flask, MySQL, and Firebase. It gives students, maintenance workers, and administrators a shared workflow for reporting, assigning, tracking, and resolving campus facilities issues.

## Features

- Student issue reporting with categories and file uploads
- Maintenance worker assignment and status updates
- Administrator oversight and category management
- Separate dashboards for students, workers, and administrators
- Firebase-backed authentication/configuration support
- MySQL data models and SQL migration scripts
- Vercel deployment configuration

## Tech Stack

- Python and Flask
- MySQL
- Firebase Admin SDK
- Jinja and HTML/CSS
- SQL
- Vercel

## Roles

| Role | Main responsibilities |
|---|---|
| Student | Submit reports and monitor their status |
| Worker | Review assigned reports and update progress |
| Admin | Manage reports, categories, users, and assignments |

## Getting Started

### Prerequisites

- Python 3.10 or newer
- MySQL
- A Firebase project for authentication or application credentials

### Installation

```bash
git clone https://github.com/adolph-mulangatshivalo/campus-fix-it-web.git
cd campus-fix-it-web
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

On Windows, activate the environment with:

```bash
.venv\Scripts\activate
```

### Environment Variables

Create a `.env` file in the project root:

```env
SECRET_KEY=replace-with-a-long-random-value
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your-database-password
DB_NAME=campus_fix_it
DB_PORT=3306
FIREBASE_CREDENTIALS={"project_id":"..."}
```

Use the SQL files in `database/` to initialize the MySQL schema.

### Run Locally

```bash
python app.py
```

Open `http://127.0.0.1:5000`.

## Project Structure

```text
campus-fix-it-web/
├── app.py                  # Application entry point and blueprint registration
├── routes/                 # Student, worker, admin, and authentication routes
├── models/                 # Firebase/document-oriented models
├── models_sql/             # SQL-oriented models
├── database/               # Schema and migration SQL
├── templates/              # Jinja HTML templates
├── utils/                  # Shared decorators and helpers
├── create_admin.py         # Administrator setup script
└── vercel.json             # Vercel deployment settings
```

## Security Notes

- Never commit real database passwords or Firebase service-account credentials.
- Replace the default Flask secret key before deployment.
- Keep temporary or generated files out of version control.

## Status

This project is actively developed as a campus facilities and maintenance management application.

## Author

Built by [Adolph Mulanga Tshivalo](https://github.com/adolph-mulangatshivalo).
