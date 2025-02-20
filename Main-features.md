# Cookit
Recipe sharing web app

# Main features

## Account management
### Registration
1. Registration of new accounts with email (unique), username (unique) and strong password
2. Newly created accounts are disabled until verified
3. An email is sent to newly created accounts with link to verification
4. The link to verify the account will expire after 15 minutes and will be invalidated after being clicked on
5. If the user clicks on the expired link and the account is not verified yet, a new link will be sent automatically (same rules apply to the new link)
4. Only after verification the user is able to log in into the application

### Reset password
1. To reset passwords, user have to click to the link that is sent to their emails
2. The link to reset the password will expire in 15 minutes and will be invalidated after being clicked on

### Account
1. Once logged in, users can view and manage their profile information, created recipes, saved recipes, followers, and followed users

## Recipe management

### Recipe
1. A recipe will have a title, description, video, cover image, ingredients, Q&A section, reviews and number of times the recipe has been favorited
2. Not logged in users can only search through and view recipe
3. Logged in users can additionally create and/or save recipes, comment on recipes, add recipes to favorites, share their recreation of the recipe (review)
4. Only the creator of the recipe can modify and or delete the recipe

### Favorites
1. Only logged in users can add or remove recipes to favorites
2. Users cannot add their own recipes to favorites

### Comments
1. The comment section functions as a Q&A platform for discussions
2. Only logged in users can post comment or ask questions on recipes
3. Users can delete or edit only their own comments
4. Any logged in user can reply to other comments
5. Comments can contain images

### Reviews
1. User can show their recreation of the recipe in the review section
2. The recipe owner cannot submit a review
3. The review can include a star rating, text and images

## Search (TODO)
1. Users can search for recipes by title, by matching a list of ingredients or by dietary requirements.
2. Title-based search supports fuzzy matching, returning the closest results
3. Ingredient-based search includes both exact matches and partial matches
4. The resulting search will be ordered by popularity

## Future implementations
### Integration with online supermarket
Users can add either all or a selected list of ingredients from a recipe to be added to an e-shopping cart (3-rd party integration TBD)

### Event driven notification using Kafka
User can decide what type of notifications to receive. Notification types include: received comments or reviews on recipe, user own created recipe has been favorited, a followed creator shared a new recipe

### Customised recipe recommendation
1. Integrate users dietary preferences, in-app activity, popular recipes among similar users to recommend recipes.
2. "New tastes"  recommendations: users can explore new cuisines while still aligning with their taste preferences.
