# Internship Board REST API

A beginner-friendly REST API built with Node.js, Express and SQLite. It supports CRUD operations, validation, pagination and fictional seed data.

## Requirements

- Node.js 18 or later (a current LTS release is recommended)
- npm

## Setup

```bash
npm install
npm run seed
npm run dev
```

The API runs at `http://localhost:3000`.

The SQLite database is created automatically at `data/internships.db`. The `data/` folder and database file are generated locally and are intentionally excluded from Git.

## API contract

All responses use JSON. Successful responses include `success: true`. Errors include `success: false` and an `error.message`.

| Method | Endpoint | Description | Success status |
|---|---|---|---|
| GET | `/api/internships?page=1&limit=10` | List internships | 200 |
| GET | `/api/internships/:id` | Get one internship | 200 |
| POST | `/api/internships` | Create internship | 201 |
| PUT | `/api/internships/:id` | Update internship fields | 200 |
| DELETE | `/api/internships/:id` | Delete internship | 200 |

### Internship data model

```json
{
  "title": "Frontend Developer Intern",
  "company": "Bright Future Technologies",
  "location": "Chennai, India",
  "mode": "Hybrid",
  "description": "Help build responsive web interfaces.",
  "skills": ["HTML", "CSS", "JavaScript"],
  "application_url": "https://example.com/apply"
}
```

`mode` must be `Remote`, `On-site`, or `Hybrid`. `application_url` is optional and must be a valid HTTP or HTTPS URL.

### Example list response

```json
{
  "success": true,
  "data": [],
  "pagination": {
    "page": 1,
    "limit": 10,
    "total": 0,
    "totalPages": 0
  }
}
```

### Example validation error

```json
{
  "success": false,
  "error": {
    "message": "Validation failed.",
    "details": ["title is required."]
  }
}
```

## Test with curl

List records:

```bash
curl http://localhost:3000/api/internships
```

Get record 1:

```bash
curl http://localhost:3000/api/internships/1
```

Create a record:

```bash
curl -X POST http://localhost:3000/api/internships \
  -H "Content-Type: application/json" \
  -d '{"title":"UI Developer Intern","company":"Demo Labs","location":"Chennai","mode":"Remote","description":"Build UI components","skills":["HTML","CSS"]}'
```

Update record 1:

```bash
curl -X PUT http://localhost:3000/api/internships/1 \
  -H "Content-Type: application/json" \
  -d '{"mode":"Remote"}'
```

Delete record 1:

```bash
curl -X DELETE http://localhost:3000/api/internships/1
```

## Status codes

- `200` — successful read, update or delete
- `201` — record created
- `400` — invalid input, ID or pagination
- `404` — record or route not found
- `500` — unexpected server error

## GitHub submission

1. Create a public GitHub repository named `internship-api`.
2. Upload this project's files (do not upload `node_modules` or `.env` secrets).
3. Check that `README.md`, `database/schema.sql`, `database/seed.js`, routes and middleware are present.
4. Submit the repository URL as your proof link.

The sample companies and application links are fictional placeholders. Replace them with approved sample data if your task brief supplies a dataset.
