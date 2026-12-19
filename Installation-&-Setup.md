
## System Requirements

| Component | Requirement |
| --- | --- |
| Operating System | Windows 10 or later (64-bit) |
| Java Runtime | Included in the installer |
| Additional Software | Not required |
| Internet Connection | Not required after installation |
| Database Server | Not required |

## Windows Installation

The application is available as a standalone Windows installer.

1. Download [ExamScheduler v1.1.0](https://github.com/Burakcaliskan18/ExamScheduler/releases/tag/v1.1.0).
2. Double-click `ExamScheduler-Setup-1.1.0.exe`.
3. Follow the installation wizard.
4. Complete the installation.
5. Launch Exam Scheduler from the Windows Start menu or the optional desktop shortcut.

The installer includes the application, documentation, required dependencies, and Java runtime.

### Windows SmartScreen

Since the installer is not digitally signed, Windows may display a security warning. Verify the download source before proceeding.

## Building from Source

For developers, JDK 21 or newer and Maven are required.

Clone the repository:

```bash
git clone https://github.com/Burakcaliskan18/ExamScheduler.git
cd ExamScheduler
```

Build the project:

```bash
mvn clean package
```

Run the application:

```bash
mvn javafx:run
```

The Windows installer does not require these steps.

---

[Back to Home](Home)
