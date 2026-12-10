# OCC13 — SmartQuizTutor

**FOP Hackathon 2026 · Track 1: Student Learning & Education**  
**UN SDG 4: Quality Education**

SmartQuizTutor is a Java 21 quiz-and-tutoring web application for first-year programming students. It gives students instant feedback, wrong-answer review, AI explanations and progress tracking in one place.

## Team OCC13

| Name | Matric No. | Role |
|---|---|---|
| LINGCHEN KONG | 25007446 | Team leader / integration and backend |
| ZHONGHAN GUAN | 25007433 | AI integration testing |
| QIHANG ZHANG | 25007438 | Report and system design |
| YONGXUAN YE | 25007490 | Demonstration video and promotional materials |
| SUN XIAOTIAN | 25007496 | Video editing and promotional support |

## Deliverables in this repository

- `OCC13_Final_Package_20261210.zip` — complete runnable package:
  - Java source code
  - compiled `out/` classes
  - web frontend
  - screenshots and test evidence
  - report DOCX/PDF
  - demo data and setup instructions
- `OCC13_Report_Final.pdf` / `.docx` — project report
- `OCC13_UML_Class_Diagram.png` — full 21-class UML diagram
- `OCC13_Team_Profile_Picture.png` — circular team profile image

## How to run

1. Install **Java 21**.
2. Unzip `OCC13_Final_Package_20261210.zip`.
3. Open the `SmartQuizTutor_OCC13_GUI` folder.
4. Run:

```bash
java -cp out Main
```

5. Open:

```text
http://127.0.0.1:8765/app.html
```

The application stores data in `students.txt`, `results.txt`, `answer_records.txt` and `questions.txt`.

## Test access for judges

- Student ID: `T001`
- Full name: `Demo Student`
- Password: none — this coursework build uses student ID + name sign-in.
- Admin: click **Admin** in the top navigation; no separate admin password.

The AI feature uses the ILMU API. A real API key is **not** committed. Put a key in `config.txt` to enable live AI calls; without a key the app shows a clear configuration error, and the recorded demonstration shows the working AI flow.

## Demo video

Final 5–7 minute demonstration video:

**ADD FINAL VIDEO LINK HERE** (or attach it to a GitHub Release and link that Release).

## Links

- Repository: https://github.com/forred1226/SmartQuizTutor_OCC13
- UML: `OCC13_UML_Class_Diagram.png`
- Report: `OCC13_Report_Final.pdf`

## Technical summary

- 21 Java classes
- `WebServer` serves the web app and JSON API
- `WebStore` keeps web-side state
- `QuizSession` controls the online quiz
- `FileManager` handles all TXT persistence
- `QuestionBank` uses a plain `Question[]` array and an `int questionCount` counter, with no collections
- `User` is abstract; `Student` and `Admin` extend it and override `displayMenu()` / `getRoleName()`
- `AIHelper` calls the ILMU OpenAI-compatible API and logs exact replies
- Custom exceptions and defensive error handling are included

## Authors

Universiti Malaya · WIX1002 Fundamentals of Programming · OCC13
