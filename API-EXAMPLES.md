# API examples

Base URL: `http://localhost:3000`

## Create internship (POST `/api/internships`)

Request JSON:

```json
{
  "title": "Python Developer Intern",
  "company": "Example Innovations",
  "location": "Chennai, India",
  "mode": "On-site",
  "description": "Work with the development team on Python applications.",
  "skills": ["Python", "Git"],
  "application_url": "https://example.com/apply"
}
```

## List with pagination

`GET /api/internships?page=1&limit=5`

## Update

`PUT /api/internships/1`

```json
{
  "description": "Updated internship description."
}
```

## Delete

`DELETE /api/internships/1`
