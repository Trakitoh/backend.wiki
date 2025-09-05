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