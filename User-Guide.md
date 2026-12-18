
## 1. Import Data

Open **Import Data**, select the CSV files, and click **Import Data**.

| File | Required | Content |
| --- | --- | --- |
| `classrooms.csv` | Yes | Classroom IDs and capacities |
| `attendance.csv` | Yes | Courses and registered students |
| `courses.csv` | No | Course codes and exam durations |
| `students.csv` | No | Student IDs |

If optional files are not provided, course and student information is obtained from the registration file. The default exam duration is 90 minutes.

Sample input files are available in the project repository.

A successful re-import replaces the previous data and clears the existing schedule.

## 2. Configure the Exam Period

Open **Configuration** and specify the exam period settings.

Example configuration for the sample dataset:

| Parameter | Value |
| --- | --- |
| Start Date | 04/01/2027 |
| Number of Days | 10 |
| Slots per Day | 4 |
| Slot Duration | 90 minutes |
| Daily Start Time | 09:00 |

Click **Save Configuration**.

## 3. Generate Schedule

Open **Generate Schedule** and start the scheduling process.

The application generates and validates the schedule without relaxing any hard constraint. If generation fails, an explanatory message is displayed.

## 4. View Schedule

Open **View Schedule** to inspect the generated results.

The schedule can be filtered by:

- Classroom
- Student
- Course
- Day

## 5. Troubleshooting

| Problem | Solution |
| --- | --- |
| Import failed | Check file formats and reported validation errors. |
| Invalid configuration | Enter positive values for days, slots, and slot duration. |
| No valid schedule found | Increase the number of days or available slots. |
| Schedule is unavailable | Generate a new schedule after importing or updating data. |

## 6. Built-in Help

A detailed PDF user manual is available within the application through **Help → User Guide**.

---

[Back to Home](Home)
