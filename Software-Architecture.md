
## Architecture Overview

Exam Scheduler follows a modular and layered architecture that separates the graphical user interface, data management, and scheduling logic.

## Package Structure

The source code is organized into seven main packages under `com.examscheduler`.

| Package | Responsibility |
| --- | --- |
| `model` | Core entities such as students, courses, classrooms, and exams. |
| `data` | CSV file reading, data import, validation, and storage. |
| `constraint` | Hard constraint checking and schedule validation. |
| `scheduling` | Exam period configuration and scheduling algorithms. |
| `allocation` | Classroom availability and student allocation. |
| `query` | Schedule filtering by student, course, classroom, or day. |
| `gui` | User interface, controllers, and feedback messages. |

## Technologies and Tools

| Technology | Version | Purpose |
| --- | --- | --- |
| Java | 21 | Application development |
| JavaFX | 21.0.2 | Graphical user interface |
| FXML & CSS | - | Interface layout and styling |
| Maven | - | Build and dependency management |
| JUnit | 5.10.2 | Unit testing |
| Apache PDFBox | 3.0.8 | Embedded PDF user manual |
| Git & GitHub | - | Version control and collaboration |

## System Workflow

1. Import and validate CSV input files.
2. Configure the exam period.
3. Generate the exam schedule.
4. Allocate classrooms and students.
5. Validate all hard constraints.
6. Display and filter the schedule.

## Data Management

Imported data and generated schedules are stored in memory. The application does not require an external database or an internet connection during operation.

The original input files are not modified.

---

[Back to Home](Home)
