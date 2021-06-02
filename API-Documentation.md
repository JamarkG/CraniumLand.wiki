# API Routes

Our application implements the following API routes to allow uses to interact with their data that is stored in our database:

## Deck Routes

- A user can acquire a list of all decks
  - `GET /api/decks/`

![decks](https://user-images.githubusercontent.com/72315462/120516927-e4276180-c39d-11eb-8fe3-0b3a7549fd9c.PNG)

- Decks can be created and added to our database
  - `POST /api/decks/`
- Singular decks can be deleted without a refresh, this method will also delete all cards found in the deck to prevent errors
  - `DELETE /api/decks/:id/delete`


## Card Routes
- A list of cards will be returned as well as the deck information, to reduce the number of calls needed to be made in our study screen
  - `GET /api/decks/:id`

![cards](https://user-images.githubusercontent.com/72315462/120516934-e5588e80-c39d-11eb-8d4b-6f22198f43c3.PNG)

- Users can create cards to be associated with a deck
  - `POST /api/decks/:id`
- Cards can be deleted without a refresh
  - `DELETE /api/decks/:deckId/cards/:cardId/delete` 



