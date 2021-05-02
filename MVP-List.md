# **MVP List**


#### PinInit is clone of the social media platform Pinterest, it allows users to create boards to which they pin photos from other users or upload their own, users can follow specific boards or entire users, users can also comment on photos and DM other users directly.

### 1. Hosting on Heroku (0.5 days)

### 2. Authentication (2 days)

> * Depending on whether a user is logged in or not will change what is displayed when on the Home page.
> * User can create an account, delete their own account, log into an account if they aren't logged in, as well as log out.
> * Users will have the option to use a demo user, enabling them to not have to create an account to experience the page.
> * If a user put's invalid information in login or during creating their account relevant error messages will appear only remaining for that session.
> * When signing up the user will be asked for email password and age.
> * After creating an account the user will be automatically assigned an avatar photo of the first letter of their name and greeted with a welcome pop up after being logged in which will ask for their gender, country ect...
> * When user isn't logged in they will only be able to view a page for about 5 second until a pop up will appear that will prompt them to log in or create an account in PinInit. This prompt will also pop up if any feature on the page is attempted except login or sign up.
> * Logged in user will have user specific features available to them.

### 3. Boards (1 day)

> * When logged in user can pin/save a photo from their home page to one of their boards.
> * When logged in users can create a board to which they can pin photos from their feed or upload them from a local file

### 4. Pins/shares (1 days)

> * When logged in user can pin any post.
> * Each new pin will require a title, photo, description, optional link (photo's origin)


### 5. Follows & User Feed (2days)

> * If logged in user's can follow each other.
> * User's home feed will be rendered depending on their specified interested from creating the account (the home feed table, will be updated depending on the number of shares, pins or explicit views the user has while logged in).
> * Logged in users can view other user's profiles which includes boards, pins, when navigating to specific boards, bio, follows and following.

### 6. Comments & likes (1.5 day)
> * Logged in user's will be able to comment on and like pins from all other users.
> * Comments on pins can be liked by logged in users or additional comments can be added to that comment.

### 7. Search (2 day)

> * User's will have the option to search the home feed for topics or other users.
> * When searching, a dropdown menu will display the results from matching key words/titles and matching user names.
> * The search bar will always be available and displayed at the top of the page.

# **Bonus**

### Populate user's home feed by specified interests

> * User will have a table that is updated depending on the titles/categories of the post's they pin, like comment, or explicitly view.
> * Upon signing up user will be prompted with questions to help profile them (which will seed category table) to know what to put on their home feed.
> * When they log in for the first time they will be prompted with pop ups next to features giving directions for that feature.
> * Logged in user's can report photos, and mark comments either helpful or not.