# User Stories

## 1. Users

### Sign Up
- As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  - When I'm on the `/signup` page (or modal):
    - I would like to be able to enter my email and preferred password on a clearly laid out form.
    - I would like the website to log me in upon successful completion of the sign-up form.
      - So that I can seamlessly access the site's functionality
  - When I enter invalid data on the sign-up form:
    - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      - So that I can try again without needing to refill forms I entered valid data into.

### Log in
- As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  - When I'm on the /login page:
    - I would like to be able to enter my email and password on a clearly laid out form.
    - I would like the website to log me in upon successful completion of the lob-up form.
      - So that I can seamlessly access the site's functionality
  - When I enter invalid data on the log-up form:
    - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      - So that I can try again without needing to refill forms I entered valid data into.

### Demo User
- As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.
  - When I'm on either the /signup or /login pages:
  - I can click on a Demo User button to log me in and allow me access as a normal user.
    - So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out
- As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
While on any page of the site:
  - I can log out of my account and be redirected to a page displaying recent FauxTweets.
    - So that I can easily log out to keep my information secure.

## 2. Decks

### Create Deck
- As a logged in user, I want to be able to create a new deck.
  - When I'm on the `/createdeck` page:
    - I will be prompted to create a deck title and add tags
      - After deck is created, I will be directed to the `/deckname`
        - Where I can see existing cards and two buttons: one to create card, and one to go to /home
          - When I click 'create card', a modal pops up with two fields: Question, Answer and a button to finalize the creation of the card
          - When card is created, we stay on the `/deckname` page

### Delete Deck
- As a logged in user, and viewing `/deckname`, I will see a button to 'Delete Deck' to be able to delete a deck that I have created.
  - When I delete a deck, I want to be redirected to the home page so I can create another deck or browse a deck to study.
- As a logged in user, and viewing a card, I want to be able to delete a card so that I can have my deck be the way I want it to be.
  - When I delete a card, I want to be redirected to the next newest card in the order/sequence 

### Study Deck
- When I click on a deck, I will be redirected to the newest card in the deck to begin studying
- I will advance through the deck by clicking 'Show Answer' and 'Next Question'
  - When I am on the last card, I will see two buttons to continue my time on the site: a 'Start From Beginning" button to study this same deck again, and a 'Return to My Search" button to be redirected to my initial search so I can find other decks to study.

## 3. Search / Find Deck
- As a user that is logged in or logged out, I want to be able to search for decks by tags using either the tag list displayed on home page or the search bar
  - When I type into the search bar and hit 'Search' or 'Enter', I will be redirected to a search results page with the decks that have my search term as a tag or in the title
  - When I click a tag from the list, I will be redirected to a search results page with the decks that have been tagged with the tag I clicked