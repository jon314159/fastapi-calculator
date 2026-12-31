# FastAPI Calculator

In this [course project](docs/00-course-overview.md), I worked with a Python REST API and a browser dashboard that share one calculation history. FastAPI handles the requests, Pydantic checks the inputs and SQLAlchemy saves the results in PostgreSQL.

The example below follows a division calculation from **10** to **8**. You can check that the result changes while the record ID stays the same. To follow the code without starting the app, see the [request handlers](app/main.py), [input rules](app/schemas/calculation.py) and [tests for creating and editing calculations](tests/e2e/test_fastapi_calculator.py).

## Run with Docker Compose

Start Docker, then clone the repository and launch the app. The Git option preserves Linux line endings in the [database setup script](init-db.sh) on Windows.

```sh
git clone -c core.autocrlf=false https://github.com/jon314159/fastapi-calculator.git
cd fastapi-calculator
docker compose up --build
```

Compose starts PostgreSQL 17, runs the Alembic migrations, then starts FastAPI. When [the database check](http://localhost:8000/health/db) returns `{"status":"ok","db":"connected"}`, the app is ready.

1. [Register a local account](http://localhost:8000/register) and sign in.
2. Choose **Division**, enter `120, 3, 4`, and select **Calculate**. The calculator divides from left to right, so `(120 / 3) / 4` gives **10**.
3. Select **Edit** on that row, change the inputs to `120, 3, 5`, and select **Save Changes**. The same record now shows **8**.

## Try the API

Open [Swagger UI](http://localhost:8000/docs), select **Authorize**, and sign in with the same username and password. Run `GET /calculations` to find the record you just edited. The API lists your newest calculations first and accepts `limit` and `offset` for pagination.

To save another calculation, expand `POST /calculations`, select **Try it out**, and execute this request body.

```json
{
  "type": "division",
  "inputs": [120, 3, 4]
}
```

The API returns `201 Created` with a new `id` and a `result` of `10.0`. Refresh the dashboard to see both entries.

### Check an update against the dashboard

Copy the new `id` into the `calc_id` field for `PUT /calculations/{calc_id}`. Send only the revised inputs.

```json
{
  "inputs": [120, 3, 5]
}
```

The response should keep the same `id` and return `8.0`. Use `GET /calculations/{calc_id}` to check the saved value, then refresh the dashboard. Both division entries should now show 8. An edit should leave the number of rows unchanged.

For a validation check, repeat the original **POST** with `[120, 0]` as the division inputs. Expect `422` and no new row. The [schema tests](tests/integration/test_calculation_schema.py) cover zero divisors and invalid numbers.

### API reference

| Task | Endpoint |
| --- | --- |
| Register or sign in with JSON | `POST /auth/register`, `POST /auth/login` |
| Sign in with an OAuth2 form | `POST /auth/token` |
| Refresh tokens or check your account | `POST /auth/refresh`, `GET /auth/me` |
| Create or list calculations | `POST /calculations`, `GET /calculations` |
| Read, edit inputs, or delete a record | `GET`, `PUT`, `DELETE` on `/calculations/{calc_id}` |
| Check the app or database | `GET /health`, `GET /health/db` |

For other clients, send `Authorization: Bearer <access-token>` on calculation requests and `GET /auth/me`. [ReDoc](http://localhost:8000/redoc) lists the request and response fields.

When you finish the walkthrough, stop the services with `docker compose down`. The database volume keeps your history between runs. Adding `-v` deletes the volumes and their data.

## How a calculation gets saved

- [Pydantic validation](app/schemas/calculation.py) checks for at least two finite numbers and rejects zero divisors for division and modulus.
- [The FastAPI routes](app/main.py) take the user ID from the [authenticated account](app/auth/dependencies.py). Looking up another user's calculation by ID returns `404`.
- [The SQLAlchemy models](app/models/calculation.py) implement addition, subtraction, multiplication, division, and modulus. Each operation has its own `get_result()` method. Editing the inputs runs that method again and updates the existing row.

## Develop and test locally

Use Python 3.13 to match [CI](.github/workflows/test.yml). From the repository root, run `python -m venv .venv`. Activate it with `source .venv/bin/activate` on macOS or Linux, or `.\.venv\Scripts\Activate.ps1` in PowerShell.

```sh
python -m pip install -r requirements-dev.txt
python -m pytest tests/unit tests/integration --run-slow
python -m playwright install chromium
python -m pytest tests/e2e --e2e
```

The [test fixtures](tests/conftest.py) use in-memory SQLite by default and start a separate server for end-to-end tests. To test with PostgreSQL, set `TEST_DATABASE_URL` to a **disposable test database**. The fixtures drop and recreate application tables.

<details>
<summary>Run FastAPI on your host with PostgreSQL in Docker</summary>

Stop the full stack first so port 8000 is free. Run `docker compose up -d db` and wait for `docker compose ps` to show a healthy database.

Create a local `.env` file in the repository root. Replace both placeholders with different random values. Run `python -c "import secrets; print(secrets.token_urlsafe(32))"` twice to generate them.

```dotenv
DATABASE_URL=postgresql://postgres:postgres@localhost:5432/fastapi_db
JWT_SECRET_KEY=<access-signing-key>
JWT_REFRESH_SECRET_KEY=<refresh-signing-key>
```

```sh
alembic upgrade head
uvicorn app.main:app --reload --port 8000
```

Run `alembic check` to compare the models with the migrated schema. The [migrations](migrations/versions/) track database changes.

</details>

<details>
<summary>Local credentials and container builds</summary>

The [Compose file](docker-compose.yml) includes development credentials. Sign in to [pgAdmin](http://localhost:5050) with `admin@example.com` and password `admin`. Use `db` as the PostgreSQL host inside pgAdmin.

The app hashes passwords with bcrypt and signs access and refresh tokens with separate keys. Keep `.env` out of Git. The browser stores tokens in local storage. Before a public deployment, replace the bundled credentials and signing keys, configure `CORS_ORIGINS` for your frontend, and review browser token storage.

The [GitHub Actions workflow](.github/workflows/test.yml) runs a dependency audit, checks migrations, runs pytest against PostgreSQL and scans the container with Trivy. A successful run on a push to `main` publishes the image as `jonathancapalbo1/finalproject` with `latest` and commit SHA tags. Check the [workflow history](https://github.com/jon314159/fastapi-calculator/actions/workflows/test.yml) for the last successful publication before choosing a tag.

To run that image on its own, set `DATABASE_URL` to a PostgreSQL address the container can reach and supply both JWT keys in a local `.env` file. The [container](Dockerfile) runs migrations before starting Uvicorn.

```sh
docker run --rm -p 8000:8000 --env-file .env jonathancapalbo1/finalproject:latest
```

</details>
