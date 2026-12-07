# CareerPilot AI

CareerPilot AI is a Flask-based career preparation workspace that brings resume improvement, interview practice, career planning, and job-search tools into one application.

The project is designed around practical, evidence-led guidance. AI suggestions are grounded in the user's profile, resume, target role, and recorded activity; diagnostic scores are not hiring or placement predictions.

## What the application includes

### Student workspace

- **Account and profile management** for fresher and experienced candidates.
- **Resume analysis** for uploaded PDF resumes, including section extraction, skills, evidence, scannability, and role-alignment diagnostics.
- **Resume drafting and export** with editable content and downloadable PDF or Word documents.
- **AI interview practice** with role and difficulty selection, generated questions, answer evaluation, rubric-based feedback, and interview history.
- **Career roadmaps** with role-specific learning steps and progress-oriented guidance.
- **Career chatbot** for questions based on the user's saved career context.
- **Dashboard coaching** that summarizes preparation activity and recommends next actions.

### Career tools

The tools area includes focused workflows for:

- Job matching and role-fit guidance
- Skill-gap analysis
- Cover-letter drafting
- Application tracking with status, priority, dates, notes, and next actions
- Resume tailoring
- Professional positioning and career-switch planning
- Achievement and evidence writing
- ATS language review
- LinkedIn profile improvement
- Recruiter messages
- Promotion and leadership positioning
- Career-story building

### Administration

The admin console supports user and account-status management, AI feature flags, AI usage logs, activity logs, and application settings.

## Technology stack

- **Backend:** Python, Flask, Jinja templates
- **Frontend:** HTML, CSS, Bootstrap 5, and vanilla JavaScript
- **Database:** MySQL accessed through PyMySQL
- **AI provider:** Groq-compatible chat and JSON completions through `httpx`
- **Resume processing:** `pdfplumber` for PDF text extraction and local resume diagnostics
- **Document generation:** Local PDF and Word document builders, with optional Reactive Resume PDF export
- **Deployment:** Flask development server or Gunicorn

## Project structure

```text
AI-Career-Portal/
├── app.py                 # Flask application entry point
├── config.py              # Environment-based MySQL and admin configuration
├── requirements.txt       # Python dependencies
├── ai_modules/            # AI prompts, resume parsing, diagnostics, and exports
├── routes/                # Flask blueprints for auth, resume, interview, tools, and admin
├── database/              # MySQL helpers and reference SQL schemas
├── templates/             # Jinja pages and reusable layout partials
├── static/                # CSS, JavaScript, and images
├── uploads/               # Runtime uploads; ignored by Git
├── outputs/               # Project reports and generated project artifacts
└── README.md              # Project documentation
```

## Local setup

### 1. Clone the repository

```bash
git clone https://github.com/rohanadityasahoo/AI-Career-Portal.git
cd AI-Career-Portal
```

### 2. Create and activate a virtual environment

**Windows PowerShell**

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

**macOS/Linux**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Create the MySQL database

Create a database before starting the application:

```sql
CREATE DATABASE careerpilot_ai
  CHARACTER SET utf8mb4
  COLLATE utf8mb4_unicode_ci;
```

The application creates and upgrades several feature tables at runtime. The SQL files in `database/` document the schemas used for authentication, roadmaps, interviews, career tools, and AI administration.

### 5. Configure environment variables

Create a `.env` file in the project root. Do not commit it.

```dotenv
SECRET_KEY=replace-with-a-long-random-value

MYSQL_HOST=localhost
MYSQL_PORT=3306
MYSQL_USER=root
MYSQL_PASSWORD=your-mysql-password
MYSQL_DB=careerpilot_ai

# Required for live AI-generated responses.
GROQ_API_KEY=your-groq-api-key
GROQ_MODEL=openai/gpt-oss-20b

# Optional: enables Reactive Resume PDF export.
REACTIVE_RESUME_API_URL=https://rxresu.me/api/openapi
REACTIVE_RESUME_API_KEY=your-reactive-resume-api-key

# Optional admin bootstrap configuration.
ADMIN_EMAIL=admin@example.com
ADMIN_PASSWORD=change-this-password

PORT=5000
FLASK_DEBUG=1
```

The configuration also accepts Railway-style MySQL names such as `MYSQLHOST`, `MYSQLPORT`, `MYSQLUSER`, `MYSQLPASSWORD`, and `MYSQLDATABASE`.

### 6. Start the application

```bash
python app.py
```

Open [http://127.0.0.1:5000](http://127.0.0.1:5000) in a browser.

For a production-style process on a Linux host:

```bash
gunicorn app:app
```

## Typical user flow

1. Register an account and select a fresher or experienced profile.
2. Complete the profile with the target role, skills, education, experience, and career goals.
3. Upload a PDF resume and optionally provide a target job description.
4. Review the resume diagnostics and build an improved resume draft.
5. Practice an interview for a selected role and difficulty.
6. Generate a roadmap, review skill gaps, tailor applications, and track follow-up actions from the dashboard.

## AI and data handling

- Groq is used for configured AI generation and evaluation workflows.
- Resume extraction and several diagnostics run locally before AI feedback is requested.
- AI feature flags and request outcomes are recorded for the admin console.
- Resume and profile information can be sent to the configured AI provider when a live AI feature is used; review your provider settings before deploying with real user data.
- The application explicitly treats resume and dashboard scores as preparation diagnostics, not guaranteed ATS results, placement estimates, or hiring decisions.
- Uploaded files, `.env`, logs, and local runtime data are excluded from version control through `.gitignore`.

## Configuration notes

- Maximum upload size is **16 MB**.
- PDF resume uploads are the supported resume input format.
- If `GROQ_API_KEY` is missing or unavailable, live model-backed features may return fallback guidance or be unavailable.
- If Reactive Resume is not configured or its export fails, the application falls back to its local PDF renderer.
- Replace the development `SECRET_KEY` before any deployment.
- Use a strong admin password or provide a pre-generated `ADMIN_PASSWORD_HASH` for production deployments.

## Reference database files

| File | Purpose |
| --- | --- |
| `database/auth_roles.sql` | Admins, activity logs, AI feature flags, usage logs, and professional profiles |
| `database/career_roadmaps.sql` | Saved career roadmap data |
| `database/career_tools.sql` | Job application tracking data |
| `database/interview_results.sql` | Interview session history |
| `database/db.py` | Connection helpers and runtime schema initialization |

## Development notes

This repository is intended for learning, demonstration, and continued development. Before deploying publicly, add production-grade protections such as HTTPS, secure secret management, rate limiting, stronger session settings, error monitoring, and a reviewed privacy policy.

## License

No license file is currently included in the repository. Add a license before distributing the project outside its intended educational or development context.
