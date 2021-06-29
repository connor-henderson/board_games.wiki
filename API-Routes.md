## Authentication
* Determines if a user is authenticated
    * GET `/api/auth/`
* Logs a user in
    * POST `/api/auth/login`
* Logs a user out
    * GET `/api/auth/logout`
* Signs a user up
    * POST `/api/auth/signup`
* Returns unauthorized JSON when flask-login authentication fails
    * GET `/api/auth/unauthorized`

## Users
* Retrieves all users
    * GET `/api/users/`
* Retrieves an individual user
    * GET `/api/users/<int:userId>`

### Games
* Retrieves and updates a user's game scores
    * GET `/api/users/<int:userId>/games/<game_scores>`
    * PATCH `/api/users/<int:userId>/games/<game_scores>`
    * DELETE `/api/users/<int:userId>/games/<game_scores>`

## Leaderboards
* Retrieves the top 10 scores for all games
    * GET `/api/leaderboards`
* Retrieves all scores for one game
    * GET `/api/leaderboards/<game_name>`
