This React app uses the following API routes within it React-Redux store to manage interactions with the Flask backend to allow for dynamically updated content.

![database schema](https://github.com/jps725/culinary_umami/blob/main/images/culinary-umami-db-schema-3.png)



## User Authorization

  + ```GET /api/auth``` - Authorize user
  + ```PUT /api/auth``` - Update user account info
  + ```POST /api/auth/login``` - Login to account
  + ```GET /api/auth/logout``` - Logout of account
  + ```POST /api/auth/signup``` - Sign up for account 
  + ```GET /api/auth/unauthorized``` - Flask-login authentication failure

## Recipes

  + ```GET /api/recipes``` - Get all recipes
  + ```GET /api/recipes/:id``` - Get a specific recipe by id
  + ```PUT /api/recipes/:id``` - Update a recipe
  + ```POST /api/recipes``` - Create a recipe
  + ```DELETE /api/recipes/:id``` - Delete a recipe

## Search

  + ```POST /api/search``` - Submit search form

## Comments

  + ```GET /api/recipes/:id/comments``` - Get all comments for a specific recipe
  + ```PUT /api/recipes/:id/comments/:id``` - Update a comment for a recipe
  + ```POST /api/recipes/:id/comments``` - Add a comment for a recipe
  + ```DELETE /api/recipes/:id/comments/:id``` - Delete a comment for a recipe