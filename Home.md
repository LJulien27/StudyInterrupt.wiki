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

## ⛰️ Challenges Encountered and Resolved

### 1. Educational Relevance
**The Challenge:** Our initial approach relied on AI to generate quiz questions automatically. We found that these AI-generated questions were often generic or irrelevant to the user's specific course material, which reduced the educational value of the interruption.
**The Resolution:** We implemented a "User-Submitted" model. By requiring users to input their own questions, we ensured the content is 100% relevant to their upcoming exams and added an active layer of learning through the creation process.

### 2. User Motivation and Accountability
**The Challenge:** We discovered that a solitary productivity tool (a simple blocker) was often not engaging enough to keep users accountable long-term.
**The Resolution:** We introduced a "Social-First" architecture. By adding shared sessions and leaderboards, we leveraged peer pressure and competition to maintain user engagement and motivation.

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

## 👥 Team Contributions & Time Spent

| Member Name | Role / Primary Contribution | Estimated Hours |
| :--- | :--- | :--- |
| **Andre** | Backend Architecture, Database Management (MongoDB) & API (Python) | 120h |
| **Mykola** | Gamification Algorithm & Leaderboard Frontend | 110h |
| **Liam** | Frontend Development (ReactTS) & UI/UX Design | 75h |
| **Olivier** | OAuth & Extension Logic | 80h |
| **Luca** | Frontend Development (ReactTS) & QA Testing | 75h |