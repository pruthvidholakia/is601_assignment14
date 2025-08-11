# Module 14 – Calculations App (BREAD + Frontend + Tests + CI/CD)

A FastAPI application that implements full **BREAD** (Browse, Read, Edit, Add, Delete) functionality for user-scoped calculations, with a simple HTML frontend, automated tests, coverage, and optional Docker/CI.

---

## Objective
Implement BREAD endpoints for **Calculations**, integrate a minimal frontend to exercise them, and provide automated tests (unit, integration, and end-to-end) plus a CI/CD workflow and container image.

---

## My DockerHub Image
[Visit the DockerHub Page](https://hub.docker.com/r/pruthvidholkia/601_module14)


---


## Frontend Pages


### / – landing
![Github action](/static/image/index_page.png)


### /register – new account
![Github action](/static/image/registration_page.png)


### /dashboard 
![Github action](/static/image/dashboard_page.png)


### create calculation
![Github action](/static/image/create_calculation.png)


### /edit_calculation
![Github action](/static/image/Edit_page.png)


### /view
![Github action](/static/image/view_page.png)


### delete_calculation
![Github action](/static/image/del_calc_1.png)
![Github action](/static/image/del_calc_2.png)


---


## Running Tests Locally
```bash
git clone https://github.com/pruthvidholakia/is601_assignment14
cd is601_assignment14
python -m venv venv
source venv/bin/activate             
pip install -r requirements.txt

```


---


## Install Dependencies

```bash
pip install -r requirements.txt
```


## Run All Tests

```bash
pytest
```

## Build Docker Image

```bash
docker build -t <image-name> .
```

---


## Run Docker Container
```bash
docker run -it --rm <image-name>
```


---


## challanges 

Schema vs payload mismatch: API expected inputs as a list and type as a constrained string; early tests sent dicts/short names → fixed by aligning payloads and adding validations.

UUID handling: Calculation.user_id is a UUID; using an int in tests triggered SQLAlchemy .hex errors → switched to a constant UUID for the fake user.

SQLite in-memory pitfalls: Tables “disappeared” across requests because each connection had its own memory DB → used a shared in-memory engine with StaticPool.

Auth in tests without JWT/Redis: Protected routes required a user; solved by overriding FastAPI dependencies to inject a fake authenticated user and in-memory DB session.

Coverage gaps in wiring code: app/main.py was under-covered; added a thin e2e test that hits real routes (create/list/read/update/delete) to raise overall coverage.

Frontend validation & UX: Ensuring type/operand checks and reflecting errors cleanly on the dashboard/edit pages required small JS tweaks and consistent API responses.
