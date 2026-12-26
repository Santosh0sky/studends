# Student Management REST API

A **Node.js + Express 5 + Sequelize ORM + MySQL** REST API for managing student records, featuring input validation, duplicate-email conflict handling (`409 Conflict`), database initialization scripts, and graceful shutdown (`SIGINT`/`SIGTERM`).

---

## Tech Stack
- **Backend:** Node.js, Express 5, CORS, dotenv
- **Database:** MySQL (`mysql2`), Sequelize ORM

---

## API Endpoints (`/students`)

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `POST` | `/students` | Create a new student (`name`, `email`, `age`) |
| `GET` | `/students` | Fetch all students |
| `GET` | `/students/:id` | Fetch a student by ID |

---

## Running Locally

```bash
npm install
# Create a .env file with your MySQL credentials (DB_HOST, DB_USER, DB_PASSWORD, DB_NAME, PORT)
npm start
```

You can also run automated CRUD verification via:
```bash
npm run operations
```
