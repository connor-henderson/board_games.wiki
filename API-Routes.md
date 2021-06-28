## Users
* User login
    * GET `/api/users/`
* Retrieve user information
    * GET `/api/users/<int:userId>`


## Games
* Retrieve and update a user's game scores
    * GET `/api/users/<int:userId>/games/<game_name>`
    * PATCH `/api/users/<int:userId>/portfolio/<ticker>`
    * DELETE `/api/users/<int:userId>/portfolio/<ticker>`

## Leaderboards
* Retrieve the top 10 scores for all games
    * GET `/api/leaderboards`

* Retrieve all scores for a game
    * GET `/api/leaderboards/<game_name>`
