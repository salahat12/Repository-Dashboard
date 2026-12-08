# Repository Dashboard

A team project from my backend training at Asal Technologies: a web dashboard that shows information about a GitHub repository and its pull requests, using the GitHub API.

## What it does
- Fetches repository details and the most recent pull requests from the GitHub REST API (`httpx`).
- Stores them in a PostgreSQL database.
- Serves a dashboard page (HTML, CSS, JavaScript with charts) that reads the data from the API.

## Endpoints
| Route | Purpose |
|---|---|
| `GET /github` | Fetch repository info from GitHub, save it, return it |
| `GET /github/pull-requests` | Fetch recent pull requests (up to 30), save them, return them |
| `GET /dashboard` | The dashboard page |

## Structure
- `main.py`: FastAPI app
- `controllers/`: routes
- `services/`: calls to the GitHub API
- `models/`: data models (repository, branch, pull request, commit, contributor)
- `database/`: PostgreSQL connection, storage functions and `schema.sql`
- `templates/`, `static/`: dashboard page, styles and script

## Configuration
Create a `.env` file (it is ignored by git) with:
```
GITHUB_TOKEN=      # optional personal access token, raises the API rate limit
GITHUB_API_URL=https://api.github.com
REPO_OWNER=        # owner of the repository to show
REPO_NAME=         # name of the repository to show
PG_PASSWORD=       # PostgreSQL password
```
The database connection (`database/connection.py`) currently expects PostgreSQL on `localhost:5432`, database `postgres`, user `postgres`.

## Run
```bash
pip install fastapi uvicorn httpx psycopg2-binary python-dotenv jinja2
uvicorn main:app --reload
```
Then open http://localhost:8000/dashboard

There is no `requirements.txt` yet; the package list above is taken from the imports.

## My part
This was built by a small team. My contributions:
- the first version of the front end (HTML, CSS and JavaScript dashboard)
- the database schema (`database/schema.sql`)
- in the first version of the back end: separating issues from pull requests and adding issue summary metrics. The team later reorganised the code into the controller / service / model structure above, and the current version focuses on repository and pull request data.

## Known issues
- `database/schema.sql` defines the `branch`, `pull_request` and `commits` tables twice, so running the whole file on an empty database will fail. It needs de-duplicating.
- No tests and no `requirements.txt`.
- The `.idea` folder is committed by mistake.
