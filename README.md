# University-Management-System

A Java Swing-based desktop application that manages every operational aspect of a university — students, professors, attendance, fees, marks, and examination records — backed by a MySQL database.

## Modules

### Admin
- Add / view / manage students and professors
- Record professor and student attendance
- Configure fee structure
- Enter and update marks
- Manage examination details

### Student
- View personal profile
- View attendance records
- View marks per subject
- View fee details
- Change password

### Professor
- View personal profile
- View own attendance
- View assigned students' attendance, marks, and exam details
- Change password

## Tech Stack

- **Language:** Core Java (JDK 8+)
- **UI:** Java Swing (AWT)
- **Database:** MySQL
- **Connector:** JDBC (MySQL Connector/J)

## Project Structure

Each `.java` file is a standalone Swing screen (Login, Splash, AddStudent, AddProfessor, Marks, FeeStructure, etc.). `Main.java` is the entry point and `Project.java` is the central admin dashboard.

```
University-Management-System/
├── Main.java                # Application entry point
├── Splash.java              # Splash screen
├── Login.java               # Authentication
├── Project.java             # Admin dashboard
├── AddStudent.java / AddProfessor.java
├── ProfessorAttendance.java / StudentAttendance.java
├── EnterMarks.java / Marks.java
├── FeeStructure.java
├── ExaminationDetail.java
├── ChangePassword*.java
├── P*Details.java           # Professor-side views
└── Screenshots/             # UI screenshots
```

## Setup

Prerequisites: JDK 8+, MySQL, MySQL Connector/J on classpath.

```bash
git clone https://github.com/WorkRabdeepSinghKharbanda/University-Management-System.git
cd University-Management-System
```

1. Create a MySQL database and tables (schema referenced inside DAO code in each `.java` file — check connection strings).
2. Compile:
   ```bash
   javac -cp ".:mysql-connector-java.jar" *.java
   ```
3. Run:
   ```bash
   java -cp ".:mysql-connector-java.jar" Main
   ```

## Screenshots

| Home | Modules |
|------|---------|
| ![](Screenshots/img1.png) | ![](Screenshots/img2.png) |

See [`Screenshots/`](Screenshots/) for full module walkthroughs (Admin, Student, Professor).

## License

MIT
