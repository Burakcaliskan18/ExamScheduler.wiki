
## Algorithm Overview

Exam Scheduler uses a hybrid scheduling approach combining Greedy, Randomized Greedy, and Backtracking algorithms.

Courses are prioritized based on:

- Number of conflicts with other courses.
- Number of registered students.
- Exam duration.

The most constrained courses are scheduled first.

## Scheduling Stages

| Stage | Description |
| --- | --- |
| Feasibility Check | Checks whether the input data and configuration satisfy necessary scheduling conditions. |
| Greedy | Assigns each exam to the first valid time and classroom combination. |
| Randomized Greedy | Tries up to 32 shuffled course orders within one second if Greedy fails. |
| Backtracking | Explores alternative placements by undoing previous assignments, with a default timeout of 25 seconds. |

## Hard Constraints

Every successful schedule must satisfy the following rules:

- A student cannot attend overlapping exams.
- A student cannot attend exams in consecutive slots on the same day.
- A student can attend a maximum of two exams per day.
- A classroom cannot be assigned to overlapping exams.
- Classroom capacities cannot be exceeded.
- Multi-slot exams must occupy consecutive slots within the same day.
- Each course with registered students must be scheduled exactly once.
- All registered students must receive a classroom assignment.

## Exam Duration

The number of required slots is calculated as:

`Required Slots = ceil(Exam Duration / Slot Duration)`

For example, a 90-minute exam requires two slots when the slot duration is 60 minutes.

## Classroom Allocation

An exam may use multiple classrooms when a single classroom does not have sufficient capacity.

All assigned classrooms are reserved for the entire exam block, and each student remains in the same classroom throughout the exam.

## Final Validation

The generated schedule is checked by `ScheduleValidator` before being reported as successful.

If no valid schedule is found or the search times out, the application reports the result without relaxing any hard constraint.

---

[Back to Home](Home)
