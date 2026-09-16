# Quizbanks - User Guide
Quizbanks is a classroom quiz data managing tool used by teachers to allow for better storing and manipulation of their quiz data. This application also can be used by the students to retrieve quizzes and study or learn new material.

## Table of contents
1. Set-up/Installation
2. Data Handling
3. Data Uploading
4. API Documentation
5. Rate Limiting
***

## Set-up/Installation

### Requirements
* Node.js 14 or newer
* Modern web browser
* Internet connection

### Installation/set-up
In your terminal, put this code in if running locally:

```
npm install
node db/init-db.js
node db/migrate-all.js
node app
```
***

## Data Handling

### Database
The application uses SQLite as the database, with Sequelize as the ORM (Object-Relational Mapping) tool. The database file is located at [`db/database.sqlite`]. Sequelize provides a simple way to define models and relationships, making it easy to interact with the database.

#### Database Models

The database consists of the following models:

- **Course**: Represents a course, which contains multiple sections.
- **Section**: Represents a section within a course, which contains multiple units.
- **Unit**: Represents a unit within a section, which contains multiple tasks.
- **Task**: Represents a task within a unit, which contains multiple questions.
- **Question**: Represents a question within a task.
***

### Data Relationship

- A `Course` has many `Sections`.
- A `Section` belongs to a `Course` and has many `Units`.
- A `Unit` belongs to a `Section` and has many `Tasks`.
- A `Task` belongs to a `Unit` and has many `Questions`.
- A `Question` belongs to a `Task`.
***

### Seeding System

The seeding system is designed to populate the database with initial data for courses, sections, units, tasks, and questions. This allows for easier testing and development of the API.

#### Seeding Process

1. **Define Seed Data**: The seed data is defined in a JSON file located at `quizsources/courses.json`. This file contains the hierarchy of courses, sections, units, tasks, and questions.

3. **Example Seed Data**: Below is an example structure of the `courses.json` file:
   ```json
   {
     "courses": [
       {
   
         "id": 1,
         "name": "Course 1",
         "sections": [
           {
   
             "id": 1,
             "name": "Section 1",
             "units": [
               {
   
                 "id": 1,
                 "name": "Unit 1",
                 "tasks": [
                   {
                     "id": 1,
                     "name": "Task 1",
                     "questions": [
                       {
                         "id": 1,
                         "ai": false,
                         "prompt": "What is 2 + 2?",
                         "correctAnswer": "4",
                         "correctIndex": 0,
                         "answers": ["4", "3", "5", "6"]
                       }
                     ]
                   }
                 ]
               }
             ]
           }
         ]
       }
     ]
   }
   ```

4. **Output**: After running the seeder, you should see the following message:
   ```
   ✅ Database seeded successfully!
   ```
***

## Bulk Upload

Courses and Sections must be created manually.
Units can be uploaded in bulk from an excel spreadsheet.

**Example**

<img width="1691" height="160" alt="image" src="https://github.com/user-attachments/assets/6a2ee0df-6af6-4293-a01e-cb8e2ee2f82c" />

⚠️ Warning: Unit and task names are case-sensitive.

Each question can have a maximum of 4 possible answers.

Correct answer(s) can be represented by a letter (A–D), number (1–4), or Excel row label (E–H).
For multiple-answer questions, correct answers are combined into a single string (e.g., AB3H).

If no answers are provided, the question is treated as open-ended by default.

***