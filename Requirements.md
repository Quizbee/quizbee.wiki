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

## Functional Requirements:
### Feature 1: Deck Creation
* **Description**: Users can create a new deck, giving it a unique name and optional description. This deck will serve as a container for a set of flashcards on a specific topic.
* **Size**: S
* **Rough Designs**: A form with input fields for the deck's name and description. A "Create Deck" button to save the deck.
* **Acceptance Test**: The user can successfully create a new deck with a name and optional description. After creation, the deck appears in the deck list, ready for flashcards to be added.


### Feature 2: Flashcard Creation
* **Description**: Users can create flashcards with a front and back side, adding a question/prompt on one side and an answer/definition on the other.
* **Size**: M
* **Rough Designs**: A form with two fields (front and back). Add, Edit, Delete buttons.
* **Acceptance Test**: The user can successfully add a flashcard, see it in their deck, and it appears correctly in study mode. The flashcard should save correctly to the database.


### Feature 3: Add Flashcards to a Deck
* **Description**: Users can add existing flashcards or create new ones directly into a specific deck. They can select a deck and either add flashcards from an existing pool or create new cards within the deck itself.
* **Size**: M
* **Rough Designs**: A dropdown list, where users can choose the target deck and select or create flashcards. Buttons for "Add Flashcard" or "Create New Flashcard".
* **Acceptance Test**: The user can select a deck and add flashcards to it. Flashcards appear within the selected deck when viewed.


### Feature X: Study Mode
* **Description**: Users can flip through flashcards in a deck and optionally take a quiz that shows either side of the card first.
* **Size**: L
* **Rough Designs**: Deck list, Flashcard viewer, buttons to flip the card, and progress indicator.
* **Acceptance Test**: The user can flip flashcards and review them. Quiz mode randomly shows cards and allows the user to mark them as "learned" or "need more review."