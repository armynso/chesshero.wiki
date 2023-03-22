User Stories
CHESS HERO

# Users
## Signed up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
   * When I'm on the /signup page:
      * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
      * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
   * When I enter invalid data on the sign-up form:
      * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.
## Log in
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
   * When I'm on the /login page:
      * I would like to be able to enter my email and password on a clearly laid out form.
      * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
   * When I enter invalid data on the log-up form:
      * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

## Demo User
* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.
   * When I'm on either the /signup or /login pages:
      * I can click on a Demo User button to log me in and allow me access as a normal user. So that I can test the site's features and functionality without needing to stop and enter credentials.
## Log Out
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
   * While on any page of the site:
      * I can log out of my account and be redirected to a page for all businesses. So that I can easily log out to keep my information secure.
# Forums
## Create/update/delete Forums
* As a logged in user, I want to be able to create a forum
* When I'm on the /forums page:
   * I can create and submit a new forum.
* As a logged in user, I want to be able to update a forum
* As a logged in user, I want to be able to delete a forum
   * I should be able to delete the Forum by clicking on a ‘delete’ button to successfully destroy the Forum.
* As a user, I want to be able to view a forum
   * When I am on the /forum/:id page:
      * I can view the content of the specific forum along with the comments from other users

# Chess Games
## Create/watch/play live games
* As a logged in user, I want to be able to create chess games to play with other users
* As a logged in user, I want to be able to update the state of the chess games as I make move on the chessboard
* As a logged in user, I want to be able to watch any current live chess games
* As a logged in user, I want to be able to do live messaging to the message box for that particular live game
* As a logged-in user, I should be able to forfeit the match by clicking a button.
   * I should see a forfeit button when the game has started.
   * This should end the game successfully.
   * Should redirect the user back to the lobby page.
* As a logged in user, I should be able to keep track of the game state during the match.
   * I should not be able to manipulate the board for the other player.
   * All moves should persist across websockets and show up on both players' ends.
   * There should be a message to indicate to the user whose turn it is for better user experience.

# Profile Page
## View profiles
* As a user, I want to be able to view any profile page
* As a logged in user, I want to be able to view my own page
   * I want to see my games history, my followers and followings, my private messages, and my ratings.

