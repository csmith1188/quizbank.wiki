## API Documentation

**All resource paths must start with ```/api/resource/course/```**

**The root of the resource path uses a unique ID (uid), while all nested resources use index-based identifiers. ```/api/resource/course/:courseUid/section/:sectionIdx/unit/:unitIdx/task/:taskIdx```**

### Get Course Details
```
GET /api/resource/course/uid
```

### Pick Random Questions from a Course
```
GET /api/resource/course/uid/?pick=:amount
```

### List Sections in a Course
```
GET /api/resource/course/uid/section
```

### Get Section Details
```
GET /api/resource/course/uid/section/idx
```

### Pick Random Questions from a Section
```
GET /api/resource/course/uid/section/idx/?pick=:amount
```

### List Units in a Section
```
GET /api/resource/course/uid/section/idx/unit
```

### Get Unit Details
```
GET /api/resource/course/uid/section/idx/unit/idx
```

**Multiple Units:** You can combine multiple units by separating their IDs with `+` signs:
```
GET /api/resource/course/uid/section/idx/unit/idx+idx+idx
```

### Pick Random Questions from a Unit
```
GET /api/resource/course/uid/section/idx/unit/idx/?pick=:amount
```

**Multiple Units:** You can pick questions from multiple units by separating their IDs with `+` signs:
```
GET /api/resource/course/uid/section/idx/unit/idx+idx+idx/?pick=:number
```

### List Tasks in a Unit
```
GET /api/resource/course/uid/section/idx/unit/idx/task
```

### Get Task Details
```
GET /api/resource/course/uid/section/idx/unit/idx/task/idx
```

**Multiple Tasks:** You can combine multiple tasks by separating their IDs with `+` signs:
```
GET /api/resource/course/uid/section/idx/unit/idx/task/idx+idx+idx
```

### Pick Random Questions from a Task
```
GET /api/resource/course/uid/section/idx/unit/idx/task/idx/?pick=amount
```

**Multiple Tasks:** You can pick questions from multiple tasks by separating their IDs with `+` signs:
```
GET /api/resource/course/uid/section/idx/unit/idx/task/idx+idx/?pick=amount
```

### Example Usage

1. Get all sections in course 1:
```
GET /api/resource/course/1/section
```

2. Get all units in section 2 of course 1:
```
GET /api/resource/course/1/section/2/unit
```

3. Pick 10 random questions from unit 1 in section 2 of course 1:
```
GET /api/resource/course/1/section/2/unit/1/?pick=10
```

4. Pick 5 random questions from units 1 and 2 in section 2 of course 1:
```
GET /api/resource/course/1/section/2/unit/1+2/?pick=5
```

5. Pick 10 random multiple choice questions from units 1, 2, and 3 of section 4 of course 1:
```
GET /api/resource/course/1/section/2/unit/1+2/?pick=5&type=multiple-choice
```

6. Get details for tasks 2 and 3 in unit 1, section 2, course 1:
```
GET /api/resource/course/1/section/2/unit/1/task/2+3
```

7. Pick 3 random questions from tasks 2 and 3 in unit 1, section 2, course 1:
```
GET /api/resource/course/1/section/2/unit/1/task/2+3/?pick=3
```

### Response Format

All endpoints return JSON responses. For list endpoints (without an ID at the end), the response includes an array of objects with `id` and `name` properties.

Example response for `/course/1/section`:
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

For detail endpoints (with an ID at the end), the response includes the full object with all its properties.
***

### Multiple Resource Responses

When requesting multiple resources (using `+` separated IDs), the API returns a combined response:

**Multiple Units:**
```json
{
    "id": "1+2",
    "name": "Combined Units: Unit1, Unit2",
    "units": [...]
}
```

**Multiple Tasks:**
```json
{
    "id": "2+3",
    "name": "Combined Tasks: Task2, Task3",
    "tasks": [...],
    "hierarchy": {...}
}
```
***

## Rate Limiting

The API includes rate limiting to prevent abuse:
- **Limit:** 100 requests per minute per IP address
- **Window:** 1 minute
- **Headers:** Rate limit information is included in response headers 