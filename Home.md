# Welcome to the StudyBreak Wiki!

StudyBreak is a browser extension designed to transform digital distractions into active learning opportunities. Instead of passively blocking websites, StudyBreak monitors browsing activity and interrupts non-productive tasks (like social media or video streaming) at user-defined intervals. To resume their activity, users must complete a quick, study-related task, such as answering a quiz, reading a short educational article, or watching a relevant video clip. Unlike generic blockers, StudyBreak puts you in control of your learning. Users **create and submit their own quizzes**, allowing them to tailor the interruptions specifically to their current coursework or exam material. We have moved away from solitary study to a social, competitive model. Users can now:
* **Share Sessions:** Join the same study session as friends to sync interruptions and content, ensuring everyone takes a "break" to learn at the same time.
* **Compete on Leaderboards:** Track performance against peers to see who scores higher on interruption quizzes.
* **Earn Rewards:** Gain points for completing tasks and maintaining study streaks, making accountability fun and engaging.

<br>

# Contributors (group 24 on Brightspace):

Liam - 300251443 - ljuli048@uOttawa.ca

Mykola - 300231442 - mfore048@uottawa.ca

André - 300215137 - alepa042@uottawa.ca

Luca - 300161017 - lbala022@uottawa.ca

Olivier - 300236168 - oguin073@uottawa.ca

<br>

# Client:

Kalonji Kalala - hkalonji@uottawa.ca

<br>

## 📖 Project Overview
**StudyBreak** is a browser extension designed to transform digital distractions into active learning opportunities. Instead of passively blocking websites, StudyBreak monitors browsing activity and interrupts non-productive tasks (like social media or video streaming) at user-defined intervals.

**The Core Concept:**
To resume their activity, users must complete a quick study task. Unlike generic blockers, StudyBreak puts you in control of your learning through **User-Driven Content**. Users create and submit their own quizzes, allowing them to tailor the interruptions specifically to their current coursework or exam material.

---

## 🚀 Key Features
* **Proactive Monitoring:** Automatically detects non-productive URLs and initiates a study break.
* **User-Generated Quizzes:** Users input their own questions and answers, ensuring the material is relevant to their actual exams.
* **Shared Study Sessions:** Join the same study session as friends to sync interruptions. When one person gets interrupted, the group gets interrupted.
* **Competitive Leaderboards:** Track quiz scores against peers in real-time.
* **Gamification:** Earn points for tasks completed and maintain "Study Streaks" for consistent focus.

---

## 💻 Technical Architecture
**StudyBreak** utilizes a modern full-stack architecture hosted in the cloud, separating the frontend extension from the backend logic.

| Component | Technology | Description |
| :--- | :--- | :--- |
| **Frontend** | **React + TypeScript (ReactTS)** | The browser extension UI, popup, and interruption overlays are built with React for a responsive, interactive user experience. |
| **Backend** | **Python** | A robust Python API handles user authentication, session synchronization, and quiz logic. |
| **Database** | **MongoDB** | A NoSQL database used to store flexible data structures for user profiles, quizzes, and session logs. |
| **Infrastructure** | **Docker** | Used to containerize the database and backend services for consistent development and deployment environments. |

---

## 🛠️ Environment Setup (Running Locally)
*Note: The project is currently hosted live. The following steps are only required if you wish to run the backend locally for development.*

### 1. Backend Environment Setup
To code or run the Python backend locally:

**Step 1: Download and Install PyCharm**
* We recommend the Professional version (free for students).
* Download here: [JetBrains PyCharm](https://www.jetbrains.com/pycharm/download/?section=windows)

**Step 2: Download and Install Docker Desktop**
* Required for running the database.
* Download here: [Docker Desktop](https://www.docker.com/products/docker-desktop/)

**Step 3: Open the Project**
* Open PyCharm and select **Open**.
* Select the **"Backend"** folder of the repository.

**Step 4: Run the API**
* In PyCharm, simply click the **Run** button.
* The API will start locally. You can view the API documentation at:
  `http://localhost:8000/docs`

### 2. Running Tests
To ensure backend stability:
1. Select the `api_test.py` file in PyCharm.
2. Select **Run with Coverage**.
3. You will see the test results and a coverage report appear in the IDE.

---

## 🔄 Updates from Original Proposal
The project evolved significantly during the development lifecycle.

### 1. Pivot from AI to User-Generated Content
* **Original Plan:** We intended to use AI to automatically generate quiz questions based on page content.
* **The Change:** We realized that AI-generated questions were often generic or irrelevant to the user's specific course material.
* **The Solution:** We shifted to a **"User-Submitted" model**. This ensures high relevance (studying exactly what will be on the test) and adds an active layer of learning (the act of creating the quiz itself).

### 2. Introduction of Social Features
* **Original Plan:** A solitary productivity tool.
* **The Change:** To increase engagement, we pivoted to a **social-first approach**.
* **The Solution:** Added "Shared Sessions" and "Leaderboards" to leverage peer pressure and competition as motivation.

---

## 👥 Team Contributions

| Member Name | Role / Primary Contribution |
| :--- | :--- |
| **[Name 1]** | Backend Architecture & API (Python) |
| **[Name 2]** | Frontend Development (ReactTS) & Extension Logic |
| **[Name 3]** | Database Management (MongoDB) & Gamification Logic |
| **[Name 4]** | UI/UX Design & Project Management |

### 📧 Contact
For further inquiry, please email: **mfore048@uottawa.ca**