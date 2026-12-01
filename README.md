# Student Management Backend

Backend built with Node.js, Express, and MongoDB/Mongoose.

## Folder structure

```text
Student_Management_Backend/
├── db/
│   └── db.connect.js
├── models/
│   └── students.model.js
├── .env.example
├── .gitignore
├── index.js
├── package.json
└── README.md
```

## Setup

1. Install Node.js.
2. Open this folder in VS Code.
3. Run `npm install`.
4. Copy `.env.example` to a new file named `.env`.
5. Replace `your_mongodb_connection_string` with your MongoDB Atlas connection string.
6. Run `npm run dev`.

The server starts at `http://localhost:3000` by default.

## API endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/` | Check whether the server is running |
| GET | `/students` | Get all students |
| POST | `/students` | Add a student |
| PUT | `/students/:id` | Update a student |
| DELETE | `/students/:id` | Delete a student |

### Example POST body

```json
{
  "name": "Ravi",
  "age": 18,
  "gender": "Male",
  "grade": "A",
  "attendance": 80,
  "marks": 85
}
```

Use the MongoDB `_id` returned by the API when updating or deleting a student.

## Notes

- The `.env` file is intentionally not included. Keep your database connection string private.
- The update endpoint uses `PUT` (rather than `POST`) because it updates an existing student.
- The backend needs a MongoDB database connection. It is not a frontend mock API.
