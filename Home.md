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

# Objectives for the project:

For this project, there are various categories of objectives we have in mind, be it within our team or for the interest of the client.

## 1. Sound Architectural Foundation
We would first and foremost like to provide a code base that exemplifies the harmony of attributes that we have learned to strive for in our degree thus far: those being **Modularity**, **Robustness** and **Testability**. We want the founding architecture for our project to be sound
and as loosely coupled as possible in order to seamlessly expand functionality and scope in the future. While a solid architecture would doubtlessly benefit our client, it is also a matter of pride for our team to provide a quality product that can evolve and grow. 

In order to consider this a success, we need : 
* a properly defined model of our architecture and an implementation that follows this model,
* error handling, fault tolerance and load management,
* complete test coverage.

## 2. Seamlessly Tailored User Experience
With our project idea in its initial phase, the primary use-case was that of a student trying to study for their final exams. However, as we developed the concept further, we realized broader potential use-cases were in fact well within the scope of this project: young developers seeking interview practice, senior engineers seeking to stay informed on the latest news, highschool students trying to finish their mandatory readings, etc. With these diverse use-cases in mind, we strive to deliver a product that allows for all of these services to be fulfilled for our end-users without fuss or abrasion. This means a product that is easy to navigate and to tailor to your needs, be that course material, articles to read, leet code questions and more.

In order to consider this a success, we need : 
* an accessible and beginner friendly user interface (as explored in the scope of the SEG3125/SEG3525 course),
* minimal installation/setup steps,
* to allow for users to select between generated questions, articles for lecture or user uploaded content.

## 3. Complete Project Documentation
To ensure the success of any project, documenting the steps taken forwards is crucial to stay the course and to avoid repeating mistakes. We seek to maintain these practices in our project so that we can ensure clear lines of communication within the team as well as with our client and with the evaluating board. With proper documentation, we will also be able to plan our work in the short term far more efficiently, by satisfying our requirements and observing progress trends as they emerge.

In order to consider this a success, we need : 
* weekly team meeting and client meeting notes,
* code comments and documentation,
* organized requirements artefacts.


#  Anticipated Architecture

The StudyInterrupt Chrome Extension will be built using modern web technologies and designed with modularity, scalability, and efficiency in mind. Below is a general overview of the technologies, tools, and services we anticipate using. We must state that this is only the expected architecture and we may add or change anything on a case by case basis. We will follow the Onion software architecture model. We still start development for the chrome web browser and then extend support for other browsers.

## Core Technologies
### Frontend Development:
* Languages: JavaScript, HTML, and CSS will form the core of the extension’s user interface and content scripts.
* Frameworks/Libraries: We plan on using React.js to create an appealing UI for our customers.
### Backend Development:
* Languages: Python (for AI/ML integration) Python is particularly well-suited for natural language processing (NLP) and AI tasks which we will be integrating into our extension
* Framework: Fast-API
### Browser APIs:
Chrome’s extension APIs will be used for managing permissions, handling browser events, injecting scripts, authentication and accessing local storage.

## Hosting and Infrastructure
To support the extension and backend functionality, the following services will be used:
* <b>Chrome Web Store:</b>
The extension itself will be packaged and published on the Chrome Web Store for distribution. This platform will handle installation and automatic updates.
* <b>Database:</b>
MongoDb will be used for storing user accounts, quizzes, sessions, and more.
* <b>AI Models:</b>
LLM APIs will be used for the creation of quizzes and and any other content we generate for the user  


# Anticipated Risks

Below is a general overview of a few potential risks that we may encounter in the development of the StudyInterrupt Chrome Extension. Keep in mind that this list is subject to change throughout the duration of this project as we may encounter new challenges.

## 1. Security and Privacy Risks
* A challenge we will face is safeguarding user-uploaded content, preferences, progress and other personal data. A data breach can cause mistrust with the user. A solution would be to encrypt all user data and enforce strong authentication protocols.
* Also, the user data will be sent to a third-party AI API. Unauthorized access to data or API vulnerabilities could lead to breaches.

## 2. User Experience Risks
* Balancing productive interruptions with user tolerance can be challenging. Frequent or poorly timed interruptions could frustrate users and lead to uninstalls.
* Providing an easy-to-use but feature-rich interface for uploading files and configuring preferences is difficult. Overcomplicating the UI can alienate the user. Simplicity should be prioritized while maintaining full functionality.

## 3. Technical Risks
* Using an AI API for quiz generation can present challenges when it comes to accuracy, relevance and quality of generated content. Our limited control over quality of AI-generated output can lead to user dissatisfaction.
* Real-time monitoring of browser activity for non-productive activity can lead to intensive resource usage. Potentially, this could slow down browser performance and cause crashes. A solution would be to use efficient algorithms and offload AI processing to the backend.


# Legal and social issues

Below is a general overview of a few potential legal and social issues that we may encounter in the development of the StudyInterrupt Chrome Extension. Keep in mind that this list is subject to change throughout the duration of this project as we may encounter new challenges.

When developing StudyInterrupt, several legal and social issues must be considered. Legally, the extension processes user-uploaded course materials and monitors browsing activity, raising concerns about data privacy and compliance with regulations such as GDPR, CCPA, and other data protection laws. To address this, the extension must ensure that all user data is securely stored, encrypted, and only used for the intended purpose of generating personalized quizzes and exercises. Explicit user consent must be obtained for data collection, with full transparency about its usage. If the extension is monetized through ads, this introduces additional privacy concerns, particularly if third-party ad networks are involved. Users may worry about their data being shared or sold to advertisers, so strict data anonymization policies must be enforced to maintain trust and compliance with ad-related regulations like the ePrivacy Directive. For a subscription-based model, it is crucial to ensure ethical billing practices, clear terms of service, and the ability for users to easily cancel their subscription to avoid negative public perception or legal disputes.

Socially, interruptions by the extension could cause frustration or stress, especially if they occur too frequently or are poorly timed, potentially deterring users. Striking a balance between accountability and user autonomy is critical to maintain engagement while avoiding perceptions of excessive monitoring or control. The monetization approach also carries social implications; for instance, a subscription-based model may exclude users from low-income backgrounds, raising concerns about equity in access. On the other hand, an ad-based model may frustrate users with intrusive ads or reduce the perceived professionalism of the product. Accessibility concerns must also be addressed, ensuring that the extension is usable by individuals with disabilities, such as through compatibility with screen readers or alternative input methods. Finally, ethical considerations around AI-generated content are essential to avoid reinforcing biases or stereotypes in quizzes and coding challenges, ensuring the tool is inclusive and beneficial for users from diverse educational and cultural backgrounds.


# Initial Plans for First Release, Tool Setup, etc.

Below is a summary of our initial plans involving our first steps, our initial release, our first public release as well as our tool setup. Keep in mind that this list is subject to change throughout the duration of this project as we may encounter new challenges.

## 1. First Steps (Initial Research)
* First, we want to research chrome extensions in order to build a very basic chrome extension to familiarize ourselves with the process before our first build. This "dummy" extension would not be published to the chrome web store, only serving as a first test of our idea.
* Next, we want to research the various programming languages and programming frameworks that most of us aren't very familiar with that we expect to use in our project. These namely are Django and Flask(Python web frameworks) and Lua (programming language). We believe this research phase will help us narrow down which Python web framework we would rather use between Django and Flask, or moving away from python scripts to Lua scripting.
* We also think it is crucial that we put significant efforts towards understanding the various AI models available on the market to pick which Large Language Model would best fit our product's needs.

## 2. Initial Release
* Our initial release will be barebones, including only the strictest necessities in terms of functionalities. This is to ensure we can implement our core functionalities first, before adding any extra functions.
* For simplicity, we wont be including AI in our first release. We want to prove that our extension can work before investing time and effort into producing AI assisted learning material.
* A core functionality to be tested is the interrupt function. Specifically, being able to open a tab to interrupt the user's browsing to present them with the specified type of content they asked for.
* The new tab is not something our initial release will be too focused on. Will will have at most a handful of different "dummy" pages with minimal learning material.
* Finally, this release should allow the user to adjust the extension settings, allowing them to decide on the interruption interval/frequency and possibly the topic of choice.

## 3. First Public Release
* Our first public release should provide an in-depth expansion onto the content delivered in our initial releases and beyond. This release should possess fully functioning learning interruptions and the specified settings to accompany it.
* We also wish to provide a quiz builder feature, allowing users to input their own questions to be interrupted with at a later specified interval.
* [Tentatively] We wish to allow the use of our built-in LLM to generate quiz questions based on provided material.
* We also want to expand on our pop-up system by making the quizzes fully interactive, allowing the input of answers and validating the answers.
* Finally, to expand even further, we want to provide an alternative to the pop-ups to provide videos or articles of the specified topic for the user's enjoyment.

## 4. Tool Setup
* For our code editing needs, we are going to be working on Visual Studio Code due to its simplicity and versatility. We want to use Typescript to build the web application (like the pop-up window). Our Typescript will be tested using the Playwright framework.
* For our backend of our application, we will use the language/framework that we decide on during our first steps.
* Our code versioning will be done through GitHub.
* Our project documentation will be featured in the GitHub Wiki, with possible external like to Google Sheets and Google Slides for additional details.
* Our project requirements will be documented on Google Sheets, which will be linked to the GitHub Wiki.
