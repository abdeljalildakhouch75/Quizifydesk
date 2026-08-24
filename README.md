# 🎓 Quizify

> **Interactive Desktop Application for Educational Quiz Management**

Quizify is a desktop application designed to simplify the creation, management, and participation in educational assessments.

The application provides teachers with an intuitive environment to create and manage quizzes, while allowing students to participate in assessments, view their results, and track their performance through statistics and personalized reports.

---

## 📌 Overview

Quizify was developed as a desktop-based educational platform using **JavaFX**.

The main objective of the project is to provide a simple, modern, and interactive solution for managing educational evaluations.

The application supports multiple question types and provides dedicated functionalities for both **teachers** and **students**.

---

## ✨ Features

### 👨‍🏫 Teacher Features

* Create new quizzes
* Edit existing quizzes
* Delete quizzes
* Add and manage questions
* Support multiple question types:

  * Multiple Choice Questions (MCQ)
  * True / False
  * Free Text
* Manage quiz content
* View students' results
* Monitor student performance

### 👨‍🎓 Student Features

* Browse available quizzes
* Participate in quizzes
* Answer different types of questions
* Submit assessments
* View quiz results
* Track performance
* Access statistics and personalized reports

---

## 🧩 Question Types

Quizify supports several types of educational questions:

| Question Type  | Description                             |
| -------------- | --------------------------------------- |
| 🔘 MCQ         | Students select one or multiple answers |
| ✅ True / False | Students choose between True or False   |
| 📝 Free Text   | Students provide a written answer       |

---

## 🛠️ Technologies Used

| Technology            | Purpose                               |
| --------------------- | ------------------------------------- |
| ☕ **Java**            | Main programming language             |
| 🎨 **JavaFX**         | Desktop graphical user interface      |
| 🧱 **FXML**           | UI structure and interface definition |
| 🎛️ **Scene Builder** | Visual interface design               |
| 🎨 **CSS**            | Application styling                   |
| 💎 **JFoenix**        | Modern JavaFX UI components           |
| 🧰 **Maven**          | Dependency and project management     |
| 🗄️ **SQLite**        | Local database                        |

---

## 🏗️ Application Architecture

Quizify follows a structured architecture that separates the different responsibilities of the application.

```text
Quizify
│
├── Model
│   ├── User
│   ├── Teacher
│   ├── Student
│   ├── Quiz
│   ├── Question
│   └── Result
│
├── Controller
│   ├── LoginController
│   ├── TeacherController
│   ├── StudentController
│   ├── QuizController
│   └── ResultController
│
├── View
│   ├── Login.fxml
│   ├── Dashboard.fxml
│   ├── Quiz.fxml
│   └── Results.fxml
│
├── Database
│   └── SQLite
│
└── Resources
    ├── CSS
    ├── Images
    └── FXML
```

This organization makes the application easier to maintain, test, and extend.

---

## 🗄️ Database

Quizify uses **SQLite** as a local relational database.

The database stores the main information required by the application, including:

* Users
* Quizzes
* Questions
* Answers
* Student attempts
* Results
* Performance data

A simplified relationship can be represented as:

```text
User
 │
 ├──────────────┐
 │              │
Teacher       Student
 │              │
 │              └──► Attempts
 │                    │
 └──► Quizzes ◄───────┘
       │
       └──► Questions
              │
              └──► Answers
```

---

## 🎨 User Interface

Quizify uses **JavaFX**, **FXML**, **CSS**, and **JFoenix** to provide a modern and intuitive desktop interface.

### 🔐 Login

The authentication interface allows users to access the application according to their role.

### 📊 Dashboard

The dashboard provides quick access to the main application functionalities and statistics.

### 📝 Quiz Management

Teachers can create, edit, and manage quizzes and their questions.

### 📈 Results & Statistics

Students can consult their results and follow their performance through statistics and reports.

---

## 📸 Screenshots

> Add your project screenshots here.

### 🔐 Login

```text
[ Add Login Screenshot ]
```

### 📊 Dashboard

```text
[ Add Dashboard Screenshot ]
```

### 📝 Quiz Management

```text
[ Add Quiz Management Screenshot ]
```

### 📈 Results

```text
[ Add Results Screenshot ]
```

You can replace the placeholders with images stored inside a `screenshots/` directory:

```markdown
![Login](screenshots/login.png)

![Dashboard](screenshots/dashboard.png)

![Quiz Management](screenshots/quiz-management.png)

![Results](screenshots/results.png)
```

---

## ⚙️ Installation

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/Quizify.git
```

### 2. Open the project

Open the project using an IDE such as:

* IntelliJ IDEA
* Eclipse
* Visual Studio Code

### 3. Configure Java

Make sure a compatible **JDK** is installed.

Recommended:

```text
JDK 21+
```

### 4. Install dependencies

Since the project uses Maven:

```bash
mvn clean install
```

### 5. Run the application

You can run the application directly from your IDE or using Maven, depending on the project's configured JavaFX plugin.

---

## 🚀 Getting Started

After launching Quizify:

1. Log in to the application.
2. Select your user role.
3. Teachers can create and manage quizzes.
4. Students can access available quizzes.
5. Students complete the assessment.
6. The application calculates and displays the results.
7. Students can monitor their performance through statistics.

---

## 📂 Project Structure

```text
src/
│
├── main/
│   │
│   ├── java/
│   │   └── com.quizify/
│   │       ├── controller/
│   │       ├── model/
│   │       ├── service/
│   │       ├── repository/
│   │       └── Main.java
│   │
│   └── resources/
│       ├── fxml/
│       ├── css/
│       ├── images/
│       └── database/
│
└── test/
```

---

## 🔐 Security & Validation

Quizify implements application-level validation to improve data integrity and user experience.

Examples include:

* Input validation
* Authentication
* Role-based access
* Quiz data validation
* Prevention of invalid submissions
* Database consistency

---

## 🎯 Project Objectives

The main objectives of Quizify are:

* Simplify educational assessment management
* Reduce manual quiz creation and correction
* Provide an interactive learning environment
* Centralize quiz and result management
* Help students monitor their academic performance
* Provide teachers with useful evaluation data

---

## 🚀 Future Improvements

Possible future improvements include:

* 🌐 Online synchronization
* ☁️ Cloud database integration
* 👥 Multi-user online access
* 📱 Mobile application
* 📊 Advanced analytics
* 🤖 AI-assisted question generation
* 📧 Email notifications
* 🏆 Student ranking and achievements
* 🌍 Multi-language support
* 🔄 Automatic database synchronization

---

## 🎓 Academic Project

Quizify was developed as an academic software engineering project with the goal of applying concepts related to:

* Object-Oriented Programming
* Desktop Application Development
* Database Management
* User Interface Design
* Software Architecture
* Data Management

---

## 👨‍💻 Author

**DAKHOUCH Abdeljalil**

Computer Science / Software Engineering

Morocco 🇲🇦

---

## 📄 License

This project is developed for educational and portfolio purposes.

---

## ⭐ Support

If you find this project interesting, feel free to ⭐ **star the repository** and explore the source code.
