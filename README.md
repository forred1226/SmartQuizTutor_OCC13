# OCC13 — SmartQuizTutor

**FOP Hackathon 2026**  
**Track 1: Student Learning & Education**  
**UN SDG 4: Quality Education**

SmartQuizTutor is a Java 21 quiz-and-tutoring web application for first-year programming students. It provides a browser-based quiz, instant scoring, wrong-answer review, AI explanations, progress analysis and TXT persistence. The original console interface is kept as a secondary entry point.

## START HERE — code for review

Open the **`CODE_TO_REVIEW/`** folder first. It contains the 7 files shown in the demonstration video:

| # | File | What it shows |
|---|---|---|
| 1 | `QuestionBank.java` | plain `Question[]` array + `int questionCount` counter |
| 2 | `User.java` | abstract parent class |
| 3 | `Student.java` | inheritance and overridden methods |
| 4 | `Admin.java` | inheritance and overridden methods |
| 5 | `Main.java` | console entry point and polymorphism |
| 6 | `WebServer.java` | Java HTTP/JSON backend |
| 7 | `app.js` | browser frontend logic |

The **complete 21-class Java source** is in `src/`.  
The **compiled classes** are in `out/`.

## Run the app

### Easiest way

Double-click:

```text
RUN_WEBSITE.bat
```

The browser should open at:

```text
http://127.0.0.1:8765/app.html
```

### Run in Visual Studio Code

1. Open this folder in VS Code.
2. Open `OCC13_SmartQuizTutor.code-workspace` if VS Code asks for a workspace.
3. Open `src/WebServer.java` or use **Run → Run WebServer**.
4. Open `http://127.0.0.1:8765/app.html`.

The `.vscode/` settings already point Java source to `src/` and output to `out/`.

### Recompile manually

```text
COMPILE.bat
```

Or:

```bash
javac -encoding UTF-8 -d out src/*.java
```

## Test access

- Student ID: `T001`
- Full name: `Demo Student`
- Password: none — this coursework build signs in with student ID + name.
- Admin: click **Admin** in the top navigation. No separate admin password.

The AI feature requires an ILMU API key in `config.txt`. A real key is **not** included. Without a key, the app shows a clear configuration error; the demo video shows the working AI flow.

## Package contents

```text
OCC13_T1_SmartQuizTutor/
├── START_HERE.txt                 quick orientation
├── CODE_TO_REVIEW/                the 7 main code files
├── src/                           complete 21-class Java source
├── web/                           HTML/CSS/JavaScript frontend
├── out/                           compiled Java classes
├── config.txt                     AI configuration placeholder
├── questions.txt                  question bank
├── students.txt                   student data
├── results.txt                    quiz result data
├── answer_records.txt             per-question answer data
├── COMPILE.bat                    recompile the Java source
├── RUN_WEBSITE.bat                start the Java web server
├── OPEN_IN_VSCODE.bat             open the project in VS Code
├── OCC13_SmartQuizTutor.code-workspace
├── .vscode/                       VS Code Java settings
├── report/                        final report PDF
├── design/                        UML class diagram
├── screenshots/                   selected app screenshots
└── README.md                      this file
```

## Main features

- Random 10-question quizzes from a 20-question Java bank
- Seven introductory Java topics
- Immediate scoring and wrong-answer review
- Per-question answer records
- Performance analysis by topic
- AI explanations through the ILMU OpenAI-compatible API
- Admin question bank: list, search, add and delete
- TXT persistence and reload after restart
- Responsive browser interface and console fallback

## Technical requirements met

- Java backend with a browser-based GUI
- Plain arrays and integer counters; no Java Collections
- Abstract `User` class with `Student` and `Admin` subclasses overriding methods
- Custom exceptions with correct throw/catch handling
- File I/O using TXT files
- Clear menus, screens and business rules

## Team OCC13

| Name | Matric No. | Role |
|---|---|---|
| LINGCHEN KONG | 25007446 | Team leader / integration and backend |
| ZHONGHAN GUAN | 25007433 | AI integration testing |
| QIHANG ZHANG | 25007438 | Report and system design |
| YONGXUAN YE | 25007490 | Demonstration video and promotional materials |
| SUN XIAOTIAN | 25007496 | Video editing and promotional support |

## Links

- Source repository: https://github.com/forred1226/SmartQuizTutor_OCC13
- Demo video: https://youtu.be/kirb2NLMhBg

## Report

The final report is in `report/OCC13_T1_SmartQuizTutor_Report.pdf`. It follows the official nine-section FOP report structure and includes the UML diagram, screenshots, testing evidence and individual contributions.

Universiti Malaya — WIX1002 Fundamentals of Programming — OCC13
