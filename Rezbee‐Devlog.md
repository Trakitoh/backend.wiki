## Sept 10, 2025

Setup SQLAlchemy & implemented `ping` API route
- Resources used:
  - [FastAPI Clean Architecure codebase](https://github.com/jujumilk3/fastapi-clean-architecture)
  - [FastAPI async SQLAlchemy codebase](https://github.com/seapagan/fastapi_async_sqlalchemy2_example)
  - See [python notes](https://github.com/Trakitoh/documentation/blob/main/notes/python.md) for rest of the resources used
- Workflow
  - `.\.venv\Scripts\Activate.ps1`
  - `fastapi dev app/main.py`
  - Visit `http://127.0.0.1:8000/docs`
  - Created `ping` via POST endpoint & retried via GET endpoint

Misc
- Need to setup postgreSQL
- Need to setup env variable configuration/loading

## Sept 5, 2025

Setup FastAPI project
- Create virtual environment: `python -m venv .venv`
- Activate environment (windows): `.\.venv\Scripts\Activate.ps1`
- Install fastAPI: `pip install fastapi[all]`
- Extract installed packages to `requirements.txt`: `pip freeze > requirements.txt`

Misc
- Used https://www.toptal.com/developers/gitignore/ for creating `.gitignore` file
- Ran into `OSError` when upgrading pip (`python.exe -m pip install --upgrade pip`)
  - Then ran into error where it upgraded to pip version 22 instead of 25
  - running pip upgrade again solved it
- Used [PostgreSQL tutorial](https://neon.com/postgresql/postgresql-getting-started/install-postgresql) for setting up SQL on windows (not docker)