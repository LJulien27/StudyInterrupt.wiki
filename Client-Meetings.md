# February 4th 2025, Client Meeting (Scribe: Liam and Olivier)

## 1. Meeting with the client:
### Requirements
Myko went over our current requirements with the client to make sure they're correct
* Client prioritized the importance of having a complete list of requirements before starting development
* Client suggested having at least 2-3 requirements assigned to each team member in order to capitalize on the team's size

### Architecture
Andre showed him our current plan for the architecture and we had discussions over it
* Client emphasized the importance of tool and file selection before diving into the project
* Client expressed concerns over using Django as a back end, in the event that we don't need strictly structured data through SQL. The client recommended we look at other options that allow for less structured data
* SQL is transaction oriented with an emphasis on integrity, so when choosing a data base, the client recommended we consider if we need such a strict style of database, suggesting we look at more relaxed options like Firebase
* Client commented how expensive database or web hosting could be through services like AWS
* We explained the idea of hosting our product on our own dedicated machine, emphasizing the lower cost with concerns about scalability
* Most likely we would host our own web server and/or LLM and outsource the database
* Client expressed the risk of using DeepSeek due to potential political conflicts. Running our own version on an isolated machine might help us pull away from the potential data collection risks

### UI Mockup
Luca showed our current mockups and screenshots of what our product could look like for the user
* Client appreciated the option to see session history, suggesting we could display it through a graph or chart to make it more visually appealing
* Storage concerns over the size of historic data
* Clarified about being able to unblock previously blocked sites during a session, where hovering over the name of the site in the settings would provide the option to unblock it. Maybe a dedicated button could be more clear?

### Client Comments
* The client emphasized that they had never seen a product like this
* Client commented on the broad reach of the focus problem we are trying to address, stating most people fall prey to it
* Client expressed belief in the benefit of timely (and timed?) interruptions to get users back on track
* Client explains that they have no real critiques, only suggestions for improvement, stating they like the direction of everything we've presented

### Client Suggestions:
* Suggested asking for information about the user such as age, employment or field of study, interests, etc.
* Suggested using this collected data to suggest content, courses, articles or other media based on this information
* Suggested to create content to evolve long-term with the users
* Suggested starting broad before specializing the content

## 2. Summary of Tips from the client:
* The client likes the idea of potentially having Django as our backend but suggests we research it more depending on our database needs
* The client suggested we consider if we truly need a strict SQl database or if we would rather lean to a more lax NoSQL database
* Puts a large emphasis on the possible costs of this project, suggests we use free AIs and LLMs and perhaps host the server ourselves
* Would like an option where the user can see how much time they've spent studying on our product
* Suggested personalizing content that could grow and evolve with long-term users

## 3. Next steps:
* Draft up more client requirements
* Start dummy chrome extension for better visuals of the UI
* Do more research towards making educated choices for our web hosting service, LLM and database


# September 30th 2025, Client Meeting (Scribe: Olivier)

## 1. Summary of last term
We started the meeting by going over our project and the progress we had made during the first capstone term. We discussed how we had many pieces of the product developed, but that each piece was independent and had to be properly connected to the rest of the pieces. Below are the pieces in question:
* Backend: Independent, needs to be run locally. TODO: Connect the backend to the frontent. Host the backend before the final release.
* Frontend/Webapp: Minimally connected to the chrome extension (accessible from extension popup), independent from the backend. TODO: Fully connect with backend and chrome extension. Synch with extension's authentication.
* Chrome Extension: Minimally connected to the frontend. No user authentication. TODO: Connect with the webapp/frontend. Implement user authentication
* User Authentication (OAUTH2.0): Stored on separate branch. TODO: Add authentication to chrome extension/webapp and synch the authentication with the backend.

## 2. Plans for this term
We then went over our plans for this term (as outlined in more detailed in the "Plans for fall 2025" wiki page.) Notably, else than keeping the various tasks outlined above in the summary of last term, we decided to put an important focus on testing and quality assurance for this term. We have a QA presentation in late October and hope to have plenty of test cases by then (which include E2E test, unit tests, component tests, etc.) Finally, we informed the client that we have decided to reduce the scope of the project to meet more realistic expectations by scrapping, at least for this term, the planned AI implementation. We've decided to move away from AI generated quizzes because of its complexity and time commitment. We deemed the feature was too ambitious for our current deadline with all we felt we still had left to do. The client approved of our decision. They expressed that they thought it was a good idea to instead take the time to ensure a better quality product overall. According to the client, a quality base for a project with room for future improvements would decrease the chances that the project is abandoned after the end of this last capstone term.

## 3. TODO
* The client requested a new invitation to the github, as their invitation expired. The invitation has been sent.

# October 23rd 2025, Client Meeting (Canceled)
The meeting was cancelled last minute due to unforeseen circumstances on the client's side.

# November 6th 2025, Client Meeting (Scribe: Olivier)
## 1. QA presentation
We informed our client of how our QA presentation went. The meeting planned for October 23rd (before our presentation the 27th) had to be cancelled due to unforeseen circumstances on the client side, so we ran the client through what we had done for the presentation. We showed our presentation as well as our testing implementations. We also confirmed that we would not be implementing AI into our product for this term.

## 2. Client suggestions
The client suggested that we as a team started taking a look about our future plans for this project, and examine the possibility of dedicating time after our degree to work on this project. We also went over the possibility of handing over the project to a different group in a following year's capstone project. The client recommended we be careful, saying we would need a team truly passionate about the project to ensure its left in the right hands.

## 3. TODO
The client asked to receive a demo of our final product as well as a preview of our final presentation before we present our final presentation.

# November 20th 2025, Client Meeting (Scribe: Olivier)
## Demonstration
We gave our client a quick demo of our product, running through all the key features as we would during the final presentation, noting that at the time of this meeting we were still missing the leaderboard scoring functionality as well as our interrupt functionality, but both we're planned for the final product.
## Suggestions
The client suggested we make a concrete example of a quiz for our presentation to help contextualize the product to our audience. He also mentioned the importance of properly commenting our code before handing in our project.
## TODO
The client asked us to create a README outlining the important features of the project.