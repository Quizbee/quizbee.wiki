### Feature 1: Deck creation
* **Description**: Users can create a new deck, giving it a unique name and optional description. This deck will serve as a container for a set of flashcards on a specific topic.
* **Size**: S
* **Rough Designs**: A form with input fields for the deck's name and description. A "Create Deck" button to save the deck.
* **Acceptance Test**: The user can successfully create a new deck with a name and optional description. After creation, the deck appears in the deck list, ready for flashcards to be added.
* **Link to issue:** [Issue #1: Deck creation](https://github.com/hennasavilahti/quizbee/issues/1)

### Feature 2: Flashcard creation
* **Description**: Users can create flashcards with a front and back side, adding a question/prompt on one side and an answer/definition on the other.
* **Size**: M
* **Rough Designs**: A form with two fields (front and back). Add, Edit, Delete buttons.
* **Acceptance Test**: The user can successfully add a flashcard, see it in their deck, and it appears correctly in study mode. The flashcard should save correctly to the database.
* **Link to issue:** [Issue #3: Flashcard creation](https://github.com/hennasavilahti/quizbee/issues/3)


### Feature 3: Adding flashcards to a deck
* **Description**: Users can add existing flashcards or create new ones directly into a specific deck. They can select a deck and either add flashcards from an existing pool or create new cards within the deck itself.
* **Size**: M
* **Rough Designs**: A dropdown list, where users can choose the target deck and select or create flashcards. Buttons for "Add Flashcard" or "Create New Flashcard".
* **Acceptance Test**: The user can select a deck and add flashcards to it. Flashcards appear within the selected deck when viewed.
* **Link to issue:** [Issue #4: Adding flashcards to a deck](https://github.com/hennasavilahti/quizbee/issues/4)


### Feature 4: View all decks
* **Description**: Users can view all their created decks in one place. Each deck will be displayed as a list item showing its name, description, and the number of flashcards it contains.
* **Size**: S
* **Rough Designs**: A dashboard view showing each deck with its name, description, and total flashcards. A button to open each deck.
* **Acceptance Test**: The user can see a list of all decks they have created. Each deck displays the correct name, description, and number of cards.
* **Link to issue:** [Issue #5: View all decks](https://github.com/hennasavilahti/quizbee/issues/5)


### Feature 5: Edit or delete a deck
* **Description**: Users can modify the name or description of a deck, or delete it entirely. Deleting a deck will also remove all associated flashcards.
* **Size**: M
* **Rough Designs**: Edit button on the deck view to open a form for updating deck details. Delete button to remove the deck, with a confirmation modal for deletion.
* **Acceptance Test**: The user can successfully edit the name and description of a deck. The user can delete a deck, and a confirmation message is shown before the action is executed. After deletion, the deck is removed from the deck list, and flashcards are deleted.
* **Link to issue:** [Issue #6: Editing or deleting a deck](https://github.com/hennasavilahti/quizbee/issues/6)


### Feature 6: Search for a deck
* **Description**: Users can search for specific decks by name or description.
* **Size**: S
* **Rough Designs**: A search bar at the top of the "View All Decks" page, allowing users to filter decks as they type.
* **Acceptance Test**: The user can type into the search bar, and the decks list filters in real-time to match the search query.
* **Link to issue:** [Issue #7: Searching for a deck](https://github.com/hennasavilahti/quizbee/issues/7)


### Feature 7: Study Mode
* **Description**: Users can flip through flashcards in a deck and optionally take a quiz that shows either side of the card first.
* **Size**: L
* **Rough Designs**: Deck list, Flashcard viewer, buttons to flip the card, and progress indicator.
* **Acceptance Test**: The user can flip flashcards and review them. Quiz mode randomly shows cards and allows the user to mark them as "learned" or "need more review."
* **Link to issue:** [Issue #8: Implement Study Mode](https://github.com/hennasavilahti/quizbee/issues/8)