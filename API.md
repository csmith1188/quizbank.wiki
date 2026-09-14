# Quizbank API Documentation

Source: https://github.com/csmith1188/quizbank/wiki/API

## API Documentation

All resource paths must start with:

```text
/api/resource/course/
```

The root of the resource path uses a unique course ID (`uid`), while nested resources use index-based identifiers.

General resource path:

```text
/api/resource/course/:courseUid/section/:sectionIdx/unit/:unitIdx/task/:taskIdx
```

## Endpoints

### Get Course Details

```http
GET /api/resource/course/uid
```

### Pick Random Questions from a Course

```http
GET /api/resource/course/uid/?pick=amount
```

### List Sections in a Course

```http
GET /api/resource/course/uid/section
```

### Get Section Details

```http
GET /api/resource/course/uid/section/idx
```

### Pick Random Questions from a Section

```http
GET /api/resource/course/uid/section/idx/?pick=:amount
```

### List Units in a Section

```http
GET /api/resource/course/uid/section/idx/unit
```

### Get Unit Details

```http
GET /api/resource/course/uid/section/idx/unit/idx
```

### Multiple Units

Multiple units can be combined by separating their IDs with `+` signs:

```http
GET /api/resource/course/uid/section/idx/unit/idx+idx+idx
```

### Pick Random Questions from a Unit

```http
GET /api/resource/course/uid/section/idx/unit/idx/?pick=:amount
```

### Pick Random Questions from Multiple Units

```http
GET /api/resource/course/uid/section/idx/unit/idx+idx+idx/?pick=:number
```

### List Tasks in a Unit

```http
GET /api/resource/course/uid/section/idx/unit/idx/task
```

### Get Task Details

```http
GET /api/resource/course/uid/section/idx/unit/idx/task/idx
```

### Multiple Tasks

Multiple tasks can be combined by separating their IDs with `+` signs:

```http
GET /api/resource/course/uid/section/idx/unit/idx/task/idx+idx+idx
```

### Pick Random Questions from a Task

```http
GET /api/resource/course/uid/section/idx/unit/idx/task/idx/?pick=amount
```

### Pick Random Questions from Multiple Tasks

```http
GET /api/resource/course/uid/section/idx/unit/idx/task/idx+idx/?pick=amount
```

## Examples

### Get all sections in course 1

```http
GET /api/resource/course/1/section
```

### Get all units in section 2 of course 1

```http
GET /api/resource/course/1/section/2/unit
```

### Pick 10 random questions from unit 1 in section 2 of course 1

```http
GET /api/resource/course/1/section/2/unit/1/?pick=10
```

### Pick 5 random questions from units 1 and 2

```http
GET /api/resource/course/1/section/2/unit/1+2/?pick=5
```

### Pick questions by type

```http
GET /api/resource/course/1/section/2/unit/1+2/?pick=5&type=multiple-choice
```

### Get tasks 2 and 3

```http
GET /api/resource/course/1/section/2/unit/1/task/2+3
```

### Pick 3 random questions from tasks 2 and 3

```http
GET /api/resource/course/1/section/2/unit/1/task/2+3/?pick=3
```

## Response Format

All endpoints return JSON responses.

### List Responses

List endpoints return an array of objects containing `id` and `name` properties:

```json
[
  {
    "id": 1,
    "name": "Section1"
  },
  {
    "id": 2,
    "name": "Section2"
  }
]
```

### Detail Responses

Detail endpoints return the full resource object with all available properties.

## Multiple Resource Responses

When multiple resources are requested using `+`-separated IDs, the API returns a combined response.

### Multiple Units

Example:

```json
{
  "id": "1+2",
  "name": "Combined Units: Unit1, Unit2",
  "units": []
}
```

### Multiple Tasks

Example:

```json
{
  "id": "2+3",
  "name": "Combined Tasks: Task2, Task3",
  "tasks": [],
  "hierarchy": {}
}
```

## Query Parameters

### `pick`

Use `pick` to request a random number of questions.

Example:

```http
GET /api/resource/course/1/section/2/unit/1/?pick=10
```

### `type`

Use `type` to filter questions by question type.

Example:

```http
GET /api/resource/course/1/section/2/unit/1+2/?pick=5&type=multiple-choice
```

## Rate Limiting

The API uses rate limiting to prevent abuse.

| Setting | Value |
|---|---|
| Limit | 100 requests per minute |
| Window | 1 minute |
| Scope | Per IP address |
| Headers | Rate-limit information is included in response headers |

## Resource Hierarchy

The API follows this hierarchy:

```text
Course
└── Section
    └── Unit
        └── Task
            └── Questions
```

Course IDs use the course's unique ID. Section, unit, and task IDs are index-based.

## Quick Reference

| Resource | Endpoint |
|---|---|
| Course | `/api/resource/course/:uid` |
| Course questions | `/api/resource/course/:uid/?pick=:amount` |
| Sections | `/api/resource/course/:uid/section` |
| Section | `/api/resource/course/:uid/section/:idx` |
| Section questions | `/api/resource/course/:uid/section/:idx/?pick=:amount` |
| Units | `/api/resource/course/:uid/section/:idx/unit` |
| Unit | `/api/resource/course/:uid/section/:idx/unit/:idx` |
| Unit questions | `/api/resource/course/:uid/section/:idx/unit/:idx/?pick=:amount` |
| Tasks | `/api/resource/course/:uid/section/:idx/unit/:idx/task` |
| Task | `/api/resource/course/:uid/section/:idx/unit/:idx/task/:idx` |
| Task questions | `/api/resource/course/:uid/section/:idx/unit/:idx/task/:idx/?pick=:amount` |

## Notes

- All API responses are JSON.
- Multiple units or tasks can be combined with `+`.
- Random question selection is controlled with the `pick` query parameter.
- Question types can be filtered using the `type` query parameter.
- The API is rate-limited to 100 requests per minute per IP address.

---

*Documentation based on the Quizbank API wiki page, accessed September 14, 2026.*
