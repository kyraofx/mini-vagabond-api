# Vagabond API

A REST API for managing Vagabond character information from the board game Root, built with Python, FastAPI, and Pydantic.

*Part of [Workshop](https://github.com/kyraofx/workshop) — a collection of hands-on technical learning projects.*

**Category:** APIs & Integrations  
**Learning Focus:** REST API Development  
**Created:** November 2026  
**Status:** Completed  
**Availability:** Local Only

## Overview

Vagabond API was created to explore REST API development, HTTP methods, data validation, and backend application logic using FastAPI.

Clients can retrieve character information, search by name, create custom characters, update existing records, and delete characters through standard HTTP requests.

## Features

- Information on 12 Vagabond characters
- Character search and filtering
- Full CRUD operations
- Path and query parameters
- Pydantic runtime data validation
- Duplicate ID prevention
- HTTP status codes and error handling
- Interactive API documentation

## Technologies

- Python
- FastAPI
- Pydantic
- Uvicorn
- HTTP and JSON
- Swagger UI
- Postman

## How It Works

1. A client sends an HTTP request to an API endpoint.
2. FastAPI routes the request to the corresponding Python function.
3. Pydantic validates incoming data when required.
4. The application retrieves or modifies character information.
5. FastAPI returns a JSON response with an appropriate HTTP status code.

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/characters` | Retrieve all characters |
| GET | `/characters/{character_id}` | Retrieve a specific character |
| GET | `/characters?name=tinker` | Search characters by name |
| POST | `/characters` | Create a character |
| PUT | `/characters/{character_id}` | Replace a character |
| PATCH | `/characters/{character_id}` | Partially update a character |
| DELETE | `/characters/{character_id}` | Delete a character |

## Example Response

```json
{
    "id": 8,
    "name": "Harrier",
    "ability": "Glide",
    "description": "Travels directly to any clearing by exhausting a torch."
}
```

## How to Run

Clone the repository:

```bash
git clone https://github.com/kyraofx/mini-vagabond-api.git
cd mini-vagabond-api
```

Create and activate a virtual environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run the application:

```bash
uvicorn main:app --reload
```

### Local Endpoints

- [API — All Characters](http://127.0.0.1:8000/characters)
- [Swagger UI — Interactive API Documentation](http://127.0.0.1:8000/docs)

## Testing & Results

The API was manually tested using Swagger UI and Postman, covering character retrieval, search, CRUD operations, duplicate ID prevention, and invalid request handling.

This is an unofficial fan project and is not affiliated with Leder Games.

---

### About Workshop

Workshop is my personal collection of small technical projects created to explore technologies through hands-on learning and experimentation.

Projects are intentionally limited in scope. They may be deployed, run locally, remain experimental, or be unfinished. They are not intended for production use or active maintenance.
