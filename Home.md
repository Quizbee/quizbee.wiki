# QuizBee

## Project Information
### Project Description:
QuizBee is a web-based flashcard app designed to help users create, organize, and study custom flashcards for effective learning. The app offers a simple interface to create decks of flashcards and provides various study modes, including self-quizzing. Users can track their learning progress and review their strengths and weaknesses based on their study sessions.

### Team Members / Contributors:
* **Tommi Riiheläinen** - Full-stack Developer
* **Henna Sävilahti** - Full-stack Developer, UI/UX Designer

### Practices:
* **Agile Methodology**: We follow Scrum, breaking down the project into iterative sprints to continuously improve the app. We hold weekly stand-ups, sprint reviews, and retrospectives to ensure proper communication. We only hold stand-ups each week due to time constraints with other school projects.
* **DevOps**: Continuous Integration (CI) and Continuous Deployment (CD) practices are used to automatically test and deploy the app. We aim for seamless updates and a stable environment for both development and production.

## WoW (Ways of Working)
We work using Agile Scrum practices, dividing the development cycle into two-week sprints. Here’s an overview of our WoW:

* **Weekly Stand-ups**: 20-minute meetings to provide progress updates and highlight any blockers.
* **Sprint Planning**: At the beginning of each sprint, we set goals based on user stories, which for the purposes of this project are fabricated, and prioritize the product backlog.
* **Sprint Review**: At the end of each sprint, we demo the product and gather feedback between team members.
* **Sprint Retrospective**: A reflection on the sprint to determine what went well, what didn’t, and what can be improved for future sprints.

## DoD (Definition of Done)
Our **Definition of Done (DoD)** ensures that each feature is fully completed before it can be marked as done. A task is considered "Done" when the following criteria are met:

* **Code Complete**: All relevant code is written and meets coding standards.
* **Tested**: The feature has been tested, with unit tests written and passed. Any bugs found are fixed.
* **Reviewed**: The code has passed peer review via pull requests on GitHub.
* **Deployed**: The feature is deployed to the development environment and ready for production.
* **Documented**: The feature is documented in the Wiki, including usage instructions and technical details.
* **Meets Acceptance Criteria**: The feature fully satisfies the acceptance criteria specified in the user story.

## Non-Functional Requirements
### Laws:
* The app must comply with relevant local and international laws, especially those related to data privacy.
### Security:
* All user data (flashcards, decks, and user information) must be securely stored in the database.
* Use HTTPS for secure data transmission.
* Implement strong authentication and authorization using OAuth.
### GDPR:
* The app must comply with the General Data Protection Regulation (GDPR) because it serves users from the EU.
* Users should have control over their data, including the ability to delete their accounts and associated data.

### Interfaces
**APIs the Application is Connecting To:**
    * Authentication: OAuth2 for user login/signup.