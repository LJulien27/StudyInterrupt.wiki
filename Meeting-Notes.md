# January 21st 2025 (Scribe: Mykola)

## 1. **Architecture Decisions** being presented by Andre and discussed by the team.
- Basic WebDev structure but with added Manifest for event triggering.
- Front-End framework: Team is in agreement with React.
- Back-End: Python, Django or Flask, (maybe Lua).
- Chrome API to begin, then adapting later for other browsers.
- MySQL for storing accounts and config data.
- OpenAI API for AI needs.
- Onion Architecture Model.

## 2. Assigning tasks for deliverable
- Mykola created the wiki and completed the Objectives section.
- Andre completing the expected architecture section.
- Liam will complete the Legal and Social issues section.
- Luca will complete the Anticipated Risks.
- Olivier will complete the Initial Plans for First Release section.

## 3. Initial Plans
- Starting by having a chrome extension
- Research Django, Flask and Lua
- Research LLMs for our use (ChatGPT, Claude, CoPilot)
- Initial Release (v0.1) includes: tab pop-up, time interval control, sample quiz 
- Initial Release (v1.0) includes: above features, quiz builder, interactive quizzes, embedded articles/links to articles, embedded video, AI quiz questions (tentatively), allow for different types of interruptions running in parallel
- PyCharmIDE for backend / VS Code for frontend
- PyTest for backend testing / Playwright for frontend testing
- TypeScript instead of JavaScript

## 4. For next meeting
- Discuss first client meeting
- Prepare shared Google Sheet document for requirements tracking
- Next meeting Monday January 27th 2025 at 3pm EST.


# January 27st 2025 (Scribe: Luca)

## 1. Plans for this week
- The first thing we should do realistically are the requirements.
- We should schedule a meeting with the client to get requirements. However, the client would like to have some visual aids for help with coming up with some requirements.
- So we can work on the domain model architecture and UI mockups.
- For the UI mockups, we will start with low fidelity (pen and paper) until we all agree on the something then do more professional digital ones on Figma or other software.
- We should make an excel sheet to manage our requirements (we decided to just use excel instead of Helix).
- We will have a few requirements just to get started. We will get more requirements from the client as mentioned above.

## 2. Research
- We should look into technologies for making chrome extensions.
- What scripting language to use? Python, Lua?
- This is something every member in the group will do.

## 3. Assigned Tasks
- Olivier, Andre - Architecture
- Liam, Luca - UI Mockups
- Mykola - Excel sheet with initial requirements

## 4. For next meeting:
- Compare our models and UI mockups and decide.
- Schedule a meeting with the client to discuss.

> [!NOTE]
> We will have a weekly meeting with the TA on Mondays at 4 pm from now on.



# February 3rd 2025 (Scribe: Olivier)

## 1. Requirement form
Myko went over the requirement form created during the past week
- Possibility to add more rows, but 150 should hopefully be enough
- Distinction of cycle priority and importance. (cycle priority meaning how soon we want the feature, and importance clarifying the importance towards the final product)
- Space for test cases. Testing to be discussed at a later date (unit testing?)

## 2. Architecture
Andre and Olivier went over the proposed architecture for the product 
<br>
API and backend:
- Independent API because chrome web store doesn't provide API support
- For now, we are going forward with Django

Database specifications:
- Minimal user data necessary to be stored
- Decision to make on storing additional user data and files
- Idea not store quiz files themselves, instead storing the data to be able to generate the quizzes (questions and answers in text form instead of large files)
- Suggested monthly database cleaning

Web hosting:
- Decision to be made on which hosting service depending on desired scale

LLM: 
- Decision to be made on desired LLM down the road based on processing needs and cost

Chrome extension storage API:
- 10 mb of storage
- useful for user preferences and specifications

## 3. UI
Liam and Luca went over their proposed UI prototype created over the past week
Suggestions:
- Suggested centering the ui element and darkening the rest of page
- Make the quizzes generate as a modal to show they aren't being stored long term

## 4. Meeting with the TA
- TA recommends not using Django for backend, instead using flask, FastAPI or another backend, to avoid SQL
- Recommends discussing budget
- Consider cost of interacting with AI

## 5. Next steps:
- Prepare for our meeting with the client tomorrow
- Draft up more client requirements
- Set up a dummy chrome extension
- Do more research towards making educated choices for our web hosting service and LLM
- Assign tasks after the meeting tmr

# February 11th 2025 (Scribe: Andre)

## 1. What to store for sessions
- Start time
- Duration
- Notes
- Users that took part

## 2. Synced sessions:
- Can do by link/code but no leaderboard
- Can have competition. Most right answers wins
- Can have option to share study sessions with others. Does not need to synced in time
- Can randomize order of questions as well.
- We should be able to see other peoples notes about the study session. Questions that you may have missed
- Might be worth doing this in the fall semester

## 3. User structure in database
- Id
- Username
- Email
- Password
- Created_at
- Configurations
- Default interval
- Session length

## 4. Question types
- Multiple choice
- Multiple answer
- associations
- Fill in the blank

## 5. Features
- Leetcode will not be part of the quiz system itself, can be a tab we open
- Create sessions that last forever to do something daily
- Worldle
- Use system clock to open interruptions
- Option to just have notifications but seems less useful

## 6. To do:
- Create the react project
- Finish the database structure and start api dev
- Continue adding requirements
- No meeting for reading week

# February 24th 2025 (Scribe: Liam)

## 1. Running through our work
- Andre showed us the functioning of the backend
- Mykola showed his current code and idea for his Quiz creation page
- Luca showed current UI mockups
- Liam showed the beginning of the ReactTs project
- Olivier showed some dummy extensions

## 2. Talking about how the UI should look
- Spoke about potential artistic design for the extension
- In the end we are going to come up with multiple ideas and chose from them

## 3. Deciding our goals
- Everyone discussed what we want to work on within the next few weeks
- We are going to start reporting our hours during the week on the project


# March 3rd 2025 (Scribe: Luca)

## 1. Running through our work
- Mykola worked on the quiz creation react app
- Liam worked on the quiz react app (different question types)
- Luca worked on re-creating the UI mockups with HTML and CSS styling
- Olivier did research and experimentation with chrome extensions (see next heading)
- Andre worked on some backend tests, a lot of debugging

## 2. Chrome extension
- Olivier set up an API proxy to open a website from a chrome extension
- Two completely different pages for the pop-up and preferences webpages
- Web app will be stored inside the extension
- Limitation: web app must be less than 200 MB if we want people to be able to download it through the chrome extension store

## 3. For this week
- Everyone will keep working on their part of the project
- If someone doesn't have enough work, he will help other team members with other areas of the project
- Setup Jira for agile project management

> [!NOTE]
> Everyone should install PyCharm (free student version) to be able to run the backend

# March 10th 2025 (Scribe: Myko)

## 1. Weekly Recap
- Axios for requests
- Error Logger for backend
- asynccontextmanager
- Olivier has gotten the project hosted on an extension
- Templates progress made
- Reached 80% test coverage in backend

## 2. Next steps
- Olivier: OAuth2 research and implementation
- Luca: Implementing templates into React w/Andre
- Liam: Extension UI
- Andre: Implementing templates into React w/Luca
- Mykola: HTTP method implementations

## 3. Jira
- Everyone should add their backlog to Jira

> [!NOTE]
> MongoDB compass is very useful for viewing the database's content


# March 17th 2025 (Scribe: Olivier):
## 1. Weekly recap:
- Bugs with HTML templates when put into the react app
- Progress on OAuth 2.0
- HTTP implementations

## 2. Tasks for the week:
- Myko: Working on the presentation
- Andre: Finishing the quiz pages
- Olivier: Implementing OAuth 2.0 then working on sessions
- Liam: Implement extension interruption
- Luka: Migrating the HTML templates to the react apps (fixing bugs)

## 3. Future Plans:
- Add a username for users (and a friend code) and allow the user to easily change their name through the page or popup
- Add a "Sessions" page and session functionality

> [!NOTE]
> We will have a weekly meeting with the TA on Mondays at 3 pm from now on, instead of 4 pm.

# September 12th 2025 (Scribe: Luca):
## New Semester Update
- Drop the AI stuff to focus on QA for the QA Presentation that is due mid October.

## 1. Database
- Set up the database better
- Database table for accounts

## 2. User Account Creation
- Be able to actually create accounts
- Make a page for actually creating your account, customizing your profile.

## 3. Authentication
- We are going to add oauth to the app. It’s basically authenticating through Google.
- We will let Google do the Authentication and handle the token for us.
- Olivier will work on authentication

## 4. Frontend
- Create more front end pages
- We don’t have an error page so we will need to make one
- We will work on unifying the css

# September 25th 2025 (Scribe: Liam):
## 1. OAuth
- Complete the OAuth implementation
- Olivier will be responsible for authentication with Google (OAuth flow and token handling)

## 2. Sessions
- Add quizzes into a quiz bank for the sessions
- Allow editing of the interrupt length
- Provide an option to choose the order of the quizzes
- Enable generation of a shareable link that can be sent to friends

# October 6th 2025 (Scribe Andre)
- We decided to have a + button to add interrupts to a session, basically make a queue where we can add quizzes and other interrupts. We can have a loop and the option to randomize the order
- Myko creating biweekly meetings with Kalala, thursday at 2
- Olivier should be done oAuth by the end of today, will add our emails. Meeting on Thursday
- Haven’t selected a date yet for QA presentation
- Andre will deal with test coverage 
- Luca can do end to end testing. Luca and Andre try and figure out testing
- Have to start thinking about hosting it so we can test doing sessions together
- Andre was sick last week but will keep working on the session with other users feature
- We will have to grind during reading week

# October 20th 2025 (Scribe Olivier)

## 1. QA Presentation Logistics
- Defined the structure of the presentation and assigned slides to everyone.
- **Mykola:** Introduction, Project Overview, and Requirements.
- **Olivier:** Architecture decisions and the OAuth implementation.
- **Andre:** Backend testing, unit test coverage reports, and CI/CD pipeline.
- **Luca & Liam:** Frontend testing (Playwright) & UI/UX choices.

## 2. Testing Strategy for the Demo
- We need to make sure the "Happy Path" is 100% bug-free for the live demonstration.
- Andre is running the final backend coverage report using PyTest (aiming to show >80% coverage).
- Luca is finalizing the End-to-End (E2E) test scripts to record for the presentation.

## 3. Action Items
- **Code Freeze:** No new features committed until after the presentation to avoid breaking the build.
- **Practice Run:** We will do a full rehearsal of the presentation this week.
- **Hosting:** Ensure the hosted version is stable and the database is cleaned up before the demo.

# November 3rd 2025 (Scribe Luca)

## 1. Frontend Cleanup
- Decided to prune the project by removing several unused HTML templates and "Work in Progress" pages that are no longer in the scope.
- We want the extension to look polished for the final submission, so we are hiding/deleting anything that isn't fully functional.

## 2. OAuth Debugging
- OAuth is **still not functioning correctly**.
- The redirect from Google is failing to pass the token back to the extension context properly.
- Olivier will spend the next few days isolating the issue (likely a `manifest.json` permission or a redirect URI mismatch).

## 3. Competition Architecture
- Discussed how to structure the backend logic for "Competitions."
- Decided that a "Competition" is essentially a "Session" but with a scoring system attached.

## 4. Next Steps
- **Priority #1:** Fix OAuth. We cannot launch without login.
- **Priority #2:** Clean up the frontend codebase.

# November 17th 2025 (Scribe Liam)

## 1. Authentication Updates
- The core OAuth login flow is finally fixed. We can successfully authenticate with Google.
- But, we are facing persistence issues. Users are being appearing as logged out when in the web app.
- Andre will help out fixing this problem

## 2. Expanding Interruption Content
- Mykola and Andre are deep into the Session logic.
- We are adding support for two new interruption types:
    - **Articles:** Embedding a short reading task.
    - **Videos:** Embedding a YouTube video that must be watched to completion.

## 3. Final Presentation Prep
- Briefly discussed the upcoming Final Presentation.
- We need to ensure the demo shows all three interruption types (Quiz, Video, Article) working seamlessly.

# November 24th 2025 (Scribe Andre)

## 1. Final Code Freeze
- We have merged the last few pull requests.
- We focused on polishing the UI and ensuring no critical bugs exist in the "Happy Path."

## 2. Final Presentation Roles
- We finalized the structure of our presentation and assigned the speaking roles:
    - **Liam:** General Overview (Problem, Solution, and Market).
    - **Mykola:** The Technical Demonstration (Walking through the extension).
    - **Andre:** Lessons Learned (Technical challenges and Project Management reflections).

## 3. Session Logic & Next Steps
- The "Session" logic (synchronizing users) is 95% complete.
- We have a few final edge cases to handle regarding user disconnection.
- **Immediate Goal:** Finish the session logic by tonight so Mykola can record the final video demonstration without glitches.


