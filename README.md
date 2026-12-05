# Library Place Reservation — JavaFX Desktop App

> Part 1 of a three-stage project: **JavaFX desktop app** → [Spring Boot REST API](https://github.com/Ygtcyl/library-place-reservation-api) → [Full-stack React app](https://github.com/Ygtcyl/library-place-reservation-fullstack)

A desktop application for reserving study places (building / floor / room / seat) in a university library. Students, places and reservations are managed through JavaFX forms and stored in PostgreSQL using plain JDBC.

## Features

- **Students:** add, find, update and delete students; a student's reservations are counted and cleaned up before the student is deleted
- **Places:** manage places by building, floor, room and seat number
- **Reservations:** book a place for a student on a given date and duration; update or cancel a reservation
- Separate FXML screens for each entity, opened from a main menu

## Tech Stack

- Java 24, JavaFX 21 (FXML), ControlsFX
- PostgreSQL, JDBC (`PreparedStatement`)
- Maven (wrapper included)

## Project Structure

```
src/main/java/com/sau/lpm/lpm_p1/
├── LpmApplication.java   # JavaFX entry point
├── controller/           # FXML controllers (Main, Student, Place, Reservation)
├── db/                   # JDBC CRUD operations for each table
└── dto/                  # Student, Place, Reservation data classes
src/main/resources/
├── LPM.sql               # Schema + sample data
└── com/sau/lpm/lpm_p1/   # FXML views
```

## Getting Started

1. Create the tables and sample data:
   ```bash
   psql -U postgres -d postgres -f src/main/resources/LPM.sql
   ```
2. Set your database credentials (defaults: `jdbc:postgresql://localhost:5432/postgres`, user `postgres`, password `postgres`):
   ```bash
   export DB_URL=jdbc:postgresql://localhost:5432/postgres
   export DB_USERNAME=postgres
   export DB_PASSWORD=your_password
   ```
3. Run the app:
   ```bash
   ./mvnw clean javafx:run
   ```

## Database Schema

| Table | Columns |
|---|---|
| `student` | `id`, `name`, `address` |
| `place` | `id`, `building`, `floor`, `room`, `seat` |
| `reservation` | `student_id` → student, `place_id` → place, `date`, `duration` (PK: student, place, date) |

Developed as a course project at Sakarya University.
