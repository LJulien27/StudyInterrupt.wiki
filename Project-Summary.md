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

# StudyBreak (Formerly StudyInterrupt)

> **A Capstone Project by Group 24** > *Redefining digital study habits through social accountability and active interruption.*

## 📖 Project Overview
**StudyBreak** is a browser extension designed to transform digital distractions into active learning opportunities. Instead of passively blocking websites, StudyBreak monitors browsing activity and interrupts non-productive tasks (like social media or video streaming) at user-defined intervals.

**The Core Concept:**
To resume their activity, users must complete a quick study task. Unlike generic blockers, StudyBreak puts you in control of your learning through **User-Driven Content**. Users create and submit their own quizzes, allowing them to tailor the interruptions specifically to their current coursework or exam material.

### 🚀 Key Features
* **Proactive Monitoring:** Automatically detects non-productive URLs and initiates a study break.
* **User-Generated Quizzes:** Users input their own questions and answers, ensuring the material is relevant to their actual exams.
* **Shared Study Sessions:** Join the same study session as friends to sync interruptions. When one person gets interrupted, the group gets interrupted.
* **Competitive Leaderboards:** Track quiz scores against peers in real-time.
* **Gamification:** Earn points for tasks completed and maintain "Study Streaks" for consistent focus.

---

## 🛠️ Project Status & Final Achievements
**Current State:** Completed / Deployed
**Version:** 1.0

We have successfully delivered a functional Chrome Extension that integrates a Python backend with a React frontend. The final build includes:
1.  **Fully functional Manifest V3 Extension** capable of injecting content scripts into web pages.
2.  **WebSocket Integration** for real-time synchronization of study sessions between multiple users.
3.  **Database Management** for storing user profiles, quiz banks, and leaderboard stats.
4.  **Authentication System** allowing users to log in, create groups, and save progress.

---

## 👥 Team Contributions & Time Spent
| Member Name | Role / Primary Contribution | Estimated Hours |
| :--- | :--- | :--- |
| **[Member 1 Name]** | Backend API, Database Architecture, WebSocket logic | 50h |
| **[Member 2 Name]** | Frontend React UI, Chrome Extension Manifest V3 integration | 45h |
| **[Member 3 Name]** | Gamification logic, Leaderboard design, QA Testing | 40h |
| **[Member 4 Name]** | Project Management, Documentation, Presentation Design | 35h |

---

## 🔄 Updates from Original Proposal
The project evolved significantly during the development lifecycle. The most notable deviation from our initial proposal was the **removal of AI generation**.

### 1. Pivot from AI to User-Generated Content
* **Original Plan:** We intended to use AI to automatically generate quiz questions based on page content.
* **The Change:** We realized that AI-generated questions were often generic or irrelevant to the user's specific course material.
* **The Solution:** We shifted to a **"User-Submitted" model**. This ensures high relevance (studying exactly what will be on the test) and adds an active layer of learning (the act of creating the quiz itself).

### 2. Introduction of Social Features
* **Original Plan:** A solitary productivity tool.
* **The Change:** To increase engagement, we pivoted to a **social-first approach**.
* **The Solution:** Added "Shared Sessions" and "Leaderboards" to leverage peer pressure and competition as motivation.

---

## ⛰️ Challenges & Lessons Learned

### Technical Challenges
* **Manifest V3 Restrictions:** migrating from V2 to V3 presented challenges with background scripts and persistent states. We resolved this by optimizing our service workers and storage permissions.
* **Real-Time Synchronization:** Syncing the "interruption" event across different clients for shared sessions was complex. We utilized WebSockets to ensure that when a timer hits zero, all connected clients receive the interruption signal simultaneously.

### Project Management Lessons
* **Scope Management:** We learned the importance of "failing fast." Abandoning the AI feature early allowed us to focus our resources on polishing the Social features, which resulted in a more cohesive final product.
* **Integration Testing:** Connecting the React frontend (running inside a browser extension environment) to our Python backend revealed CORS and permission issues that we had to debug extensively.

---

## 📚 Documentation & Links
* **[Software Requirements Specification (SRS)](link_to_doc)**
* **[Design Document (SDD)](link_to_doc)**
* **[User Manual](link_to_doc)**
* **[Final Presentation Slides](link_to_slides)**

---

## ⚙️ Deployment & Installation
*Note: As this is a developer build, it must be installed in "Developer Mode".*

1.  **Clone the Repository:**
    ```bash
    git clone [https://github.com/LJulien27/StudyInterrupt.git](https://github.com/LJulien27/StudyInterrupt.git)
    ```
2.  **Backend Setup:**
    * Navigate to the `/server` directory.
    * Install dependencies: `pip install -r requirements.txt`
    * Run the server: `python app.py`
3.  **Extension Setup:**
    * Open Chrome and navigate to `chrome://extensions/`.
    * Toggle **Developer Mode** (top right).
    * Click **Load Unpacked**.
    * Select the `build` folder from the cloned repository.

---

### 📧 Contact / Handover
For future maintenance or inquiries regarding this project, please contact:
**mfore048@uottawa.ca**