# Quizly

Quizly is a Java web application for adaptive, multiple-choice quizzes. It
offers learning tracks in Java, data structures, and web development, with
progress tracking and live multiplayer rooms.

## Features

- Three tracks with 24 questions each, balanced across easy, medium, and hard.
- Six-question runs with shuffled questions and answer options; difficulty
  adapts to the player's answers.
- Answer reviews, scores, leaderboard, XP, streaks, levels, and badges.
- Two once-per-quiz power-ups: 50/50 and Double points.
- Voice-assisted answers and live quiz rooms.
- Firestore-backed accounts, results, and progression.

## Technology

- Java 17, Jakarta Servlets, JSP/JSTL, and Apache Tomcat 10.1
- Firebase Cloud Firestore and Firebase Admin SDK
- Maven and JUnit 5

## Requirements

- JDK 17 or newer
- Maven 3.8 or newer
- A Firebase project with Cloud Firestore enabled
- Firebase service-account credentials or Google Application Default Credentials

## Run locally

Set Firebase configuration in PowerShell. Keep the service-account file
outside the repository and never commit credentials.

```powershell
$env:QUIZLY_FIREBASE_PROJECT_ID = "your-firebase-project-id"
$env:GOOGLE_APPLICATION_CREDENTIALS = "C:\secure\firebase-service-account.json"
mvn -Pdev clean package cargo:run
```

The development profile downloads Tomcat and starts Quizly at
<http://localhost:8081/quizly/>. Press `Ctrl+C` to stop it.

## Tests

```powershell
mvn test
```

## Deployment

The application can be built as a WAR for Tomcat:

```powershell
mvn clean package
```

The WAR is written to `target/quizly.war`. Vercel deployment uses the root
`Dockerfile`; configure these Production environment variables in the Vercel
project:

- `QUIZLY_FIREBASE_PROJECT_ID`
- `QUIZLY_FIREBASE_CREDENTIALS_JSON` (store as a sensitive value)

Production site: <https://online-quiz-app-nine-sooty.vercel.app/>

Servlet sessions and live-room state are held in application memory. A Vercel
container restart or routing to another instance can interrupt active sessions
or rooms; the 24-hour servlet timeout does not make this state persistent.
