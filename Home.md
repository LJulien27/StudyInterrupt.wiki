# Welcome to the StudyInterrupt Wiki!

StudyInterrupt is an AI-powered browser extension designed to keep users accountable for their study goals. The extension monitors the user's browsing activity and interrupts non-productive tasks (e.g., watching YouTube, scrolling through social media, or reading unrelated news) at user-defined intervals (e.g., every 30 minutes). When triggered, it forces the user to complete a quick study-related activity, such as answering a course-related quiz question or solving a coding challenge. Using AI, users can upload course material, and the extension will dynamically generate personalized quizzes or exercises based on the content. For coding enthusiasts, the extension provides algorithm and data structure problems tailored to technical interview preparation. After completing the task, users can resume their activity, making it a powerful tool for staying productive while ensuring continuous learning.

<br>

# Contributors (group 24 on Brightspace):

Liam - 300251443 - ljuli048@uOttawa.ca

Mykola - 300231442 - mfore048@uottawa.ca

André - 300215137 - alepa042@uottawa.ca

Luca - 300161017 - lbala022@uottawa.ca

Olivier Guindon - 300236168 - oguin073@uottawa.ca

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
* Frameworks: Flask or django for backend services
### Browser APIs:
Chrome’s extension APIs will be used for managing permissions, handling browser events, injecting scripts, and accessing local storage.

## Hosting and Infrastructure
To support the extension and backend functionality, the following services will be used:
* <b>Chrome Web Store:</b>
The extension itself will be packaged and published on the Chrome Web Store for distribution. This platform will handle installation and automatic updates.
* <b>Database:</b>
MySQL will be used for storing user accounts, structured user preferences, progress data, and task history.
* <b>File Storage:</b>
AWS S3 Storage will be used for storing user-uploaded course material.
* <b>AI Models:</b>
OpenAI’s APIs will be used for the creation of quizzes and and any other content we generate for the user  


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
