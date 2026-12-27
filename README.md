# Expense Tracker API

Multi-user RESTful Expense Tracker backend built with FastAPI, SQLAlchemy, and PostgreSQL (Neon), featuring Argon2 password hashing, JWT authentication, and SQL category aggregations.

## Tech Stack
- Python 3.13, FastAPI, Pydantic v2
- PostgreSQL (Neon), SQLAlchemy ORM, psycopg v3
- JWT (`PyJWT`), Argon2 (`pwdlib`)

## Features
- User registration (`POST /signup`), OAuth2 login (`POST /login`), and profile check (`GET /me`)
- Protected CRUD endpoints for expenses (`POST`, `GET`, `PUT`, `DELETE`) scoped strictly per authenticated user
- Case-insensitive category filtering (`GET /expenses?category=food`)
- Monthly category aggregation (`GET /expenses/summary?month=2026-12`)

## Run Locally
1. Create and activate a virtual environment:
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate