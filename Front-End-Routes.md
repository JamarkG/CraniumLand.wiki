# User Facing Routes
## `/`
On the home page the user has access to the navigation bar that contains options for the user to log in or create an account. The search bar will redirect users to the search route. Our home page also hosts the form that will create decks. 
- `GET /`

## `/decks`
The deck page displays a list of all decks stored on our database. There will be a list element with clickable deck names that will redirect the user to the card view for the corresponding deck.
- `GET /decks`

## `/decks/:id`
Displayed on our individual deck rout are all of the cards found in that individual deck. If a user owns the deck, they will have access to delete or create cards, or delete the deck entirely. 
- `GET /decks/:id`

## `/decks/:id/study`
This is our primary study tool in our application. Cards will be rendered with buttons that allow users to restart from the begging or proceed to the next card. When the deck has been exhausted the next card button will become an option to end the study session and return the user to the deck list.
- `GET /decks/:id/study`

## `/search/:term`
On this route users will find a list of decks that contain the term entered into the search bar.
- `GET /search/:term`