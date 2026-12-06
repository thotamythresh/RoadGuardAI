# RoadGuardAI

RoadGuardAI is a road-safety application with a FastAPI accident-severity prediction API, a static frontend, and MySQL persistence.

## Requirements

- Python packages in `backend/requirements.txt`
- MySQL 8.0+
- The trained model and metadata in `backend/model/`
- Optional `US_Accidents_Last_3_Years.csv` in the project root for hotspot data

## Configuration

Copy `backend/.env.example` to `backend/.env` and set your MySQL credentials. Keep `.env` private; it is ignored by Git.

The backend creates the configured database and required tables when its first database connection succeeds. It migrates existing prediction and emergency tables by adding a nullable `user_id` and a user index/foreign key. Existing rows are preserved as unowned legacy records: regular accounts cannot see or delete them, while admins can review and manage them.

For production, set `APP_ENV=production` (which enables the Secure session-cookie flag), serve both frontend and API over HTTPS, and set `FRONTEND_ORIGINS` to the exact trusted frontend origin(s). Do not use wildcard origins with credentials.

## Run locally

In one terminal:

```powershell
cd backend
python -m pip install -r requirements.txt
python -m uvicorn main:app --reload --host 127.0.0.1 --port 5000
```

In another terminal:

```powershell
cd frontend
python -m http.server 5500 --bind 127.0.0.1
```

Open <http://127.0.0.1:5500>.

## Deploy for free on Render

The `render.yaml` Blueprint deploys the frontend and FastAPI backend together as a free web service. The app also needs a reachable MySQL 8-compatible database; Render's free PostgreSQL database and some MySQL-compatible services do not support this project's schema collations.

1. Push this project to a GitHub repository.
2. Create a MySQL 8-compatible database that supports `utf8mb4_0900_as_ci`, and allow connections from Render. Oracle MySQL HeatWave Always Free is one possible no-cost option; availability and account requirements vary.
3. In Render, choose **New → Blueprint**, connect the GitHub repository, and deploy the `render.yaml` Blueprint.
4. In the Render service's environment settings, provide `DB_HOST`, `DB_USER`, `DB_PASSWORD`, `DB_NAME`, and `DB_PORT` from the database provider. Ensure the database and application user have the permissions needed to create tables and indexes. Keep credentials in Render's environment settings, never in the repository.
5. Redeploy after setting the database variables. Render shows the public HTTPS URL when the service is live.

The free web service sleeps after inactivity and can take about a minute to wake. The hotspot map is unavailable unless `US_Accidents_Last_3_Years.csv` is present; that dataset is intentionally excluded from Git because of its size.

## Authentication

- Register an account from the sign-in screen; passwords must be at least 12 characters.
- Passwords are stored as Argon2id hashes. Session IDs are random opaque tokens; only SHA-256 token hashes are stored in MySQL.
- The browser receives the session in an HttpOnly, SameSite=Lax cookie. Non-remembered sessions expire after 12 hours; remembered sessions expire after 30 days.
- Login attempts are limited to five per IP/account identifier in a 15-minute window.
- Each account has a database-managed `role` (`user` by default, or `admin`). Registration never accepts a role. To grant administrator access, run a trusted SQL update while connected as a database administrator, for example:

  ```sql
  UPDATE users SET role = 'admin' WHERE email = 'admin@example.com';
  ```

- Regular accounts can view and delete only their own prediction history. Admins can view and delete all prediction rows, including unowned legacy rows. History is ordered newest-first and its `#1`, `#2`, ... display numbers are recalculated after filtering or deletion; actions always use the actual database ID. The History page defaults to all records and can optionally be limited.
- Emergency records remain scoped to the signed-in user. Public health and model-metadata endpoints remain unauthenticated.
- Password reset email delivery is not configured. The sign-in screen directs users to their administrator instead of pretending to send a reset email.

`backend/schema.sql` documents the complete fresh-install MySQL schema. The application applies these table definitions and the existing-database role and ownership migrations automatically; existing users receive the `user` role.

## Dataset and repository size

The accident CSV is excluded because it exceeds GitHub's per-file limit. Add `US_Accidents_Last_3_Years.csv` locally to enable the hotspot endpoint. Virtual environments and generated model outputs are excluded as well.
