
## Testing Overview

Exam Scheduler was evaluated through automated and manual testing to verify its functional and non-functional requirements.

## Automated Testing

Unit tests were implemented using JUnit 5 and executed on December 18, 2026.

To run the tests:

```bash
mvn clean test
```

### Test Results

| Parameter | Result |
| --- | --- |
| Total Tests | 220 |
| Passed | 220 |
| Failed | 0 |
| Errors | 0 |
| Skipped | 0 |
| Total Maven Run Time | 5.324 seconds |
| Build Status | SUCCESS |

### Test Coverage

- Data import and input validation
- Scheduling constraints
- Classroom and student allocation
- Schedule generation
- Schedule querying

## Manual Testing

Manual testing was performed to evaluate the graphical user interface, input validation, schedule generation, filtering, error handling, and built-in user manual.

Input file integrity was verified by comparing SHA-256 hash values before and after schedule generation. No changes were detected.


## Windows Compatibility

| Test | Result |
| --- | --- |
| Windows 11 (64-bit) compatibility | Passed |
| Installer functionality | Passed |
| Application launch | Passed |
| Bundled Java runtime verification | Passed |
| Documentation installation | Passed |

The application was successfully installed and launched on Windows 11 using the v1.1.0 setup file.

## Current Limitations

- Generated schedules are stored in memory and cannot be saved for later use.
- The backtracking algorithm has a default time limit of 25 seconds.
- A valid schedule may not be found within the available search time.

Detailed test cases and supporting evidence are provided in the Final Report.

---

[Back to Home](Home)
