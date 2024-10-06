# General Information

## Description
QuizBee is a web-based flashcard study app designed for students, professionals, or anyone looking to enhance their learning efficiency through flashcards. The app allows users to create, organize, and review flashcards in customizable decks. It supports study modes like quizzes and provides progress tracking to help users measure their knowledge over time.

### Target Audience:
* Students preparing for exams.
* Professionals studying for certifications.
* Language learners needing to memorize vocabulary.
* Anyone wanting to improve recall and learning efficiency.

## User Needs
Users need:
1. **Easy Flashcard Creation**: Users require a simple interface to create and manage flashcards quickly.
2. **Deck Organization**: Users need the ability to organize flashcards into decks to categorize learning material.
3. **Study Mode**: A mode to review flashcards, either by flipping through them or through quizzes.
4. **Progress Tracking**: Users want to track their progress, know what they’ve mastered, and what needs more review.

## Assumptions and Dependencies
* **Assumptions**:
    * Users have access to a stable internet connection to use the cloud-based features of the app.
    * Users are familiar with basic web interfaces and won’t require extensive training.
    * Users expect the app to be responsive.
* **Dependencies**:
    * **Third-Party APIs**: The app relies on third-party services such as authentication APIs (e.g., OAuth).
    * **Cloud Services**: The app depends on cloud platforms (e.g., Render) for hosting and deployment.
    * **Browser Compatibility**: The app should work across multiple browsers like Chrome, Firefox, and Safari, which may introduce inconsistencies.

## Technical Requirements
This section details the technical stack used in the QuizBee project.
### Frontend:
* **Framework**: React.js
* **Languages**: JavaScript
* **Styling**: CSS, Tailwind, Material Tailwind
* **Version**: Latest stable versions of React
### Backend:
* **Server**: Node.js with Express.js framework
* **Languages**: JavaScript
* **Version**: Node.js 20.x, Express.js latest stable version
* **API**: RESTful APIs for data exchange between frontend and backend
### Database:
* **Database**: PostgreSQL (SQL)
* **Version**: Latest stable version of PostgreSQL
* **ORM**: Sequelize
### Cloud:
* **Hosting**: Render for deployment
* **CI/CD**: GitHub Actions for continuous integration and deployment